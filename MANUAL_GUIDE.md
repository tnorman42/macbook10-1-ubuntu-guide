# Human-by-Hand Addendum (`MacBook10,1` on Ubuntu 26.04 LTS)

> `tnorman42` (Tim Norman) is a 50-something-year-old curmudgeon of a software engineer (founder, ex-Google, blah blah blah) who is enjoying pushing his AI agents to their limits. This repo is co-developed with Google Antigravity (Gemini) and reviewed by Tim.

Prefer to configure everything yourself without an AI agent? Complete Steps 1–3 of **[BOOTSTRAP.md](BOOTSTRAP.md)** first (Ubuntu installed + `brcmfmac-iommu-fix` installed so Wi-Fi works), then follow the sections below in order.

*Directly tested only on **Apple `MacBook10,1` (2017 12-inch MacBook)** running Ubuntu 26.04.1 LTS (Linux `7.0.0`, GNOME 50 Wayland). Many sections also apply to other pre-T2 Intel MacBooks, but verify your model's PCI/DMI IDs before applying.*

All code lives in the linked standalone/upstream repositories; every section below is optional and independent unless noted.

---

## 1. Verify Wi-Fi IOMMU Fix (`brcmfmac-iommu-fix`)

If you didn't run this during bootstrap:

```bash
sudo apt update && sudo apt install -y git
mkdir -p ~/src && cd ~/src
git clone https://github.com/tnorman42/brcmfmac-iommu-fix.git
cd brcmfmac-iommu-fix
sudo ./install.sh
```

Verify only the Broadcom `14e4:43a3` IOMMU group is `identity` and zero `DMAR` faults appear after connecting to 5 GHz WPA2:

```bash
for g in /sys/kernel/iommu_groups/*/type; do
  printf "%s: %s\n" "$(basename "$(dirname "$g")")" "$(cat "$g")"
done
journalctl -b -k | grep -iE 'DMAR:.*fault|brcmf_msgbuf'
```

*(Reminder: 2015 `BCM4350` firmware does not support WPA3-SAE or 6 GHz — use 2.4/5 GHz + WPA2 or WPA2/WPA3 transition mode.)*

---

## 2. Enable Intel VA-API Hardware Video Decode

OpenGL 4.6 (`Mesa` `iris`) and Vulkan 1.4 (`anv`) work out of the box on Ubuntu 26.04. Add Intel VA-API hardware decode:

```bash
sudo apt install -y intel-media-va-driver vainfo
vainfo --display drm --device /dev/dri/renderD128
```

Confirm the output lists `Intel iHD driver` with `H264`, `HEVC`, and `VP9` decode profiles.

---

## 3. Install Speakers, Headphones & Mic Driver (`CS4208`)

> **Fork note:** PR #80 and PR #81 are merged in [`leifliddy/macbook12-audio-driver`](https://github.com/leifliddy/macbook12-audio-driver). While the live jack-switching PR (`fix/cs4208-live-jack-switch`) is pending merge, clone `tnorman42`'s fork branch below; once merged, use `leifliddy/macbook12-audio-driver` `master`.

```bash
sudo apt install -y dkms linux-headers-$(uname -r) linux-source
cd ~/src
git clone -b fix/cs4208-live-jack-switch https://github.com/tnorman42/macbook12-audio-driver.git
cd macbook12-audio-driver
sudo ./install.cirrus.driver.sh -i
```

Install the WirePlumber 0.5+ rule (4-channel internal speaker TDM upmix + software volume):

```bash
sudo install -Dm644 \
  contrib/wireplumber/wireplumber.conf.d/51-macbook-cs4208-softvol.conf \
  /etc/wireplumber/wireplumber.conf.d/51-macbook-cs4208-softvol.conf
```

*(Optional — prevent browsers/YouTube from pausing when plugging or unplugging headphones:)* Add the following block to the top of `/etc/wireplumber/wireplumber.conf.d/51-macbook-cs4208-softvol.conf` (note that this is a global WirePlumber setting and also disables auto-pause when Bluetooth/USB headphones disconnect):

```text
wireplumber.settings = {
  linking.pause-playback = false
}
```

Reboot (`sudo reboot`) so the new DKMS codec module loads, then pin ALSA Master to 100% and verify:

```bash
amixer -c 0 sset Master 100% unmute
sudo alsactl store
dkms status macbook12-audio-driver
modinfo -n snd-hda-codec-cs420x
```

Test speakers, volume keys, live headphone plug/unplug while playing audio, and internal mic in **Settings → Sound → Input**.

---

## 4. Enable Native 80% Battery Charge Limit (`BCLM`)

> **Fork note:** While the mutex + uevent fix PR (`fix/smc-read-mutex-and-uevent`) is pending merge in [`netlinux-ai/applesmc-next`](https://github.com/netlinux-ai/applesmc-next), clone `tnorman42`'s fork branch below; once merged, use `netlinux-ai/applesmc-next`.

```bash
sudo apt install -y dkms linux-headers-$(uname -r)
cd ~/src
git clone -b fix/smc-read-mutex-and-uevent https://github.com/tnorman42/applesmc-next.git
sudo rm -rf /usr/src/applesmc-next-0.1.6
sudo cp -a ~/src/applesmc-next /usr/src/applesmc-next-0.1.6
sudo sed -i 's/@_PKGBASE@/applesmc-next/g; s/@PKGVER@/0.1.6/g' \
  /usr/src/applesmc-next-0.1.6/dkms.conf
sudo dkms add -m applesmc-next -v 0.1.6
sudo dkms build -m applesmc-next -v 0.1.6
sudo dkms install -m applesmc-next -v 0.1.6
modinfo -n applesmc sbs
sudo modprobe -r applesmc sbs && sudo modprobe sbs && sudo modprobe applesmc
```

Confirm `modinfo -n applesmc sbs` prints paths under `/lib/modules/$(uname -r)/updates/dkms/`.

Tell UPower that `MacBook10,1` supports an end charge threshold (`BCLM`) only *(if on another MacBook model, replace `MacBook10,1` with your `pn` value from `cat /sys/class/dmi/id/modalias`)*:

```bash
sudo tee /etc/udev/hwdb.d/61-battery-local.hwdb >/dev/null <<'EOF'
battery:BAT0:*:dmi:*svnAppleInc.:pnMacBook10,1:*
 CHARGE_LIMIT=_,80
EOF
sudo systemd-hwdb update
sudo udevadm trigger -s power_supply
sudo systemctl restart upower.service
```

Open **GNOME Settings → Power → Battery Charging** and enable **Preserve Battery Health (80%)**, then verify:

```bash
cat /sys/class/power_supply/BAT0/charge_control_end_threshold
```

Expect `80`.

---

## 5. Fix S3 Deep Sleep & Optional SafeSleep (`suspend-then-hibernate`)

### 5A. S3 Deep Sleep (~0.85%/hr drain)

```bash
cd ~/src
git clone https://github.com/tnorman42/macbook-sleep-fix.git
cd macbook-sleep-fix
sudo ./install.sh --s3-only
```

Verify wakeup triggers (`ARPT` and `XHC1` disabled, `LID0` enabled):

```bash
grep -E 'ARPT|XHC1|LID0' /proc/acpi/wakeup
```

### 5B. Optional Encrypted `suspend-then-hibernate` (SafeSleep)

1. Ensure you have a swap file larger than RAM on your LUKS-encrypted root (e.g., `count=10240` for 10 GB on an 8 GB RAM model, or `count=18432` for 18 GB on a 16 GB RAM model):
   ```bash
   sudo swapoff /swap.img 2>/dev/null || true
   sudo dd if=/dev/zero of=/swap.img bs=1M count=18432 status=progress
   sudo chmod 0600 /swap.img
   sudo mkswap /swap.img
   sudo swapon /swap.img
   ```
   Make sure `/swap.img none swap sw 0 0` is in `/etc/fstab`.
2. Find your root filesystem UUID and `/swap.img` physical extent offset (for ext4/xfs; on Btrfs use `sudo btrfs inspect-internal map-swapfile -r /swap.img`):
   ```bash
   findmnt -no UUID -T /swap.img
   sudo filefrag -b$(getconf PAGESIZE) -v /swap.img | awk -F: '$1 ~ /^[[:space:]]*0$/ {sub(/\.\..*/,"",$3); gsub(/[[:space:]]/,"",$3); print $3; exit}'
   ```
3. Add a GRUB drop-in replacing `<UUID>` and `<OFFSET>` (uses POSIX `/bin/sh` append syntax so Ubuntu's `update-grub` preserves existing kernel flags):
   ```bash
   sudo tee /etc/default/grub.d/99-macbook-resume.cfg >/dev/null <<'EOF'
   GRUB_CMDLINE_LINUX_DEFAULT="${GRUB_CMDLINE_LINUX_DEFAULT} resume=UUID=<UUID> resume_offset=<OFFSET> rtc_cmos.use_acpi_alarm=1"
   EOF
   sudo update-grub
   ```
4. Install hibernation hooks (2 hours of S3 before hibernating to 0% drain):
   ```bash
   cd ~/src/macbook-sleep-fix
   sudo ./install.sh --with-hibernate --delay 2h
   ```
5. Reboot, then run both verification scripts:
   ```bash
   sudo ~/src/macbook-sleep-fix/bin/test-s3-rtc.sh
   sudo ~/src/macbook-sleep-fix/bin/test-hibernate-dryrun.sh
   ```

---

## 6. FaceTime HD Webcam (Optional — Off-by-Default Toggle)

1. Install firmware and DKMS driver from [`patjak/facetimehd-firmware`](https://github.com/patjak/facetimehd-firmware) and [`patjak/facetimehd`](https://github.com/patjak/facetimehd) following their READMEs.
2. Install [`tnorman42/facetimehd-toggle`](https://github.com/tnorman42/facetimehd-toggle):
   ```bash
   cd ~/src
   git clone https://github.com/tnorman42/facetimehd-toggle.git
   cd facetimehd-toggle
   sudo ./install.sh
   ```
3. Enable the GNOME top-bar toggle (after logging out/in once on Wayland if needed):
   ```bash
   gnome-extensions enable facetimehd-toggle@tnorman42
   ```
4. Test with `webcam status`, `webcam on`, `webcam off`.

---

## 7. Butterfly Keyboard Bounce Check & Trackpad Tuning (Optional)

Measure raw hardware key bounce timings (ms):

```bash
cd ~/src
git clone https://github.com/tnorman42/evdev-key-bounce-tester.git
sudo python3 ~/src/evdev-key-bounce-tester/key_bounce_tester.py
```

Apply the suggested Bounce Keys delay in GNOME (example `30` ms):

```bash
gsettings set org.gnome.desktop.a11y.keyboard bouncekeys-enable true
gsettings set org.gnome.desktop.a11y.keyboard bouncekeys-delay 30
```

If any physical key is dead, install [`rvaiya/keyd`](https://github.com/rvaiya/keyd) to remap an alternate shortcut. To disable touchpad tap-to-click:

```bash
gsettings set org.gnome.desktop.peripherals.touchpad tap-to-click false
```

---

## 8. AC/Battery Power Policy & System Polish (Optional)

- **Automatic AC/battery power profile + idle-dim (no `sudo`):**
  ```bash
  cd ~/src
  git clone https://github.com/tnorman42/gnome-ac-power-policy.git
  cd gnome-ac-power-policy
  ./install.sh
  ```
- **Lower swappiness for SSD longevity:**
  ```bash
  echo "vm.swappiness=10" | sudo tee /etc/sysctl.d/99-swappiness.conf
  sudo sysctl --system
  ```
- **Reclaim 512 MB RAM from `kdump-tools`** (if you do not collect kernel crash dumps — reclaimed after next reboot):
  ```bash
  sudo apt purge -y kdump-tools
  ```
- **Bluetooth (optional):** If you need Bluetooth on `MacBook10,1`, see [`leifliddy/macbook12-bluetooth-driver`](https://github.com/leifliddy/macbook12-bluetooth-driver).
- **Basic travel firewall:**
  ```bash
  sudo ufw default deny incoming
  sudo ufw enable
  ```
