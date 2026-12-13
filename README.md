# Rooting the Yottamaster DM1 NAS (Realtek RTD1319 / Weline "M7X6" firmware)

A complete, reproducible method to get a **persistent, password-protected root shell over SSH** on the Yottamaster DM1 single-bay NAS, which runs the Weline cloud firmware (internally branded **M7X6**) on a Realtek RTD1319 SoC.

> **TL;DR** — The rootfs is a read-only squashfs with a *volatile (tmpfs) overlay*, so you can't just edit `/etc/passwd` and reboot. The trick is to **hijack the firmware's own config-restore mechanism** (`/etc/init.d/backup_recovery`), which extracts `/extdisk/sysconfig_bak.tar.gz` over `/` on every boot. We drop our own tarball there (changing root's shell to `/bin/bash` + setting a root password) and add a tiny `rc.local` that re-arms it each boot. Result: `ssh root@<nas>` → real bash shell, surviving reboots.

---

## ⚠️ Disclaimer

This modifies firmware on a device with secure boot. You do it **at your own risk** — you can brick the device, though a built-in **rescue Linux** (see below) makes recovery very likely. Nothing here bypasses the SoC's signature chain; we only use the vendor's own writable data partition and init scripts. Back up before you start.

---

## Device under test

| Item | Value |
|---|---|
| Product | Yottamaster DM1 (1-bay "private cloud" NAS). DM2 is likely identical. |
| App / firmware | Weline (iOS/Android/desktop). Management CLI identifies as **M7X6**, Ver `1.0.21.1-1097`. |
| SoC | **Realtek RTD1319** — ARM Quad Cortex-A55 (aarch64) |
| RAM / flash | 1 GB DDR4 / 8 GB eMMC (Kioxia), ~7.3 GiB usable |
| NIC | Realtek GbE (`r8168`) |
| Kernel | Linux **5.10.107** aarch64 (OpenWrt-based userland) |
| Bootloader | U-Boot 2015.07 (Realtek SDK), BL31 + TEEOS secure boot |

---

## Hardware you need

- A **3.3 V USB-to-TTL serial adapter**. A CP2102 works for logging in, **but its max baud (~1 Mbps) is below the console speed** — see the baud note. An **FT232RL** (set the jumper to **3.3 V**) or a CH340 (up to 2 Mbps) reaches the required 1.5M-capable clocking and, more importantly, nails 460800 cleanly.
- **2 × ~1 kΩ resistors** (470 Ω – 2.2 kΩ all fine). These are **not optional** — see "Parasitic power".
- A serial terminal (PuTTY, minicom, screen...).
- For transferring files to/from the device: an Ethernet connection (a direct PC↔NAS cable with static IPs works great).

---

## 1. Serial console

Open the case (magnetic cover) and find the 4 labeled pads near the edge:

```
GND  RX0  TX0  3.3V
```

Wiring (adapter ↔ board):

```
adapter GND  ──────────────── GND        (direct)
adapter RXD  ──[ 1 kΩ ]────── TX0
adapter TXD  ──[ 1 kΩ ]────── RX0
adapter 3.3V / 5V  →  DO NOT CONNECT (board is self-powered)
```

Serial settings: **460800 baud, 8-N-1, no flow control.**

### ⚡ Parasitic power (the #1 gotcha)

If you wire the adapter directly, its idle-high TX/RX lines back-feed current into the board and it **won't boot cleanly** — you'll see the red LED behave oddly and the serial spews nothing but `0xFF`. The fix is the **series resistors on the data lines** (GND stays direct). With the resistors, the board boots normally while the adapter can still read/write.

### Finding the baud (if you're on a different revision)

The console runs at **460800**. If you capture at the wrong rate you'll get structured garbage. On a scope-less setup, just sweep standard rates (460800, 500000, 230400, 115200, 57600, 921600…). The early DDR-training log (`Write Leveling`, `DQS… PI`) is the first readable text when the rate is right.

---

## 2. Interrupting the boot

On power-up the Realtek bootrom prints DDR training, then BL31/TEEOS, then U-Boot. U-Boot prints:

```
### main_loop entered: bootdelay=0
Hit Esc or Tab key to enter console mode or rescue linux:  0
```

`bootdelay=0` means the window is tiny — **mash the key** the instant you power on.

- **Esc** → U-Boot console (`Realtek>`). `enable` has a **blank password**; `printenv`/`help` work. Useful for recon, but there is **no `bootargs` to edit** and normal boot is signature-checked, so you can't just add `init=/bin/sh`.
- **Tab** → **Rescue Linux** — a BusyBox initramfs that drops straight to a **root shell (`/ #`), no password.** This is your way in and your recovery tool.

---

## 3. Recon from the rescue shell

```sh
cat /proc/partitions
blkid
```

Partition map:

| Device | Size | Type | Role |
|---|---|---|---|
| `mmcblk0p1` | ~800 MiB | squashfs (ro) | Root filesystem (only ~93 MiB used) |
| `mmcblk0p2` | ~4 MiB | raw/unknown | Vendor/config area |
| `mmcblk0p3` | ~6.3 GiB | ext4 | **User data — writable**, mounted at `/extdisk` on normal boot |

Key facts that shape the whole approach:

- **Root is read-only squashfs**, and there is **no on-disk overlay** — the live overlay is **tmpfs (volatile)**. Edits to `/etc` on the running system vanish on reboot.
- Persistent state lives on **`mmcblk0p3`** (`/extdisk`).
- Editing the `mmcblk0p1` squashfs directly **does not take effect** on normal boot (the live rootfs is served from the firmware image, not this GPT partition). Don't waste time repacking it.
- `dropbear` (SSH) already runs on port 22 with `RootLogin` + `RootPasswordAuth` **on**, and root's password is **blank** — but root's login shell is `/usr/sbin/linkmate.console` (the restricted "M7X6" menu), which is why SSH drops you into the menu instead of a shell.
- The serial console always shows the M7X6 menu because `/usr/libexec/login.sh` does `exec /usr/sbin/linkmate.console` (independent of `/etc/passwd`).

---

## 4. The persistence vector

Two vendor init scripts read from the writable `/extdisk` at boot:

`/etc/init.d/backup_recovery` (**START=21**):

```sh
BACKUP_FILE=/extdisk/sysconfig_bak.tar.gz
backup_recovery() {
    if [ -f $BACKUP_FILE ]; then
        tar -zxf $BACKUP_FILE -C /     # extracts OVER the live root
        rm $BACKUP_FILE -rf            # ...then deletes it (one-shot)
    fi
}
```

`/etc/init.d/done` (**START=95**) runs `sh /etc/rc.local`.

So: **anything we put in `/extdisk/sysconfig_bak.tar.gz` is unpacked over `/` early in boot.** It's one-shot (deleted after), but we make it self-perpetuating by shipping an `/etc/rc.local` inside the tarball that re-creates it from a master copy we keep elsewhere on `/extdisk`.

(There's also `/etc/init.d/nas` which copies `/extdisk/.backup/passwd` → `/etc/passwd` — another one-shot hook you could use.)

---

## 5. The payload

We build a tarball whose paths are relative to `/`:

- `etc/passwd` — the stock passwd with root's shell changed to `/bin/bash`.
- `etc/shadow` — the stock shadow with a **root password hash** set (so it's not wide open).
- `etc/rc.local` — the re-arm script.

`etc/rc.local`:

```sh
#!/bin/sh
# re-arm the persistence hook on every boot
[ -f /extdisk/.persist/sysconfig_bak.tar.gz ] && \
    cp -f /extdisk/.persist/sysconfig_bak.tar.gz /extdisk/sysconfig_bak.tar.gz
exit 0
```

Boot flow once installed:

1. **S21 `backup_recovery`** extracts the tarball over `/` → root's shell is now bash + password set → deletes the tarball.
2. **S95 `done`** runs our `/etc/rc.local` → re-creates `/extdisk/sysconfig_bak.tar.gz` from the master at `/extdisk/.persist/` → armed for next boot.
3. `dropbear` reads `/etc/passwd`/`/etc/shadow` per login, so `ssh root@<nas>` now gives **bash** (after the S21 step).

---

## 6. Step-by-step install

Do this from the **rescue shell** (Tab at boot). The easiest way to build the payload is on-device after a first login, but here's the self-contained version.

### 6a. Get a root bash shell *once* to build the payload cleanly

The cleanest path is to first install a minimal payload (shell change only), boot normally, then rebuild the payload **on the device** so the root password hash is generated locally and never leaves the box.

Minimal `etc/passwd` change — take the device's own `/etc/passwd` and change only:

```
root:x:0:0:root:/root:/usr/sbin/linkmate.console
```
to
```
root:x:0:0:root:/root:/bin/bash
```

Pack it (paths relative to `/`), together with the `rc.local` above:

```sh
mkdir -p payload/etc
cp /etc/passwd payload/etc/passwd          # after editing root's shell to /bin/bash
printf '#!/bin/sh\n[ -f /extdisk/.persist/sysconfig_bak.tar.gz ] && cp -f /extdisk/.persist/sysconfig_bak.tar.gz /extdisk/sysconfig_bak.tar.gz\nexit 0\n' > payload/etc/rc.local
chmod 755 payload/etc/rc.local
( cd payload && tar -czf /tmp/sysconfig_bak.tar.gz etc/passwd etc/rc.local )
```

### 6b. Place it on the data partition

```sh
mkdir -p /tmp/p3 && mount /dev/mmcblk0p3 /tmp/p3
mkdir -p /tmp/p3/.persist
cp /tmp/sysconfig_bak.tar.gz /tmp/p3/.persist/sysconfig_bak.tar.gz   # master
cp /tmp/sysconfig_bak.tar.gz /tmp/p3/sysconfig_bak.tar.gz            # first boot
sync
```

(The rescue shell has no `losetup`/`block` and doesn't auto-mount p3; mount it manually. `nc` and `wget` are available if you need to move the tarball onto the box over the network — a direct PC↔NAS cable with static IPs, e.g. `ifconfig eth0 192.168.50.1/24` on the NAS, works well.)

### 6c. Reboot normally (do NOT press Tab) and add a root password

After the normal boot, SSH in (root → bash now). If the NAS is on your LAN it will be reachable at its DHCP address; you can also self-test from the serial M7X6 menu with:

```
ssh root@127.0.0.1
```

Then **set a root password and bake it into the payload so it persists**, all on-device:

```sh
passwd                                      # type your password
mkdir -p /tmp/newpay/etc
cp /etc/passwd  /tmp/newpay/etc/passwd
cp /etc/shadow  /tmp/newpay/etc/shadow
printf '#!/bin/sh\n[ -f /extdisk/.persist/sysconfig_bak.tar.gz ] && cp -f /extdisk/.persist/sysconfig_bak.tar.gz /extdisk/sysconfig_bak.tar.gz\nexit 0\n' > /tmp/newpay/etc/rc.local
chmod 755 /tmp/newpay/etc/rc.local
( cd /tmp/newpay && tar -czf /extdisk/.persist/sysconfig_bak.tar.gz etc/passwd etc/shadow etc/rc.local )
cp -f /extdisk/.persist/sysconfig_bak.tar.gz /extdisk/sysconfig_bak.tar.gz
sync
```

Reboot once more and confirm `ssh root@…` now **asks for your password** and lands in bash. Done. ✅

---

## 7. Security notes

- Out of the box this device has **blank root password + root SSH enabled** — anyone on the LAN can get in. Set a password (above) as your first move.
- Consider **blocking the NAS's internet access at your router** to neutralize the vendor cloud tunnel (`sdvnd`) without touching the firmware. Reversible and zero-risk.
- The Samba server already runs on normal boot, so it works as a plain local NAS even if you change nothing else.

---

## 8. Recovery

If anything breaks, the **rescue Linux is always one Tab-at-boot away** and gives you a passwordless root shell. From there you can mount `/dev/mmcblk0p3`, remove `/extdisk/sysconfig_bak.tar.gz` and `/extdisk/.persist/`, and you're back to stock behavior on the next boot.

---

## 9. Quick reference

| Thing | Value |
|---|---|
| Serial pads | `GND RX0 TX0 3.3V`, 3.3 V logic |
| Baud | **460800** 8-N-1, no flow control |
| Must-have | 1 kΩ series resistors on RXD/TXD (parasitic power) |
| Interrupt boot | **Esc** → U-Boot `Realtek>`; **Tab** → rescue root shell |
| rootfs | `mmcblk0p1` squashfs **ro** (not the live root on normal boot) |
| data (writable) | `mmcblk0p3` ext4 → `/extdisk` |
| Persistence hook | `/etc/init.d/backup_recovery` extracts `/extdisk/sysconfig_bak.tar.gz` over `/` at boot |
| Re-arm | `/etc/rc.local` (run by `/etc/init.d/done`) copies master back from `/extdisk/.persist/` |
| SSH | dropbear :22, RootLogin on; set a password! |

---

*Shared with the community so nobody else has to re-derive the 460800 baud, the Tab-to-rescue, and the read-only-rootfs workaround from scratch. Improvements and reports for the DM2 / other Weline models welcome.*
