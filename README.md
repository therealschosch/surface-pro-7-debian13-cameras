> 🇬🇧 **English** | [🇩🇪 **Deutsch**](README.de.md)

# Microsoft Surface Pro 7 (IPU4P) Cameras on Debian 13 (Trixie): Working Guide (OV5693 & OV8865)

Complete, field-tested step-by-step guide to get **both cameras** (front `OV5693` and rear `OV8865`) working on the standard **Microsoft Surface Pro 7 (non-Plus, Intel Ice Lake IPU4/IPU4P)** running **Debian 13 (Trixie)** with **KDE Plasma / Wayland** (works identically on GNOME).

> **Upstream note:** This guide documents the **Debian 13 (Trixie) integration** on top of the incredible kernel, driver, and tuning work done by the [`linux-surface`](https://github.com/linux-surface/linux-surface) and [`sp7-camera-dkms`](https://github.com/RWS-HeNa93/sp7-camera-dkms) communities (see [Credits & References](#credits--references) below).

![Microsoft Surface Pro 7 running Debian 13 (Trixie), KDE Plasma 6.3.6 (Wayland), linux-surface 7.3.6-1-surface kernel, and working front camera in Google Chrome](images/surface-pro-7-debian13-camera-proof.jpg)

In addition to installing the `linux-surface` kernel and the DKMS camera driver, this guide specifically resolves **four Debian 13 pitfalls** that otherwise cause missing cameras or disabled software debayering when following Fedora-oriented guides:

1. Debian DKMS install path (`updates/dkms/` instead of Fedora's `extra/`)
2. `libcamera 0.4.0` SoftISP incompatibility with `Ccm:` / `Adjust:` tuning files (`IPASoft: Algorithm 'Ccm' not found`)
3. Missing `uaccess` permissions on `/dev/dma_heap/system` & `/dev/udmabuf` (`Could not open any dma-buf provider`)
4. The mandatory Debian PipeWire plugin **`libspa-0.2-libcamera`**

It also includes the proven fix for the **Surface Pro 7 `s2idle` suspend freeze**.

---

## Tested Environment

| Component | Version / Details |
| :--- | :--- |
| **Hardware** | Microsoft Surface Pro 7 *(non-Plus)*, Intel Ice Lake IPU4/IPU4P (`8086:8a19`) |
| **Camera Sensors** | Front: `OV5693` (`CAMF`) · Rear: `OV8865` (`CAMR`) + Focus VCM `DW9719` |
| **OS** | Debian GNU/Linux 13 (Trixie), x86_64 |
| **Kernel** | `linux-image-7.3.6-1-surface` (`linux-surface`) |
| **Touch / Pen** | `iptsd` (`3.1.1`) + `libwacom-surface` |
| **Camera Stack** | `RWS-HeNa93/sp7-camera-dkms` (`sp7-ipu4p/rfcv2`) + `libcamera 0.4.0` + PipeWire `1.4.2` + WirePlumber `0.5.8` |
| **Secure Boot** | Enabled *(via MOK enrollment)* |
| **Browsers** | Google Chrome (`.deb`) & Firefox ESR |

---

## 1. Verify Hardware Controller

First, confirm that you have the regular **Surface Pro 7** (IPU4/IPU4P) rather than a Surface Pro 7+ (IPU6, `8086:9a19`):

```bash
sudo dmidecode -s system-product-name
lspci -nn | grep -iE "multimedia|imaging|camera"
mokutil --sb-state
```

**Expected output:**
- `Surface Pro 7`
- `Intel Corporation Image Signal Processor [8086:8a19]` *(not `8086:9a19`)*
- `SecureBoot enabled` or `disabled` *(relevant for Step 6)*

---

## 2. Install `linux-surface` Kernel, Touch & Stylus Support

The IPU4 camera driver requires the patched kernel and headers from the `linux-surface` project.

### Add the signing key and APT repository

```bash
sudo apt update
sudo apt install -y wget gpg ca-certificates

wget -qO - https://raw.githubusercontent.com/linux-surface/linux-surface/master/pkg/keys/surface.asc \
  | gpg --dearmor \
  | sudo tee /etc/apt/trusted.gpg.d/linux-surface.gpg >/dev/null

echo "deb [arch=amd64] https://pkg.surfacelinux.com/debian release main" \
  | sudo tee /etc/apt/sources.list.d/linux-surface.list

sudo apt update
```

### Install kernel, headers, `libwacom-surface`, and `iptsd`

```bash
sudo apt install -y \
  linux-image-surface \
  linux-headers-surface \
  libwacom-surface \
  iptsd \
  linux-surface-secureboot-mok
```

> **Secure Boot note:** `linux-surface-secureboot-mok` queues the `linux-surface` kernel signing certificate for MOK enrollment using the default one-time password **`surface`** *(if not already enrolled in UEFI)*.

Reboot into the new `linux-surface` kernel:

```bash
sudo reboot
```

*(If the blue MOK Manager screen appears on boot: select **Enroll MOK → Continue → Yes** → enter password `surface` → **Reboot**.)*

**Verification after reboot:**

```bash
uname -r
# Expected: e.g. 7.3.6-1-surface

systemctl list-units "iptsd*" --no-pager
# Expected: iptsd@dev-hidraw*.service loaded active running
```

---

## 3. Install Build Tools, `libcamera`, and the PipeWire Plugin

On Debian 13, make sure to include **`cabextract`** (needed to extract the Intel IPU4P firmware from Microsoft's driver package) and **`libspa-0.2-libcamera`** (without this package, PipeWire/WirePlumber will not expose any `libcamera` cameras to browsers or apps):

```bash
sudo apt install -y \
  dkms build-essential git curl cabextract mokutil \
  libcamera-tools libcamera-ipa libspa-0.2-libcamera \
  gstreamer1.0-libcamera gstreamer1.0-tools \
  gstreamer1.0-plugins-base gstreamer1.0-plugins-good \
  v4l-utils pipewire wireplumber
```

---

## 4. Build the IPU4/IPU4P Camera Driver via DKMS (`sp7-camera-dkms`)

The community project [`RWS-HeNa93/sp7-camera-dkms`](https://github.com/RWS-HeNa93/sp7-camera-dkms) packages the patched IPU4P driver modules (`intel-ipu6`, `intel-ipu6-isys`, `ov5693`, `ov8865`, `dw9719`) for the `linux-surface` `7.3` kernel and automatically downloads & SHA-256-verifies the Intel firmware (`ipu4p_fw.bin`) from Microsoft.

> **Important:** Run the installer **while booted into the `linux-surface` `7.3` kernel**, as a regular user with `sudo` privileges (**not** as `root`).

```bash
git clone https://github.com/RWS-HeNa93/sp7-camera-dkms.git
cd sp7-camera-dkms
bash ./install.sh
```

### Expected Debian-specific error at the end of `install.sh`

The script automatically skips `dnf` on Debian, fetches the firmware, compiles all 5 modules via DKMS, signs them, and installs them properly. At the very end, however, it exits with:

```text
intel-ipu6 -> /lib/modules/7.3.6-1-surface/updates/dkms/intel-ipu6.ko
error: intel-ipu6 was not installed to /lib/modules/7.3.6-1-surface/extra
```

**This is purely cosmetic:** Fedora places DKMS modules in `extra/`, whereas Debian places them in `updates/dkms/`. Confirm the installation succeeded:

```bash
sudo dkms status
# Expected: sp7-ipu4p/rfcv2, 7.3.6-1-surface, x86_64: installed (Original modules exist)
```

---

## 5. Debian 13 Fixes for `libcamera 0.4.0` SoftISP & `dma-buf`

Without these two adjustments, both sensors are detected on Debian 13 (`libcamera 0.4.0`), but **software debayering fails and no usable color stream is produced**.

### 5.1 Adapt IPA tuning files for `libcamera 0.4.0`

The `/etc/libcamera/ipa/simple/ov5693.yaml` and `ov8865.yaml` files installed by `sp7-camera-dkms` use `Ccm:` and `Adjust:` blocks introduced in `libcamera 0.5+`. On Debian 13's `libcamera 0.4.0`, this triggers `IPASoft: Algorithm 'Ccm' not found` and disables the Software ISP.

Back up the originals, write `libcamera 0.4.0`-compatible tuning files (`BlackLevel: 1024`, `Awb`, `Lut`, `Agc`), and symlink them into `/usr/share/libcamera/ipa/simple/`:

```bash
sudo cp -n /etc/libcamera/ipa/simple/ov5693.yaml /etc/libcamera/ipa/simple/ov5693.yaml.libcamera07
sudo cp -n /etc/libcamera/ipa/simple/ov8865.yaml /etc/libcamera/ipa/simple/ov8865.yaml.libcamera07

cat <<'EOF' | sudo tee /etc/libcamera/ipa/simple/ov5693.yaml /etc/libcamera/ipa/simple/ov8865.yaml >/dev/null
%YAML 1.1
---
version: 1
algorithms:
  - BlackLevel:
      blackLevel: 1024
  - Awb:
  - Lut:
  - Agc:
...
EOF

sudo ln -sf /etc/libcamera/ipa/simple/ov5693.yaml /usr/share/libcamera/ipa/simple/ov5693.yaml
sudo ln -sf /etc/libcamera/ipa/simple/ov8865.yaml /usr/share/libcamera/ipa/simple/ov8865.yaml
```

*(Note: Once Debian upgrades to `libcamera >= 0.5`, you can restore the `.libcamera07` backups to also take advantage of the `Ccm` color correction matrices.)*

### 5.2 Add `udev` permissions for `dma-buf` (SoftISP for desktop users)

To prevent `Could not open any dma-buf provider` in non-root desktop sessions, grant `uaccess` permissions to `/dev/udmabuf` and `/dev/dma_heap/system`:

```bash
cat <<'EOF' | sudo tee /etc/udev/rules.d/99-libcamera-dmabuf.rules >/dev/null
KERNEL=="udmabuf", GROUP="video", MODE="0660", TAG+="uaccess"
SUBSYSTEM=="dma_heap", KERNEL=="system", GROUP="video", MODE="0660", TAG+="uaccess"
EOF

sudo udevadm control --reload-rules
sudo udevadm trigger -s dma_heap -s misc
```

---

## 6. Secure Boot: Enroll the DKMS Signing Key (MOK)

If Secure Boot is enabled (`mokutil --sb-state` → `SecureBoot enabled`), the kernel will refuse to load the newly built camera modules until the DKMS key `/var/lib/dkms/mok.pub` is enrolled in UEFI:

```bash
sudo mokutil --import /var/lib/dkms/mok.pub
sudo reboot
```

1. Enter a short one-time password in the terminal.
2. On reboot, in the blue **MOK Management** menu:  
   select **`Enroll MOK` → `Continue` → `Yes`** → enter your one-time password → **`Reboot`**.

*(Alternatively, Secure Boot can be disabled in the Surface UEFI settings.)*

---

## 7. Verify Cameras & PipeWire

After rebooting, verify the full stack:

### Check loaded kernel modules

```bash
lsmod | grep -iE "ipu|ov5693|ov8865|dw9719"
# Expected: intel_ipu6, intel_ipu6_isys, ipu_bridge, ov5693, ov8865, dw9719
```

### Verify `libcamera` SoftISP output

```bash
cam --list
cam -c 1 --info | head -n 15
```

**Expected output:**
```text
Available cameras:
1: Internal front camera (\_SB_.PCI0.I2C2.CAMF)
2: Internal back camera (\_SB_.PCI0.I2C3.CAMR)
Using camera \_SB_.PCI0.I2C2.CAMF as cam0
0: 2584x1944-ABGR8888
```

> **Note:** Seeing `ERROR V4L2 ... 'dw9719 2-000c': Failed to open V4L2 device` is **expected and harmless** — `/etc/modprobe.d/sp7-camera.conf` intentionally sets `options dw9719 devnode=0` to prevent WirePlumber from keeping the rear lens motor continuously powered.

### Verify visibility in PipeWire / WirePlumber

```bash
systemctl --user restart wireplumber
wpctl status | sed -n "/^Video/,/^Settings/p"
```

**Expected output:**
```text
Video
 ├─ Devices:
 │     ... ov5693                              [libcamera]
 │     ... ov8865                              [libcamera]
 ├─ Sources:
 │     ... Built-in Back Camera
 │  *  ... Built-in Front Camera
```

---

## 8. Enable Cameras in Browsers & Desktop Apps

Because the sensors are exposed via **PipeWire** rather than legacy `/dev/video*` nodes, PipeWire WebRTC support must be enabled in your browser:

- **Google Chrome / Chromium:**  
  Open `chrome://flags/#enable-webrtc-pipewire-camera` → set to **`Enabled`** → relaunch Chrome.
- **Firefox / Firefox ESR (system-wide policy for all users):**
  ```bash
  sudo mkdir -p /etc/firefox/policies /etc/firefox-esr/policies
  echo '{"policies":{"Preferences":{"media.webrtc.camera.allow-pipewire":{"Value":true,"Status":"default"}}}}' \
    | sudo tee /etc/firefox/policies/policies.json /etc/firefox-esr/policies/policies.json >/dev/null
  ```
  *(Or manually in `about:config`: set `media.webrtc.camera.allow-pipewire` to `true`.)*
- **Legacy V4L2 apps (e.g., Zoom, OBS, Discord):**  
  Launch them through the `libcamerify <app>` wrapper (from `libcamera-tools`), or optionally configure `v4l2loopback`.

---

## 9. Recommended Bonus Fix: Surface Pro 7 `s2idle` Suspend Freeze

The Surface Pro 7 firmware only supports `s2idle` (*Modern Standby*). On Linux, waking from `s2idle` can result in a black screen / hard freeze caused by Intel Panel Self Refresh (`PSR`) and the `ipts` touchscreen module.

### 1. Disable Intel Panel Self Refresh (PSR) in GRUB

```bash
grep -q "i915.enable_psr=0" /etc/default/grub || \
  sudo sed -i 's/^GRUB_CMDLINE_LINUX_DEFAULT="\(.*\)"/GRUB_CMDLINE_LINUX_DEFAULT="\1 i915.enable_psr=0"/' /etc/default/grub
sudo update-grub
```

### 2. Unload & reload `ipts` cleanly across suspend/resume

```bash
sudo mkdir -p /usr/lib/systemd/system-sleep
cat <<'EOF' | sudo tee /usr/lib/systemd/system-sleep/surface-ipts.sh >/dev/null
#!/bin/sh
case "$1" in
  pre)  /sbin/modprobe -r ipts 2>/dev/null || true ;;
  post) /sbin/modprobe ipts 2>/dev/null || true ;;
esac
EOF
sudo chmod +x /usr/lib/systemd/system-sleep/surface-ipts.sh
```

After the next reboot, verify `i915.enable_psr=0` is active via `cat /proc/cmdline`.

---

## Credits & References

Getting the Surface Pro 7 IPU4P cameras running on Linux is the result of years of hard engineering by upstream developers and the Linux Surface community. This Debian 13 guide simply bridges the last distro-specific gaps on top of their work:

- **[RWS-HeNa93/sp7-camera-dkms](https://github.com/RWS-HeNa93/sp7-camera-dkms)** – DKMS packaging for `linux-surface` `7.3.x`, automatic Microsoft firmware fetcher (`ipu4p_fw.bin`), sensor patches, and modprobe defaults (`mirror`, `vcm`, `dw9719`).
- **Ruslan Bay ([ruslanbay/ipu4-drivers](https://github.com/ruslanbay/ipu4-drivers))** and co-authors – Author of the IPU4P upstream RFC patch series, building on the mainline Intel IPU6 driver and **Antti Laakso**'s IPU7 series.
- **rylos** & **D. Manresa** – Sensor driver fixes for `ov5693` and `ov8865` ([linux-surface/kernel#181](https://github.com/linux-surface/kernel/pull/181), [linux-surface/linux-surface#2252](https://github.com/linux-surface/linux-surface/pull/2252)).
- **ConsultingFuture4200 ([ConsultingFuture4200/sp7-camera](https://github.com/ConsultingFuture4200/sp7-camera))** – Decoded the Windows driver's camera color-tuning files (`OV5693` color correction matrices).
- **The [linux-surface](https://github.com/linux-surface/linux-surface) project & contributors in [Discussion #1353](https://github.com/linux-surface/linux-surface/discussions/1353)** – Maintainers of the patched Surface kernel, `iptsd` touch/pen daemon, `libwacom-surface`, and the central hub for upstream camera progress.
- **Early Surface Pro 7 camera pioneers:** [georgemihaila/sp7-ipu4-camera](https://github.com/georgemihaila/sp7-ipu4-camera) and [Elefantenjongleur/surface-pro-7-camera](https://github.com/Elefantenjongleur/surface-pro-7-camera).
- **[libcamera](https://libcamera.org/) & [PipeWire](https://pipewire.org/) / WirePlumber** – Software ISP (SoftISP) debayering and modern camera routing for Wayland & browsers.

---

## Disclaimer & License

This guide is provided as-is without warranty; building out-of-tree DKMS kernel modules replaces stock kernel modules on your system. All upstream drivers, patches, and Intel firmware remain subject to their respective licenses.

(done with a lot of support by Gemini 4 Neon high in Antigravity)
