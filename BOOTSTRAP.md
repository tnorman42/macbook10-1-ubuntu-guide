# Minimal Human Bootstrap (`MacBook10,1`)

> `tnorman42` (Tim Norman) is a 50-something-year-old curmudgeon of a software engineer (founder, ex-Google, blah blah blah) who is enjoying pushing his AI agents to their limits. This repo is co-developed with Google Antigravity (Gemini) and reviewed by Tim.

Do **only** these 5 short steps by hand to get Ubuntu installed, get reliable internet access, and hand the rest of the setup to your AI coding agent.

*(Doing everything manually instead? Finish Steps 1–3 here, then switch to [MANUAL_GUIDE.md](MANUAL_GUIDE.md).)*

## What You Need

- A **USB-C hub with Power Delivery passthrough** (the `MacBook10,1` only has one USB-C port — plugging in a USB stick and charger at the same time makes installation painless).
- A **USB flash drive** (8 GB+) flashed with **Ubuntu 26.04 LTS Desktop** (64-bit `amd64`).
- A **smartphone with USB tethering** (easiest way to get online during install before the Wi-Fi IOMMU fix is installed) — *or* see the one-time GRUB note in Step 3.

## Step 1: Flash & Boot the Ubuntu Installer

1. Flash the Ubuntu 26.04 LTS ISO onto your USB stick (using Balena Etcher, Rufus, or `dd`).
2. Plug the USB stick into your `MacBook10,1` via the USB-C hub and power on while holding the **`Option` (`Alt`)** key.
3. Select **EFI Boot** (orange USB icon) → **Try or Install Ubuntu**.

## Step 2: Install Ubuntu

1. Connect your phone via USB and enable **USB tethering** so the installer has stable internet (the built-in Broadcom `BCM4350` Wi-Fi card crashes on WPA2 networks until Step 3's IOMMU fix is installed).
2. Run the Ubuntu installer:
   - Choose **Erase disk and install Ubuntu** (or dual-boot if preferred).
   - Under **Advanced features**, selecting **LVM with encryption (LUKS)** is strongly recommended — this guide's encrypted SafeSleep (`suspend-then-hibernate`) assumes a LUKS-encrypted root.
3. Reboot when installation finishes and log into your new Ubuntu desktop.

## Step 3: Get Reliable Wi-Fi Online

Because `MacBook10,1`'s `BCM4350` (`14e4:43a3`) hits Intel VT-d `DMAR` faults on WPA2 networks until our per-device IOMMU hook is installed:

- **Option A (Recommended — USB tether):** Keep your phone tethered over USB, open Terminal, and install `git` plus [`brcmfmac-iommu-fix`](https://github.com/tnorman42/brcmfmac-iommu-fix):
  ```bash
  sudo apt update && sudo apt install -y git
  mkdir -p ~/src && cd ~/src
  git clone https://github.com/tnorman42/brcmfmac-iommu-fix.git
  cd brcmfmac-iommu-fix
  sudo ./install.sh
  ```
  You can now unplug USB tethering and connect directly to 2.4 GHz or 5 GHz **WPA2** Wi-Fi.
- **Option B (No USB tether):** At the GRUB menu on first boot *(tap `Esc` right after power-on if Ubuntu's GRUB menu is hidden)*, press `e`, append `iommu=pt` to the `linux` line, and press `Ctrl+X` to boot. Connect to WPA2 Wi-Fi, run the `brcmfmac-iommu-fix` commands above, and reboot — `iommu=pt` was one-time only, so the next boot will have full VT-d protection everywhere except the Wi-Fi card.

## Step 4: Install Your AI Coding Agent

Install whichever terminal/IDE AI coding agent you prefer (for example, Google Antigravity CLI, Claude Code, Codex CLI, or Gemini CLI) using its official install instructions, and authenticate it.

## Step 5: Hand Off to Your AI Agent

Clone this guide locally (or point your agent straight at its GitHub URL):

```bash
cd ~/src
git clone https://github.com/tnorman42/macbook10-1-ubuntu-guide.git
```

Then start your AI agent and give it this prompt:

> Read `~/src/macbook10-1-ubuntu-guide/AGENT_GUIDE.md` and walk me through setting up this MacBook10,1 phase by phase. Verify my hardware first, ask before any reboot, sleep test, or GRUB change, and verify each phase cleanly before moving to the next.
