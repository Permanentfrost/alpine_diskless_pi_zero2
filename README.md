# Alpine Linux (Headless + Diskless) on Raspberry Pi Zero 2 over Ethernet
## Low-power local-LAN setup guide with persistence, comfort packages, and radio disablement

This guide condenses a real setup journey into one practical walkthrough.

It is written for a **Raspberry Pi Zero 2 W** running **Alpine Linux in headless diskless mode**, accessed over a **USB Ethernet adapter on a local LAN**.

The goal is:

- headless operation over Ethernet only
- diskless Alpine with package/config persistence across reboots
- a more comfortable shell/tooling experience
- lower idle power by disabling unused radios and trimming unneeded features (because after all - we love efficiency) ;) 

It also includes the mistakes and confusing bits that came up during the process, because they are exactly the parts most likely to trip someone else up.

---

## 1. Scope and assumptions

This guide assumes:

- Alpine is already booting on the Pi in **headless diskless mode** (might extend this here if unclear - upcoming version of guide). If unclear (as this guide is mostly inspired by) follow also https://github.com/macmpi/alpine-linux-headless-bootstrap and especially --> 'Just add headless.apkovl.tar.gz overlay file as-is at the root of Alpine Linux boot media (or onto any custom side-media) and boot-up the system.' 
- you can already log in over SSH from your LAN
- your persistent boot/config partition is mounted at:

```sh
/media/mmcblk0p1
```

If your mountpoint differs, adjust the paths.

---

## 2. What “diskless” means on Alpine

This matters a lot, because many confusing behaviors make sense once you understand it.

A diskless Alpine system:

- boots into a live system that runs largely from **RAM**
- does **not** automatically persist all changes across reboots
- typically persists state using:
  - an **apkovl** backup archive (via `lbu commit`)
  - a **local APK cache** on persistent storage for packages that must be reinstalled at boot

This leads to one of the biggest Alpine diskless gotchas:

> `apk add ...` working right now does **not** automatically mean those packages will still be there after reboot.

---

## 3. Comfortable package set (“make Alpine feel less alien”)

A good minimal comfort pack:

```sh
apk update
apk add \
  bash bash-completion nano vim tmux less \
  coreutils util-linux findutils grep sed gawk \
  procps-ng iproute2 curl rsync openssh tree ncdu \
  ca-certificates tzdata file which git
```

What this gives you:

- `bash`, `bash-completion`, `nano`, `vim`, `tmux`, `less` → basic sanity
- `coreutils`, `findutils`, `grep`, `sed`, `gawk` → more GNU-like daily tools
- `util-linux` → `lsblk`, `blkid`, `findmnt`, etc.
- `procps-ng` → `ps`, `top`, `free`, `vmstat`, `watch`
- `iproute2`, `curl`, `rsync`, `openssh` → normal headless admin work
- `tree`, `ncdu`, `file`, `which`, `git` → small but useful extras

If you only care about a few basics, at minimum install:

```sh
apk add bash nano vim util-linux coreutils procps-ng iproute2 tmux less
```

---

## 4. The first persistence trap: `lbu commit` alone is not enough

This was the first major point of confusion.

It is tempting to think this is enough:

```sh
apk add bash nano vim
lbu commit
```

On a normal distro mindset that feels reasonable. On **diskless Alpine**, it is incomplete.

Why?

- `apk add` updates the live system and records desired packages in `/etc/apk/world`
- `lbu commit` saves Alpine’s persisted configuration state (via apkovl)
- but the installed binaries themselves live in RAM and need to be available again at next boot
- for that, Alpine uses a **local APK cache on persistent storage**

So if packages disappear after reboot, `lbu` may still be working correctly — the cache is usually the missing piece.

---

## 5. Set up a persistent local APK cache

Run:

```sh
setup-apkcache
```

When prompted for the APK cache directory, use a path on persistent storage, for example:

```sh
/media/mmcblk0p1/cache
```

Do **not** choose “none” if you want installed packages to survive reboot in diskless mode.

This should result in:

```sh
/etc/apk/cache -> /media/mmcblk0p1/cache
```

Verify:

```sh
ls -l /etc/apk/cache
readlink -f /etc/apk/cache
```

Expected:

```sh
lrwxrwxrwx ... /etc/apk/cache -> /media/mmcblk0p1/cache
/media/mmcblk0p1/cache
```

---

## 6. The second persistence trap: the cache may exist but still be empty

This happened here and is very easy to miss.

After `setup-apkcache`, we initially had the symlink, but the cache directory itself was empty. That meant Alpine knew which packages we wanted, but did **not** have the `.apk` files locally available for reinstall at boot.

Check it:

```sh
find /etc/apk/cache -maxdepth 1 -type f | head
```

If this returns nothing useful, populate the cache:

```sh
apk update
apk cache sync
```

Then verify again:

```sh
ls -la /media/mmcblk0p1/cache | sed -n '1,40p'
```

You should now see many `.apk` files, for example:

- `bash-...apk`
- `nano-...apk`
- `vim-...apk`
- `util-linux-...apk`

If the directory stays empty, do not reboot yet. First check:

```sh
mount | grep mmcblk0p1
ls -ld /media/mmcblk0p1 /media/mmcblk0p1/cache
```

The issue is then usually path, mount, or writeability.

---

## 7. The hidden but important file: `.boot_repository`

Another subtle Alpine diskless requirement: create this file in the cache directory:

```sh
touch /media/mmcblk0p1/cache/.boot_repository
```

This helps Alpine auto-mount the cache media early enough during boot so the cache can be used.

Verify:

```sh
ls -la /media/mmcblk0p1/cache | grep boot_repository
```

Expected:

```sh
.boot_repository
```

---

## 8. Save Alpine’s persisted state with `lbu commit`

Once the cache is set up and populated, save Alpine’s persistent config state:

```sh
lbu commit -d
sync
```

Check that an apkovl exists:

```sh
ls -la /media/mmcblk0p1/*apkovl.tar.gz
```

Example:

```sh
/media/mmcblk0p1/cmdbatlas.apkovl.tar.gz
```

At this point you should have **both**:

- a populated `/media/mmcblk0p1/cache`
- a `hostname.apkovl.tar.gz`

That combination is the real persistence setup for diskless Alpine.

---

## 9. Reboot and verify packages persisted

Reboot:

```sh
reboot
```

After reconnecting, verify key tools exist:

```sh
command -v bash nano vim lsblk tmux
```

If these resolve correctly, package persistence is working.

---

## 10. Why `lbu commit` is sometimes required and sometimes not

This distinction is important.

### Use `lbu commit` when you changed the Alpine diskless system state

Typical examples:

- installing packages with `apk add`
- editing `/etc/...`
- changing login shell data in `/etc/passwd`
- altering service startup via OpenRC

These changes live in the running Alpine system and need to be captured into the apkovl.

### Do **not** rely on `lbu` when you directly edit files on the persistent boot partition

Example:

```sh
/media/mmcblk0p1/usercfg.txt
```

That file already lives on persistent storage. If you edit it successfully, it is already saved there.

In that case:

```sh
sync
reboot
```

is enough.

### Rule of thumb

- changed `/etc` or Alpine runtime config → `lbu commit`
- changed files directly under `/media/mmcblk0p1/...` → usually no `lbu commit` needed

---

## 11. Make bash the default login shell

After installing bash, you may still see:

```sh
echo $SHELL
/bin/sh
```

That does **not** mean bash failed to install. It usually just means your login shell is still BusyBox `ash` via `/bin/sh`.

Check valid shells:

```sh
cat /etc/shells
```

Expected to include:

```sh
/bin/bash
```

For an immediate shell switch in the current session:

```sh
exec bash -l
```

For a persistent user shell change:

```sh
apk add shadow
chsh joe
```

Enter:

```sh
/bin/bash
```

Then persist that change:

```sh
lbu commit -d
```

Log out and log back in, then verify:

```sh
echo $SHELL
grep '^joe:' /etc/passwd
```

---

## 12. Disable Wi-Fi and Bluetooth for lower power

For a Pi Zero 2 W used only over wired Ethernet, disabling the onboard radios is an easy and sensible power-saving step.

The right place is the Pi firmware config layer, not a cron job.

Why not cron?

- a cron job runs **after Linux has already booted**
- the radios may already have initialized and consumed power
- boot-time firmware disablement is cleaner and earlier

### Use `usercfg.txt`

On Alpine Raspberry Pi installs, `usercfg.txt` is the recommended place for your own custom Pi boot settings.

It may **not exist yet**. That is normal.

Create/edit it:

```sh
mount -o remount,rw /media/mmcblk0p1
nano /media/mmcblk0p1/usercfg.txt
```

Add:

```ini
dtoverlay=disable-wifi
dtoverlay=disable-bt
```

Then:

```sh
sync
reboot
```

### Common confusion: “Error writing usercfg.txt: Read-only file system”

This happened here too.

It usually just means the boot partition is currently mounted read-only.

Fix:

```sh
mount | grep mmcblk0p1
mount -o remount,rw /media/mmcblk0p1
```

Then edit and save again.

### Important note

`usercfg.txt` may not exist yet, and that is fine. Create it yourself.

---

## 13. Verify Wi-Fi and Bluetooth are really off

After reboot, verify from multiple angles:

```sh
rfkill --output ID,TYPE,SOFT,HARD
ip link
lsmod | grep -E 'brcmfmac|bluetooth|hci_uart'
dmesg | grep -i -E 'brcmfmac|Bluetooth'
```

What you want:

- no normal `wlan0` / wireless interface in `ip link`
- no active Bluetooth-related modules
- `rfkill` either shows no relevant devices or blocked devices

On a small headless Ethernet-only box, a clean `ip link` often looks roughly like:

```text
lo
eth0
```

---

## 14. Can I instead use a root cron job to turn radios off daily?

Yes, but it is second-best.

If you really want a periodic safety net, use `rfkill` in Alpine’s periodic jobs:

```sh
cat >/etc/periodic/daily/radios-off <<'EOF'
#!/bin/sh
/usr/sbin/rfkill block wifi
/usr/sbin/rfkill block bluetooth
EOF

chmod +x /etc/periodic/daily/radios-off
rc-service crond start
rc-update add crond
lbu commit -d
```

This runs as root via Alpine’s cron framework.

Still, the better solution is the firmware overlay method because it disables the radios **before** Linux brings them up.

---

## 15. Further low-power tweaks

After disabling Wi-Fi and Bluetooth, the remaining gains are smaller, but still reasonable.

### 15.1 Set minimal GPU memory for headless use

For a CLI-only/headless system, use:

```ini
gpu_mem=16
```

Important: put this in **`config.txt`**, not `usercfg.txt`.

Edit:

```sh
mount -o remount,rw /media/mmcblk0p1
nano /media/mmcblk0p1/config.txt
```

Add:

```ini
gpu_mem=16
```

Then:

```sh
sync
reboot
```

### 15.2 Disable composite TV output

If you do not need composite video output, add this to `usercfg.txt`:

```ini
enable_tvout=0
```

So your `usercfg.txt` can end up as:

```ini
dtoverlay=disable-wifi
dtoverlay=disable-bt
enable_tvout=0
```

### 15.3 Do not enable audio unless you actually need it

For a headless LAN box, keep audio off.

That means:

- do not add `dtparam=audio=on`
- if you later use KMS graphics overlays, consider disabling HDMI audio there too

### 15.4 Disable unneeded services

List startup services:

```sh
rc-update show
```

If you find services you do not need, remove them from startup. Example:

```sh
rc-service crond stop
rc-update del crond
lbu commit -d
```

Only do this if you are sure you do not need the service.

---

## 16. Final recommended low-power config

### `/media/mmcblk0p1/config.txt`

```ini
gpu_mem=16
```

### `/media/mmcblk0p1/usercfg.txt`

```ini
dtoverlay=disable-wifi
dtoverlay=disable-bt
enable_tvout=0
```

---

## 17. Full verification checklist

### Package/cache persistence

```sh
ls -l /etc/apk/cache
readlink -f /etc/apk/cache
ls -la /media/mmcblk0p1/cache | sed -n '1,30p'
ls -la /media/mmcblk0p1/cache | grep boot_repository
ls -la /media/mmcblk0p1/*apkovl.tar.gz
```

### Package availability after reboot

```sh
command -v bash nano vim lsblk tmux
```

### Shell

```sh
cat /etc/shells
echo $SHELL
grep '^joe:' /etc/passwd
```

### Radios

```sh
rfkill --output ID,TYPE,SOFT,HARD
ip link
lsmod | grep -E 'brcmfmac|bluetooth|hci_uart'
```

### Boot partition writeability when editing firmware config

```sh
mount | grep mmcblk0p1
mount -o remount,rw /media/mmcblk0p1
```

---

## 18. Troubleshooting notes from the journey

### Problem: packages installed fine, but disappeared after reboot

Cause:

- `lbu commit` was done
- but the APK cache was empty or incomplete

Fix:

```sh
apk cache sync
touch /media/mmcblk0p1/cache/.boot_repository
lbu commit -d
```

### Problem: `usercfg.txt` does not exist

Cause:

- this file is often user-created

Fix:

```sh
nano /media/mmcblk0p1/usercfg.txt
```

### Problem: “Error writing usercfg.txt: Read-only file system”

Cause:

- boot partition mounted read-only

Fix:

```sh
mount -o remount,rw /media/mmcblk0p1
```

### Problem: bash installed, but shell still shows `/bin/sh`

Cause:

- bash exists, but login shell was never changed

Fix:

```sh
apk add shadow
chsh joe
# /bin/bash
lbu commit -d
```

### Problem: uncertainty about whether `lbu commit` is needed

Answer:

- yes for `/etc` and Alpine runtime config
- no for direct edits to files on `/media/mmcblk0p1/...`

---

## 19. A concise final setup sequence --> tl;dr basically ;) 

If you want the shortest version, here it is.

### Install comfort packages

```sh
apk update
apk add \
  bash bash-completion nano vim tmux less \
  coreutils util-linux findutils grep sed gawk \
  procps-ng iproute2 curl rsync openssh tree ncdu \
  ca-certificates tzdata file which git
```

### Set up cache + persistence

```sh
setup-apkcache
# enter: /media/mmcblk0p1/cache

apk update
apk cache sync
touch /media/mmcblk0p1/cache/.boot_repository
lbu commit -d
sync
```

### Verify cache + apkovl

```sh
ls -la /media/mmcblk0p1/cache | sed -n '1,20p'
ls -la /media/mmcblk0p1/*apkovl.tar.gz
```

### Make bash the user shell

```sh
apk add shadow
chsh joe
# /bin/bash
lbu commit -d
```

### Disable Wi-Fi / Bluetooth / composite TV

```sh
mount -o remount,rw /media/mmcblk0p1
```

`/media/mmcblk0p1/usercfg.txt`

```ini
dtoverlay=disable-wifi
dtoverlay=disable-bt
enable_tvout=0
```

`/media/mmcblk0p1/config.txt`

```ini
gpu_mem=16
```

Then:

```sh
sync
reboot
```

### Verify after reboot

```sh
command -v bash nano vim lsblk tmux
rfkill --output ID,TYPE,SOFT,HARD
ip link
lsmod | grep -E 'brcmfmac|bluetooth|hci_uart'
```

---

## 20. Closing note

The most non-obvious lessons from this setup were:

1. **Diskless Alpine persistence is a two-part story**: `lbu` plus a real populated package cache.
2. **A cache symlink is not enough**; the `.apk` files must actually be there.
3. **`.boot_repository` matters**.
4. **`usercfg.txt` may not exist yet**, and that is normal.
5. **Editing `/media/mmcblk0p1/...` is not the same as editing `/etc/...`** — that is why `lbu commit` is sometimes required and sometimes not.
6. **Boot-time radio disablement beats cron** for both cleanliness and power saving.

If you understand those six points, Alpine diskless on a Pi becomes much less mysterious.
