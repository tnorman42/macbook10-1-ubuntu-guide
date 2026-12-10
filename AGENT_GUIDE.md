# AI-Agent Setup Playbook (`MacBook10,1` on Ubuntu 26.04 LTS)

> `tnorman42` (Tim Norman) is a 50-something-year-old curmudgeon of a software engineer (founder, ex-Google, blah blah blah) who is enjoying pushing his AI agents to their limits. This repo is co-developed with Google Antigravity (Gemini) and reviewed by Tim.

This document is written for an AI coding agent configuring an **Apple `MacBook10,1` (2017 12-inch MacBook)** running **Ubuntu 26.04 LTS** (tested on Ubuntu 26.04.1 LTS, Linux `7.0.0`, GNOME 50 Wayland).

## Agent Ground Rules

1. **Verify hardware first:** Check `cat /sys/class/dmi/id/product_name` (`MacBook10,1`) and `uname -r`. If the machine is a different MacBook model (e.g., `MacBook9,1` or `MacBookPro14,1`), warn the user before proceeding and double-check PCI IDs (`lspci -nn`) and codec IDs (`/proc/asound/card*/codec#*`).
2. **Never hardcode machine-specific identifiers:** Always compute UUIDs, swapfile `resume_offset`, PCI addresses, and usernames dynamically on the live machine.
3. **Ask before disruptive actions:** Always ask the user before running `sudo reboot`, changing GRUB/initramfs, or starting interactive sleep/keyboard tests.
4. **Verify every phase:** Run each phase's verification checks and inspect `journalctl -b -k` for new errors before moving on.
5. **Respect optional phases:** Ask the user up front which optional features they want:
   - Core hardware fixes (recommended for everyone): **Phases 1–5** (Wi-Fi, GPU/VA-API, Audio, 80% Battery Limit, S3 Sleep)
   - SafeSleep hibernation: **Phase 5B**
   - Optional add-ons: **Phase 6** (FaceTime HD webcam toggle), **Phase 7** (Butterfly keyboard diagnostics & `keyd`), **Phase 8** (AC power policy, RAM/swap polish, Bluetooth, travel security hardening).

Use `~/src` for component repos unless the user prefers another directory.

---

## Phase 1: Wi-Fi Reliability (`BCM4350` Per-Device IOMMU Fix)

**Goal:** Keep Intel VT-d (`DMA-FQ`) active across the system while putting only the isolated Broadcom `BCM4350` (`14e4:43a3`) IOMMU group into `identity` mode before `brcmfmac` binds.

1. Confirm PCI ID via `lspci -nn | grep -i broadcom` (expect `14e4:43a3`).
2. If not already installed during bootstrap, clone and install [`tnorman42/brcmfmac-iommu-fix`](https://github.com/tnorman42/brcmfmac-iommu-fix):
   ```bash
   git clone https://github.com/tnorman42/brcmfmac-iommu-fix.git ~/src/brcmfmac-iommu-fix
   cd ~/src/brcmfmac-iommu-fix && sudo ./install.sh
   ```
3. Confirm `/etc/default/grub`, `/etc/default/grub.d/*.cfg`, and `/proc/cmdline` do **not** carry a leftover global `iommu=pt` or `intel_iommu=off`.
4. **Verify:**
   - Only `14e4:43a3`'s IOMMU group reports `identity`; all other `/sys/kernel/iommu_groups/*/type` report `DMA-FQ`.
   - `modprobe --show-depends brcmfmac` shows `/usr/local/sbin/brcmfmac-iommu-identity.sh`.
   - Connect to a 5 GHz WPA2 network and verify `journalctl -b -k | grep -iE 'DMAR:.*fault|brcmf_msgbuf'` returns empty.
   - Remind the user that 2015 `BCM4350` firmware does not support WPA3-SAE or 6 GHz (hotspots should use 2.4/5 GHz + WPA2 or WPA2/WPA3 transition).

---

## Phase 2: GPU & Hardware Video Decode (Intel HD Graphics 615)

**Goal:** Verify full OpenGL/Vulkan acceleration and enable Intel VA-API hardware decode (H.264/HEVC/VP8/VP9).

1. Install Intel media VA-API driver and verification tools:
   ```bash
   sudo apt update && sudo apt install -y intel-media-va-driver vainfo mesa-utils vulkan-tools
   ```
2. **Verify:**
   - `glxinfo -B | grep -E 'OpenGL renderer|accelerated'` shows Intel HD Graphics 615 (`Mesa` `iris`, accelerated).
   - `vainfo --display drm --device /dev/dri/renderD128` shows `Intel iHD driver` with `VAProfileH264*`, `VAProfileHEVC*`, and `VAProfileVP9*` decode profiles.

---

## Phase 3: Internal Speakers, Headphones & Mic (`CS4208`)

**Goal:** Install the `CS4208` DKMS HDA codec driver with S3 EFI restore, 4-channel TDM speaker upmix, 48 kHz/24-bit headphones, and clean live jack switching without pausing media players.

1. **Check upstream PR status first:**
   - Canonical repo: [`leifliddy/macbook12-audio-driver`](https://github.com/leifliddy/macbook12-audio-driver) (PR #80 `dkms.sh` and PR #81 S3 EFI restore are already merged).
   - Check whether `fix/cs4208-live-jack-switch` (live headphone↔speaker switching, active-only jackpoll, mutex locking, clean teardown) has merged into `leifliddy/macbook12-audio-driver` `master`.
   - If **not yet merged**, clone [`tnorman42/macbook12-audio-driver`](https://github.com/tnorman42/macbook12-audio-driver) and check out `fix/cs4208-live-jack-switch`; once merged, clone `leifliddy/macbook12-audio-driver` `master`.
2. Ensure build/DKMS prerequisites are installed (`dkms`, `linux-headers-$(uname -r)`, and `linux-source`, as required by the repo's `install.cirrus.driver.sh` / `dkms.sh`) and run `sudo ./install.cirrus.driver.sh -i`.
3. Install the repo's WirePlumber 0.5+ rule `contrib/wireplumber/wireplumber.conf.d/51-macbook-cs4208-softvol.conf` to `/etc/wireplumber/wireplumber.conf.d/51-macbook-cs4208-softvol.conf`:
   - Confirm it sets `api.alsa.soft-mixer = true`, `device.profile = "output:analog-surround-40+input:analog-stereo"`, and `channelmix.upmix = true` (`simple`) so all 4 internal speaker amp channels are driven with working software volume.
   - Ask the user if they want playback to continue seamlessly when plugging/unplugging headphones (recommended): if so, include `wireplumber.settings = { linking.pause-playback = false }` (from `tnorman42/macbook12-audio-driver` branch `fix/wireplumber-no-pause-on-jack-switch` if not yet upstream). Note transparently that `linking.pause-playback` is a global WirePlumber setting and also disables auto-pause when Bluetooth/USB headphones disconnect.
4. **Reboot** into the newly built DKMS driver, then unmute and pin ALSA Master to 100% (`amixer -c 0 sset Master 100% unmute && sudo alsactl store`).
5. **Verify (after reboot):**
   - `dkms status macbook12-audio-driver` shows `installed` for the running kernel and `modinfo -n snd-hda-codec-cs420x` resolves under `/lib/modules/$(uname -r)/updates/dkms/`.
   - Speakers play clearly with smooth GNOME volume slider & mute.
   - Live headphone plug/unplug works starting from **both** speakers and headphones (including after a 5 s pause) with no fuzziness or silent lockup.
   - Internal mic registers sound in Settings → Sound → Input.
   - After 5 s of silence, `cat /sys/bus/hdaudio/devices/hdaudioC0D0/power/runtime_status` returns `suspended`.

---

## Phase 4: 80% Battery Charge Limit (`BCLM` in GNOME Power Settings)

**Goal:** Enable Apple SMC `BCLM` (`charge_control_end_threshold`) via DKMS and expose it natively in **GNOME Settings → Power → Preserve Battery Health (80%)**.

1. **Check upstream PR status first:**
   - Canonical repo: [`netlinux-ai/applesmc-next`](https://github.com/netlinux-ai/applesmc-next).
   - Check whether `fix/smc-read-mutex-and-uevent` (mutex protection on `read_smc()` in `applesmc_percent_show()` + `power_supply_changed()` uevents on battery hook attach/store) has merged upstream.
   - If **not yet merged**, clone [`tnorman42/applesmc-next`](https://github.com/tnorman42/applesmc-next) branch `fix/smc-read-mutex-and-uevent`; once merged, clone `netlinux-ai/applesmc-next`.
2. Ensure `dkms` and `linux-headers-$(uname -r)` are installed. Stage `applesmc-next` into `/usr/src/applesmc-next-<ver>`, substitute the AUR placeholders in `dkms.conf` (`@_PKGBASE@` → `applesmc-next`, `@PKGVER@` → `<ver>`, e.g. `0.1.6`), build/install via DKMS (`dkms add`, `dkms build`, `dkms install`), verify `modinfo -n applesmc sbs` resolves under `updates/dkms/`, and **reload the new modules live** (`sudo modprobe -r applesmc sbs && sudo modprobe sbs && sudo modprobe applesmc`, or reboot) so the patched modules are active before configuring UPower.
3. Create `/etc/udev/hwdb.d/61-battery-local.hwdb` telling UPower to skip the read-only `charge_control_start_threshold` (`0`) on `MacBook10,1`:
   ```text
   battery:BAT0:*:dmi:*svnAppleInc.:pnMacBook10,1:*
    CHARGE_LIMIT=_,80
   ```
   *(If on a different MacBook model, match its exact `pn` from `/sys/class/dmi/id/modalias`.)*
4. Run `sudo systemd-hwdb update && sudo udevadm trigger -s power_supply && sudo systemctl restart upower.service`.
5. **Verify:**
   - `upower -i /org/freedesktop/UPower/devices/battery_BAT0` reports `charge-threshold-supported: yes` and `charge-end-threshold: 80%`.
   - Have the user toggle **Settings → Power → Preserve Battery Health** ON and verify `/sys/class/power_supply/BAT0/charge_control_end_threshold` flips `100` → `80`.
   - On AC at ~80%, verify `ADP1/online` is `1` and `BAT0/current_now` is `0`.

---

## Phase 5: S3 Deep Sleep & Encrypted `suspend-then-hibernate` (SafeSleep)

### Phase 5A: True S3 Deep Sleep (~0.85%/hr Drain)

1. Clone and install [`tnorman42/macbook-sleep-fix`](https://github.com/tnorman42/macbook-sleep-fix) in safe S3-only mode first:
   ```bash
   git clone https://github.com/tnorman42/macbook-sleep-fix.git ~/src/macbook-sleep-fix
   cd ~/src/macbook-sleep-fix && sudo ./install.sh --s3-only
   ```
2. **Verify:**
   - `cat /sys/power/mem_sleep` includes `[deep]` (or `MemorySleepMode=deep` takes effect on suspend).
   - Apple NVMe `d3cold_allowed` is `0`.
   - `grep -E 'ARPT|XHC1|LID0' /proc/acpi/wakeup` shows `ARPT` and `XHC1` `*disabled`, `LID0` `*enabled`.
   - Ask the user to run a quick 15-second lid-close S3 test and confirm Wi-Fi + audio resume cleanly.

### Phase 5B: Encrypted `suspend-then-hibernate` (Optional — Ask User First)

1. Confirm RAM size (`free -h`) and create/resize an encrypted swap file on the LUKS root filesystem (e.g., `/swap.img` at RAM + 2 GB, `chmod 0600`, `mkswap`, `swapon`, persisted in `/etc/fstab`).
2. Compute the backing root filesystem UUID (`findmnt -no UUID -T /swap.img`) and first physical extent offset (`sudo filefrag -b$(getconf PAGESIZE) -v /swap.img | awk -F: '$1 ~ /^[[:space:]]*0$/ {sub(/\.\..*/,"",$3); gsub(/[[:space:]]/,"",$3); print $3; exit}'`, or `sudo btrfs inspect-internal map-swapfile -r /swap.img` on Btrfs).
3. Add a GRUB drop-in (e.g., `/etc/default/grub.d/99-macbook-resume.cfg`) using **POSIX `/bin/sh` append syntax** (`GRUB_CMDLINE_LINUX_DEFAULT="${GRUB_CMDLINE_LINUX_DEFAULT} resume=UUID=<UUID> resume_offset=<OFFSET> rtc_cmos.use_acpi_alarm=1"` — do **not** overwrite the variable and do **not** use bash `+=`, which fails under Ubuntu's `dash` during `update-grub`), then run `sudo update-grub`.
4. Install hibernation hooks (`--delay 2h` or user's preferred S3-before-hibernate window):
   ```bash
   cd ~/src/macbook-sleep-fix && sudo ./install.sh --with-hibernate --delay 2h
   ```
5. **Verify (after rebooting into the new GRUB cmdline):**
   - `cat /sys/module/rtc_cmos/parameters/use_acpi_alarm` returns `Y`.
   - Run `sudo ~/src/macbook-sleep-fix/bin/test-s3-rtc.sh` (lid-closed 30 s RTC wake test — elapsed time should be ~30 s, not 45 s+).
   - Run `sudo ~/src/macbook-sleep-fix/bin/test-hibernate-dryrun.sh` (in-place kernel `test_resume` verification — returns cleanly without powering off).

---

## Phase 6: FaceTime HD Webcam (Optional — Off-by-Default Privacy Toggle)

1. Install build deps (`dkms`, `curl`, `xz-utils`, `cpio`, `git`, `linux-headers-$(uname -r)`).
2. Clone and extract firmware from [`patjak/facetimehd-firmware`](https://github.com/patjak/facetimehd-firmware) (`make && sudo make install`) and install the DKMS driver from [`patjak/facetimehd`](https://github.com/patjak/facetimehd).
3. Clone and install [`tnorman42/facetimehd-toggle`](https://github.com/tnorman42/facetimehd-toggle):
   ```bash
   git clone https://github.com/tnorman42/facetimehd-toggle.git ~/src/facetimehd-toggle
   cd ~/src/facetimehd-toggle && sudo ./install.sh
   ```
4. Enable the GNOME top-bar toggle as the desktop user (`gnome-extensions enable facetimehd-toggle@tnorman42`, after next Wayland login if needed).
5. **Verify:**
   - `webcam status` reports `OFF`, `lsmod | grep facetimehd` is empty, and `14e4:1570` PCIe `power/control` is `auto`.
   - `webcam on` loads `facetimehd` and creates `/dev/video*`; `webcam off` unloads it cleanly.

---

## Phase 7: Butterfly Keyboard Diagnostics & Trackpad Tuning (Optional)

1. Clone [`tnorman42/evdev-key-bounce-tester`](https://github.com/tnorman42/evdev-key-bounce-tester) and have the user run:
   ```bash
   sudo python3 ~/src/evdev-key-bounce-tester/key_bounce_tester.py
   ```
2. If hardware key chatter/bounce is detected, apply the recommended delay via GNOME Bounce Keys:
   ```bash
   gsettings set org.gnome.desktop.a11y.keyboard bouncekeys-enable true
   gsettings set org.gnome.desktop.a11y.keyboard bouncekeys-delay <MS>
   ```
3. If any physical key is dead/unreliable, optionally install [`rvaiya/keyd`](https://github.com/rvaiya/keyd) and configure user-chosen remaps in `/etc/keyd/default.conf`.
4. Ask the user whether they prefer touchpad tap-to-click disabled (`gsettings set org.gnome.desktop.peripherals.touchpad tap-to-click false`).

---

## Phase 8: AC Power Policy, Performance & Optional Hardening

1. **Automatic AC/Battery Power Policy (Optional):**
   Clone and install [`tnorman42/gnome-ac-power-policy`](https://github.com/tnorman42/gnome-ac-power-policy) as the desktop user (no `sudo`):
   ```bash
   git clone https://github.com/tnorman42/gnome-ac-power-policy.git ~/src/gnome-ac-power-policy
   cd ~/src/gnome-ac-power-policy && ./install.sh
   ```
   Verify unplugging AC switches `powerprofilesctl get` to `power-saver` and plugging AC switches back to `balanced`.
2. **RAM & SSD Polish (Optional):**
   - If `crashkernel=` reserves 512 MB RAM and `kdump-tools` is not needed, remove/disable `kdump-tools` and check `free -h` after reboot.
   - Set `/etc/sysctl.d/99-swappiness.conf` (`vm.swappiness=10`) to reduce swapfile SSD wear while keeping swap available for hibernation.
3. **Bluetooth (Optional):**
   - Out of the box `MacBook10,1` Bluetooth logs missing `brcm/BCM.hcd`. If the user needs Bluetooth, see [`leifliddy/macbook12-bluetooth-driver`](https://github.com/leifliddy/macbook12-bluetooth-driver).
4. **Travel Security Hygiene (Optional — Ask User First):**
   - Enable `ufw` (`sudo ufw default deny incoming && sudo ufw enable`).
   - Disable unused LAN discovery services (`cups-browsed`, `avahi-daemon`, `ModemManager`) if unneeded.
   - Enable NetworkManager per-SSID stable MAC randomization and `systemd-resolved` DNS-over-TLS (`DNSOverTLS=opportunistic`).

---

## Final Post-Reboot Verification Checklist

After a clean reboot, verify every enabled subsystem:

- [ ] **Wi-Fi:** `grep . /sys/bus/pci/devices/*/iommu_group/type` shows `identity` **only** for `14e4:43a3`; 5 GHz WPA2 connected; zero `DMAR` or `brcmf_msgbuf` errors in `journalctl -b -k`.
- [ ] **GPU / Video:** `vainfo` lists Intel `iHD` hardware decode profiles.
- [ ] **Audio:** `snd-hda-codec-cs420x` loaded from `updates/dkms/`; speakers, live headphone plug/unplug, mic, and codec idle `suspended` state all verified.
- [ ] **Battery:** `BAT0/charge_control_end_threshold` is `80`; GNOME Preserve Battery Health toggle works.
- [ ] **Sleep / SafeSleep:** `ARPT`/`XHC1` `*disabled`, `LID0` `*enabled`, Apple NVMe `d3cold_allowed=0`, S3 wake + optional `test-s3-rtc.sh` / `test-hibernate-dryrun.sh` clean.
- [ ] **Webcam (if installed):** Off at boot (`facetimehd` not loaded), toggles cleanly via `webcam` / GNOME top bar.
- [ ] **No unexpected boot errors:** `journalctl -b -p err..emerg --no-pager` contains only expected benign firmware notices.
