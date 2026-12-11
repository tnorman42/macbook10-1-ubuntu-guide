# Ubuntu on MacBook10,1 (2017 12-inch MacBook) — AI-Agent-First Guide

> Maintained by Tim Norman ([`@tnorman42`](https://github.com/tnorman42)). Co-developed with Google Antigravity (Gemini 4 Neon) and reviewed by Tim.

An **instructions-only** guide to turning a 2017 12-inch Apple MacBook (`MacBook10,1`, fanless Intel Core m3/i5/i7) into a fast, quiet, long-battery-life Ubuntu Linux machine where **Wi-Fi, 4-channel speakers, live headphone switching, mic, GPU/VA-API video decode, S3 deep sleep (~0.85%/hr), encrypted SafeSleep (`suspend-then-hibernate`), 80% SMC battery health limit, on-demand FaceTime HD webcam, and butterfly keyboard debounce** all work cleanly.

This repository intentionally contains **only documentation and instructions — zero code**. Every driver, hook, daemon, extension, and diagnostic tool lives in its own focused repository (linked below).

## Choose Your Path

1. **AI-Agent Path (Recommended):**
   - Start with **[BOOTSTRAP.md](BOOTSTRAP.md)** — the bare minimum manual steps to install Ubuntu, get online, and install your AI coding agent.
   - Then hand your agent **[AGENT_GUIDE.md](AGENT_GUIDE.md)** and let it configure, test, and verify everything with you.
2. **Human-by-Hand Addendum:**
   - Prefer doing every step manually? Follow **[BOOTSTRAP.md](BOOTSTRAP.md)** (Steps 1–3) and then **[MANUAL_GUIDE.md](MANUAL_GUIDE.md)**.

## Hardware Support Matrix

*Directly tested on **Apple `MacBook10,1` (2017 12-inch MacBook)** running **Ubuntu 26.04.1 LTS (Linux `7.0.0`, GNOME 50 Wayland)**. Many components also apply to `MacBook9,1` (2016), `MacBook8,1` (2015), and other pre-T2 Intel MacBooks, though only `MacBook10,1` has been directly tested here.*

| Feature | Out of the Box on Ubuntu 26.04 | After Following This Guide | Component Repo |
| :--- | :--- | :--- | :--- |
| **Display / Intel HD 615 GPU** | Works (OpenGL 4.6, Vulkan 1.4) | + VA-API hardware video decode (`iHD`) | Ubuntu `intel-media-va-driver` |
| **Keyboard & Force Touch Trackpad** | Works (`applespi` in mainline Linux) | + measured butterfly debounce & optional remaps | [`evdev-key-bounce-tester`](https://github.com/tnorman42/evdev-key-bounce-tester), [`rvaiya/keyd`](https://github.com/rvaiya/keyd) |
| **Wi-Fi (`BCM4350`, `14e4:43a3`)** | Crashes on WPA2/5 GHz on Ubuntu `7.0.0-45`–`48` (Intel VT-d `DMAR` fault) | Stable 5 GHz WPA2 (~400 MBit/s), VT-d kept on everywhere else | [`brcmfmac-iommu-fix`](https://github.com/tnorman42/brcmfmac-iommu-fix) |
| **Speakers, Headphones & Mic (`CS4208`)** | Silent (no upstream driver) | 4-ch TDM speakers, 48 kHz/24-bit headphones, live plug/unplug, mic, S3/S4 wake | [`leifliddy/macbook12-audio-driver`](https://github.com/leifliddy/macbook12-audio-driver) |
| **80% Battery Charge Limit (`BCLM`)** | Always charges to 100% | Native GNOME 50 *Preserve Battery Health (80%)* toggle | [`applesmc-next`](https://github.com/netlinux-ai/applesmc-next) *(see fork notes below)* |
| **S3 Deep Sleep & SafeSleep** | High drain / NVMe & Wi-Fi resume hangs / lid-closed RTC never wakes | ~0.85%/hr S3 → 2h encrypted `suspend-then-hibernate` (0% drain) | [`macbook-sleep-fix`](https://github.com/tnorman42/macbook-sleep-fix) |
| **FaceTime HD Webcam (`14e4:1570`)** | No driver | Off-by-default privacy & battery toggle (GNOME top bar + CLI) | [`patjak/facetimehd`](https://github.com/patjak/facetimehd), [`facetimehd-toggle`](https://github.com/tnorman42/facetimehd-toggle) |
| **AC / Battery Power Switching** | Manual profile toggle | Automatic `balanced` (AC) ↔ `power-saver` (battery) + `idle-dim` | [`gnome-ac-power-policy`](https://github.com/tnorman42/gnome-ac-power-policy) |
| **Bluetooth (`BCM4350C0` UART)** | Missing firmware (`BCM.hcd`) | Optional — see [`leifliddy/macbook12-bluetooth-driver`](https://github.com/leifliddy/macbook12-bluetooth-driver) | Upstream optional |

## Known Hardware Limitations

- **No WPA3-SAE or 6 GHz Wi-Fi:** The 2015 Broadcom `BCM4350` hardware/firmware (`7.35.180.133`) only supports WPA2 on 2.4 GHz and 5 GHz. Configure routers and mobile hotspots for **2.4/5 GHz + WPA2** (or **WPA2/WPA3 transition mode**), not WPA3-only or 6 GHz.
- **No Apple `.clm_blob` / NVRAM in generic Linux firmware:** Without extracting Apple's proprietary blobs from macOS, a few region-specific channels (e.g. EU 2.4 GHz ch 12–13 and 5 GHz DFS ch 100–144) stay disabled. Standard channels (1–11, 36–64, 149–165) work normally.
- **Internal speakers are hardware-locked to 44.1 kHz:** The `MacBook10,1` internal speaker amp TDM bus runs at 44.1 kHz (matching macOS CoreAudio), while the headphone jack supports 44.1 kHz and 48 kHz (24-bit).

## Fork vs. Upstream Tracking

Where fixes have open upstream pull requests, this guide points to `tnorman42`'s fork branch until merged, then switches to the canonical upstream repo:

| Component | Canonical Upstream | Current Status |
| :--- | :--- | :--- |
| **Wi-Fi (`brcmfmac` IOMMU)** | Upstream Linux (`brcmfmac`) | Regression `f0ba5fd51ff2` (backported into Ubuntu `7.0.0-45.45` via `LP: #2173979`, still in `7.0.0-48.48`) is already fixed upstream in [`7ed5dce55fa8`](https://git.kernel.org/linus/7ed5dce55fa8393972b1bf2bf5af1c818c5e7dc2). Use [`brcmfmac-iommu-fix`](https://github.com/tnorman42/brcmfmac-iommu-fix) until Ubuntu backports `7ed5dce55fa8`, then uninstall cleanly. |
| **CS4208 Audio** | [`leifliddy/macbook12-audio-driver`](https://github.com/leifliddy/macbook12-audio-driver) | **Use canonical upstream `master`** — PR #80 (`dkms.sh`), PR #81 (S3 EFI restore), and PR #85 (live jack switching) are all merged upstream, and `install.cirrus.driver.sh -i` auto-installs the 4-channel WirePlumber config. *(Optional no-pause WirePlumber tweak is documented in the guides.)* |
| **Battery Charge Limit** | [`netlinux-ai/applesmc-next`](https://github.com/netlinux-ai/applesmc-next) | Mutex + UPower uevent fix (`fix/smc-read-mutex-and-uevent`) is open on [`tnorman42/applesmc-next`](https://github.com/tnorman42/applesmc-next). |

## Standalone Component Repos

All code extracted from this setup lives in single-purpose, public-domain (`CC0-1.0`) repositories:

- [`tnorman42/brcmfmac-iommu-fix`](https://github.com/tnorman42/brcmfmac-iommu-fix) — Per-device Intel IOMMU `identity` hook for Broadcom `brcmfmac` PCIe Wi-Fi
- [`tnorman42/macbook-sleep-fix`](https://github.com/tnorman42/macbook-sleep-fix) — S3 deep-sleep & encrypted `suspend-then-hibernate` hooks and test scripts
- [`tnorman42/facetimehd-toggle`](https://github.com/tnorman42/facetimehd-toggle) — Off-by-default privacy/power toggle + GNOME Shell indicator for `facetimehd`
- [`tnorman42/gnome-ac-power-policy`](https://github.com/tnorman42/gnome-ac-power-policy) — Event-driven UPower D-Bus AC/battery profile & `idle-dim` switcher
- [`tnorman42/evdev-key-bounce-tester`](https://github.com/tnorman42/evdev-key-bounce-tester) — Zero-dependency raw `evdev` keyboard bounce/chatter timing tester

## License

Dedicated to the public domain under **CC0 1.0 Universal** ([LICENSE](LICENSE)). No rights reserved; no attribution required.
