---
name: idrac-debian-provisioning
description: Provision Debian 12 on a Dell PowerEdge through iDRAC 9 (virtual media, Redfish boot override, eHTML5 console text installer, post-install network + SSH). Use when installing/reinstalling an OS via iDRAC, automating iDRAC with Redfish, or debugging iDRAC virtual media/console/network issues.
---

# iDRAC 9 → Debian Provisioning Skill

Battle-tested flow for installing Debian on a headless Dell PowerEdge using only iDRAC 9
(no physical access). Includes every problem hit during a real install and the fix.

## 1. Access paths

You need **one** of:

| Path | Notes |
|---|---|
| RDP host + Edge | The vendor often gives a Windows jump box with iDRAC open in a browser. |
| Direct Redfish | `https://<IDRAC_IP>/redfish/v1/...` with `-u <user>:<pass>` |
| Port forward | If iDRAC is on a private network, run on the RDP Windows box:<br>`netsh interface portproxy add v4tov4 listenport=8443 listenaddress=0.0.0.0 connectport=443 connectaddress=<IDRAC_IP>`<br>plus a firewall allow: `New-NetFirewallRule -DisplayName iDRAC8443 -Direction Inbound -Protocol TCP -LocalPort 8443 -Action Allow -Profile Any` |

iDRAC rejects a mismatched `Host` header (HTTP 400). Either pass `-H 'Host: <IDRAC_IP>'`
or disable the check with Redfish:

```bash
curl -sk -u <user>:<pass> -H 'Content-Type: application/json' -X PATCH \
  https://<IDRAC_IP>/redfish/v1/Managers/iDRAC.Embedded.1/Oem/Dell/DellAttributes/iDRAC.Embedded.1 \
  -d '{"Attributes":{"WebServer.1.HostHeaderCheck":"Disabled"}}'
```

iDRAC session idle timeout. Max accepted value is **10800** (3 h); larger values are rejected:

```bash
curl -sk -u <user>:<pass> -H 'Content-Type: application/json' -X PATCH \
  https://<IDRAC_IP>/redfish/v1/Managers/iDRAC.Embedded.1/Oem/Dell/DellAttributes/iDRAC.Embedded.1 \
  -d '{"Attributes":{"WebServer.1.Timeout":10800,"VirtualConsole.1.Timeout":10800}}'
```

## 2. Get the ISO

```bash
curl -LO https://cdimage.debian.org/cdimage/archive/12.15.0/amd64/iso-cd/debian-12.15.0-amd64-netinst.iso
sha256sum debian-12.15.0-amd64-netinst.iso   # verify against SHA256SUMS
```

## 3. Attach the ISO as iDRAC Virtual Media

Two ways:

### A. Browser upload (what the iDRAC UI does)
Configuration → Virtual Media → Connect Virtual Media → Map CD/DVD → Choose File →
`Map Device`. Only works while that browser tab/window stays open serving the file.

### B. Redfish InsertMedia with an HTTP URL (recommended, session-independent)
Serve the ISO from the RDP Windows box (PowerShell `HttpListener` supporting `Range`
requests) and tell iDRAC to fetch it:

```bash
curl -sk -u <user>:<pass> -H 'Content-Type: application/json' -X POST \
  https://<IDRAC_IP>/redfish/v1/Managers/iDRAC.Embedded.1/VirtualMedia/CD/Actions/VirtualMedia.InsertMedia \
  -d '{"Image":"http://<WIN_HOST>:8080/debian.iso","Inserted":true,"WriteProtected":true,"TransferProtocolType":"HTTP"}'
```

Check state:

```bash
curl -sk -u <user>:<pass> https://<IDRAC_IP>/redfish/v1/Managers/iDRAC.Embedded.1/VirtualMedia/CD
# -> "Image": "...", "Inserted": true, "ConnectedVia": "URI"
```

Also visible in DellAttributes as `RFS.1.MediaAttachState=Attached`, `RFS.1.Status=Done`.

### Booting
```bash
# boot once from Virtual CD, UEFI
curl -sk -u <user>:<pass> -H 'Content-Type: application/json' -X PATCH \
  https://<IDRAC_IP>/redfish/v1/Systems/System.Embedded.1 \
  -d '{"Boot":{"BootSourceOverrideEnabled":"Once","BootSourceOverrideTarget":"Cd","BootSourceOverrideMode":"UEFI"}}'

# reboot (GracefulRestart may be ignored by the installer; ForceRestart always works)
curl -sk -u <user>:<pass> -H 'Content-Type: application/json' -X POST \
  https://<IDRAC_IP>/redfish/v1/Systems/System.Embedded.1/Actions/ComputerSystem.Reset \
  -d '{"ResetType":"ForceRestart"}'
```
Later boot from disk: repeat the PATCH with `"BootSourceOverrideTarget":"Hdd"`.

## 4. Driving the virtual console (noVNC) programmatically

The iDRAC eHTML5 console is a noVNC canvas inside `restgui/vconsole/index.html`.
From a browser you can drive it via Chrome DevTools (CDP):

1. Open `https://<IDRAC_IP>/restgui/start.html`, log in (fill
   `input[name=username]` and `input[name=password*]`, click the `Log In` button).
2. On the Dashboard click **Start the Virtual Console** (opens a new tab).
3. Find the `canvas` (800×600 framebuffer, scaled to the window).
4. Focus it: `canvas.focus(); canvas.click()`.
5. Send keys: `Input.dispatchKeyEvent` via `press_key` / text via `type_text`.
6. Take screenshots to a file and OCR them with `tesseract` to read the text console.

Screenshot + OCR loop example:

```bash
python3 - <<'EOF'
from PIL import Image, ImageOps
ImageOps.autocontrast(Image.open('/tmp/shot.png').convert('L')).save('/tmp/shot_c.png')
EOF
tesseract /tmp/shot_c.png stdout --psm 6 | tail -20
```

### Keyboard layout pitfall (very important)
The installer's keyboard selection may end up non-US (e.g. QWERTZ/de). In that layout
`type_text("y")` produces `z`, `:` produces `é`, `@` produces `2`, `>` produces `.`.
Workarounds while stuck in the wrong layout:

- To type `:` use a key named `Shift+Period` (German layout colon).
- To produce `y` type `z` (and vice versa) — e.g. send `kezboard-configuration`
  to get `keyboard-configuration`.
- Avoid `>`/`>>` redirection (it becomes `..`); write files with `tee /path/file`
  then `Ctrl+D`, or append with `tee -a` (verify -a works! test with `cat`).
- `@` in passwords becomes `2` — this silently changes the password you think you set.

## 5. Debian text installer flow (selected answers)

1. GRUB menu → **Install** (text mode).
2. Language English → location India → keyboard (picked default).
3. Network: helper detected NICs (`eno1..eno4`), DHCP failed on all → continue without
   network for now. (Configure later; the netinst ISO has no openssh-server.)
4. Set root password (remember the keyboard pitfall).
5. Partition **only the OS virtual disk** (e.g. sda 446 GB), leave the Data array (sdb):
   - Guided → entire disk → separate /home/var/tmp or all-in-one
   - resulting partitions: ESP 512 MB, ext4 root 445 GB, swap 1 GB
6. Install base system (this needs the virtual CD readable — see troubleshooting).
7. Skip tasksel extra software (no mirror → nothing to install). Expect
   "media change" prompts: they are unsolvable without a mirror; either abort back
   to main menu or continue; base system + GRUB are already installed.
8. Install GRUB boot loader. Finish installation (may still ask for media; skip).
9. Reboot: set BootSourceOverrideTarget=Hdd and ForceRestart.

If the installer cannot complete cleanly, you can still boot the installed system from
disk — it boots to a console login as root.

## 6. First boot & console login

- If root password is unknown/broken: reboot into GRUB edit or re-boot installer CD →
  Execute a shell → mount the root partition (see below) → `passwd root`.
- Console login: tty1 root prompt; type `root` then password.

Set password inside installer shell (before reboot):

```sh
mkdir /target
mount -t ext4 /dev/sda2 /target    # -t ext4 may be needed
chroot /target passwd root
# type new password twice (watch out for keyboard layout!)
```

## 7. Configure static network (Debian ifupdown)

Use `tee` to avoid `>` redirect issues under a broken keyboard:

```sh
tee -a /etc/network/interfaces
auto eno1
iface eno1 inet static
address 161.248.163.211
netmask 255.255.255.0
gateway 161.248.163.1
dns-nameservers 8.8.8.8 1.1.1.1
# Ctrl+D
```

(If the echo/typing maps `y`→`z`, write `gateway` as `gatewaz` on screen, etc.)

Then:

```sh
ip addr flush dev eno1
ifup eno1        # uses the file; validate no errors
ip -br a
ping -c1 8.8.8.8
```

Write DNS directly too (resolvconf not installed in base):

```sh
tee /etc/resolv.conf
nameserver 8.8.8.8
nameserver 1.1.1.1
# Ctrl+D
```

## 8. apt sources, SSH, sudo, users

The netinst-installed base system's `/etc/apt/sources.list` normally only has the
cdrom source. Replace it (colons need `Shift+Period` if layout is wrong):

```
deb http://deb.debian.org/debian bookworm main non-free-firmware
deb http://security.debian.org/debian-security bookworm-security main non-free-firmware
```

```sh
apt-get update
apt-get install -y openssh-server    # if y->z layout: install -z openssh-server
```

If `sshd_config` got clobbered, a minimal working config:

```
PermitRootLogin yes
PasswordAuthentication yes
UsePAM yes
Subsystem sftp /usr/lib/openssh/sftp-server
```

Restart: `systemctl restart ssh`.

Create admin user:

```sh
useradd -m -s /bin/bash kelmora
passwd kelmora
apt-get install -y sudo
usermod -aG sudo kelmora        # or: gpasswd -a kelmora sudo
```

## 9. Troubleshooting notes (what broke and the fix)

| Symptom | Cause | Fix |
|---|---|---|
| `Virtual Media is already running, Click ok to launch it` | Previous vmedia browser tab/session still exists | Close other Edge windows/tabs or `Stop-Process msedge` on the RDP host; or use Redfish InsertMedia instead (no browser). |
| `Login denied` alert in the vmedia window | iDRAC web session expired (1800 s default) | Raise `WebServer.1.Timeout`/`VirtualConsole.1.Timeout` to 10800; re-login. Or use Redfish (stateless basic auth). |
| `Unable to locate the ISO ... network share` | iDRAC cannot reach URL (no route/DNS) or bad credentials | Host the ISO on a host reachable from iDRAC (same reachable network) and use `http://`, or upload via browser. |
| `Virtual Media is detached or Virtual Media devices are already in use` | Media/session busy or stale | Wait/retry InsertMedia; check `VirtualMedia/CD` state; ensure Attach Mode Attach/Auto-Attach. |
| `/dev/sr0` disappears in installer | Browser-hosted vmedia disconnected when session died | Use Redfish **HTTP URI** media (iDRAC fetches itself → survives browser/session disconnect), or remount quickly. |
| Installer: "Failed to copy file from installation media" | Virtual CD detached / `/cdrom` unmounted | Re-attach ISO (Redfish or vmedia), in shell: `mount /dev/sr0 /cdrom`, then Retry. |
| Media change prompt loops | apt CD-only source and missing packages | Don't select software/tasksel without a network mirror; or fix network first. |
| `GRUB menu` missed on reboot | Boot too fast | Set `BootSourceOverrideTarget: Cd` and reboot; or catch with rapid screenshots. |
| Keyboard garbage (`y`→`z`, `:`→`é`, `@`→`2`) | Wrong keyboard layout selected at install | Use `Shift+Period` for `:`, send `z` for `y`; reconfigure layout to `us` with `dpkg-reconfigure keyboard-configuration` or console-setup. |
| SSH works for new user but root gets `Failed password`/pam_unix auth failure despite correct password | possibly `PermitRootLogin`/PAM stack quirk in minimal config | Use the sudo-enabled user for SSH (works), or test console `login root`. |
| Chrome refuses iDRAC self-signed cert | TLS cert invalid | On the Chrome error page click #details-button then #proceed-link; or use `curl -k`. |
| ssh session on old keys | host key changed after reinstall | `ssh-keyscan ... >> ~/.ssh/known_hosts` / `-o StrictHostKeyChecking=no` (trusted network only). |

## 10. Sanity checklist after install

```sh
hostname; cat /etc/os-release | head -3; uname -r
lscpu | grep -E 'Model name|Socket|CPU\(s\)'
free -h
ip -br a; ip route
lsblk -f
systemctl is-active ssh
id <user>          # verify sudo group membership
```

iDRAC inventory via Redfish:
`/redfish/v1/Systems/System.Embedded.1/Storage` lists controllers, drives and volumes
(`RAIDType`, `Drives`, `CapacityBytes`, `MediaType`, `Model`, `SerialNumber`).

## 11. Hardware reference (example from the real run)

- Dell PowerEdge R640 (`VxFlex appliance R640 S`), PERC H730P Mini RAID controller
- 2× Intel Xeon Platinum 8269CY (26 c/socket, 52 cores, 104 threads), ~251 GiB RAM
- VD0 `OS` RAID1: 2× 480 GB Samsung SATA SSD (MZ7LM480, MZ7KM480) → sda (446.6 GiB)
- VD1 `Data` RAID10: 4× 1.92 TB SATA SSD (MK001920GWSSE) → sdb (3.5 TiB, ext4 partition sdb1, not mounted)
- Debian 12 bookworm, kernel 6.1.0-50-amd64; ESP 512M, root ext4 445G, swap 1G
- NIC `eno1` (active) with static IPv4; other 3 NICs down
