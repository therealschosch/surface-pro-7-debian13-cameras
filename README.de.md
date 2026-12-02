> [🇬🇧 **English**](README.md) | 🇩🇪 **Deutsch**

# Microsoft Surface Pro 7 (IPU4P) Kameras unter Debian 13 (Trixie): Praxis-Anleitung (OV5693 & OV8865)

Vollständige, in der Praxis getestete Schritt-für-Schritt-Anleitung, um **beide Kameras** (Front `OV5693` und Rückseite `OV8865`) auf dem regulären **Microsoft Surface Pro 7 (ohne Plus, Intel Ice Lake IPU4/IPU4P)** unter **Debian 13 (Trixie)** mit **KDE Plasma / Wayland** zum Laufen zu bringen (funktioniert analog unter GNOME).

> **Hinweis:** Diese Anleitung dokumentiert die **Debian-13-Integration** auf Basis der großartigen Kernel-, Treiber- und Tuning-Arbeit der [`linux-surface`](https://github.com/linux-surface/linux-surface)- und [`sp7-camera-dkms`](https://github.com/RWS-HeNa93/sp7-camera-dkms)-Community (siehe [Danksagung & Quellen](#danksagung--quellen) unten).

![Microsoft Surface Pro 7 unter Debian 13 (Trixie), KDE Plasma 6.3.6 (Wayland), Kernel 7.3.6-1-surface mit laufender Frontkamera in Google Chrome](images/surface-pro-7-debian13-camera-proof.jpg)

Sie deckt neben dem `linux-surface`-Kernel und dem DKMS-Kameratreiber gezielt **vier Debian-13-spezifische Stolpersteine** ab, die in den Fedora-orientierten Anleitungen sonst zu fehlenden Kameras oder schwarzem Bild führen:

1. Debian-DKMS-Pfad (`updates/dkms/` statt Fedoras `extra/`)
2. `libcamera 0.4.0` SoftISP-Inkompatibilität mit `Ccm:`/`Adjust:`-Tuning-Dateien (`IPASoft: Algorithm 'Ccm' not found`)
3. Fehlende `uaccess`-Rechte auf `/dev/dma_heap/system` & `/dev/udmabuf` (`Could not open any dma-buf provider`)
4. Das unter Debian zwingend erforderliche PipeWire-Plugin **`libspa-0.2-libcamera`**

Zusätzlich enthält die Anleitung den bewährten Fix gegen das **Surface-Pro-7-`s2idle`-Standby-Koma**.

---

## Getestete Umgebung

| Komponente | Version / Wert |
| :--- | :--- |
| **Hardware** | Microsoft Surface Pro 7 *(ohne Plus)*, Intel Ice Lake IPU4/IPU4P (`8086:8a19`) |
| **Kamerasensoren** | Front: `OV5693` (`CAMF`) · Rückseite: `OV8865` (`CAMR`) + Fokus-Motor `DW9719` |
| **Betriebssystem** | Debian GNU/Linux 13 (Trixie), x86_64 |
| **Kernel** | `linux-image-7.3.6-1-surface` (`linux-surface`) |
| **Touch / Stift** | `iptsd` (`3.1.1`) + `libwacom-surface` |
| **Kamera-Stack** | `RWS-HeNa93/sp7-camera-dkms` (`sp7-ipu4p/rfcv2`) + `libcamera 0.4.0` + PipeWire `1.4.2` + WirePlumber `0.5.8` |
| **Secure Boot** | Aktiviert *(via MOK-Enrollment)* |
| **Browser** | Google Chrome (`.deb`) & Firefox ESR |

---

## 1. Hardware-Controller verifizieren

Zuerst sicherstellen, dass es sich um das reguläre **Surface Pro 7** (IPU4/IPU4P) handelt und nicht um ein Surface Pro 7+ (IPU6, `8086:9a19`):

```bash
sudo dmidecode -s system-product-name
lspci -nn | grep -iE "multimedia|imaging|camera"
mokutil --sb-state
```

**Erwartete Ausgabe:**
- `Surface Pro 7`
- `Intel Corporation Image Signal Processor [8086:8a19]` *(kein `8086:9a19`)*
- `SecureBoot enabled` oder `disabled` *(für Schritt 6 relevant)*

---

## 2. `linux-surface`-Kernel, Touch & Stift installieren

Der IPU4-Kameratreiber benötigt die Kernel-Patches und Header des `linux-surface`-Projekts.

### Signaturschlüssel & Paketquelle hinzufügen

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

### Kernel, Header, `libwacom-surface` & `iptsd` installieren

```bash
sudo apt install -y \
  linux-image-surface \
  linux-headers-surface \
  libwacom-surface \
  iptsd \
  linux-surface-secureboot-mok
```

> **Hinweis zu Secure Boot:** Das Paket `linux-surface-secureboot-mok` reiht das Zertifikat für den `linux-surface`-Kernel mit dem Standard-Einmal-Passwort **`surface`** in den MOK-Manager ein *(falls es noch nicht im UEFI hinterlegt ist)*.

Jetzt in den neuen `linux-surface`-Kernel neu starten:

```bash
sudo reboot
```

*(Falls beim Start der blaue MOK-Manager erscheint: **Enroll MOK → Continue → Yes** → Passwort `surface` → **Reboot**.)*

**Verifikation nach dem Neustart:**

```bash
uname -r
# Erwartet: z. B. 7.3.6-1-surface

systemctl list-units "iptsd*" --no-pager
# Erwartet: iptsd@dev-hidraw*.service loaded active running
```

---

## 3. Build-Werkzeuge, `libcamera` & PipeWire-Plugin installieren

Unter Debian 13 müssen neben `dkms` und `libcamera` zwingend **`cabextract`** (für das Extrahieren der Intel-IPU4P-Firmware aus dem Microsoft-Treiberpaket) sowie **`libspa-0.2-libcamera`** (damit PipeWire/WirePlumber die `libcamera`-Sensoren überhaupt an Browser und Apps weiterreicht) installiert werden:

```bash
sudo apt install -y \
  dkms build-essential git curl cabextract mokutil \
  libcamera-tools libcamera-ipa libspa-0.2-libcamera \
  gstreamer1.0-libcamera gstreamer1.0-tools \
  gstreamer1.0-plugins-base gstreamer1.0-plugins-good \
  v4l-utils pipewire wireplumber
```

---

## 4. IPU4/IPU4P-Kameratreiber per DKMS bauen (`sp7-camera-dkms`)

Das Community-Projekt [`RWS-HeNa93/sp7-camera-dkms`](https://github.com/RWS-HeNa93/sp7-camera-dkms) bündelt den gepatchten IPU4P-Treiber (`intel-ipu6`, `intel-ipu6-isys`, `ov5693`, `ov8865`, `dw9719`) passend für den `linux-surface` `7.3`-Kernel und lädt die verifizierte Intel-Firmware (`ipu4p_fw.bin`) automatisch von Microsoft herunter.

> **Wichtig:** Das Skript muss **unter dem laufenden `linux-surface` `7.3`-Kernel** als normaler Benutzer (mit `sudo`-Rechten, **nicht** als `root`) ausgeführt werden.

```bash
git clone https://github.com/RWS-HeNa93/sp7-camera-dkms.git
cd sp7-camera-dkms
bash ./install.sh
```

### Bekannte Debian-Besonderheit am Ende von `install.sh`

Das Skript überspringt `dnf` unter Debian automatisch, lädt die Firmware, baut alle 5 Kernelmodule per DKMS, signiert sie und installiert sie sauber. Ganz am Ende bricht es jedoch mit folgender Meldung ab:

```text
intel-ipu6 -> /lib/modules/7.3.6-1-surface/updates/dkms/intel-ipu6.ko
error: intel-ipu6 was not installed to /lib/modules/7.3.6-1-surface/extra
```

**Das ist rein kosmetisch:** Fedora installiert DKMS-Module nach `extra/`, Debian regulär nach `updates/dkms/`. Prüfe den erfolgreichen Stand mit:

```bash
sudo dkms status
# Erwartet: sp7-ipu4p/rfcv2, 7.3.6-1-surface, x86_64: installed (Original modules exist)
```

---

## 5. Debian-13-Fixes für `libcamera 0.4.0` SoftISP & `dma-buf`

Ohne diese beiden Anpassungen werden die Kameras zwar erkannt, liefern unter Debian 13 (`libcamera 0.4.0`) aber **kein Farbbild**!

### 5.1 Tuning-Dateien an `libcamera 0.4.0` anpassen

Die von `sp7-camera-dkms` installierten `/etc/libcamera/ipa/simple/ov5693.yaml` und `ov8865.yaml` verwenden die Algorithmen `Ccm:` und `Adjust:`, die erst ab `libcamera 0.5+` existieren. `libcamera 0.4.0` bricht dadurch mit `IPASoft: Algorithm 'Ccm' not found` ab und deaktiviert das Software-Debayering komplett.

Originale sichern und auf die von `libcamera 0.4.0` unterstützten Algorithmen (`BlackLevel: 1024`, `Awb`, `Lut`, `Agc`) umstellen sowie nach `/usr/share/libcamera/ipa/simple/` verlinken:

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

*(Hinweis: Nach einem künftigen Upgrade auf `libcamera >= 0.5` können die gesicherten `.libcamera07`-Dateien wieder zurückgespielt werden, um zusätzlich die Farbkorrektur-Matrizen `Ccm` zu nutzen.)*

### 5.2 `udev`-Rechte für `dma-buf` (SoftISP für Desktop-Benutzer)

Damit `libcamera` in normalen Benutzer-Sessions nicht an `Could not open any dma-buf provider` scheitert, erhalten `/dev/udmabuf` und `/dev/dma_heap/system` eine `uaccess`-Regel:

```bash
cat <<'EOF' | sudo tee /etc/udev/rules.d/99-libcamera-dmabuf.rules >/dev/null
KERNEL=="udmabuf", GROUP="video", MODE="0660", TAG+="uaccess"
SUBSYSTEM=="dma_heap", KERNEL=="system", GROUP="video", MODE="0660", TAG+="uaccess"
EOF

sudo udevadm control --reload-rules
sudo udevadm trigger -s dma_heap -s misc
```

---

## 6. Secure Boot: DKMS-Signaturschlüssel registrieren (MOK)

Falls Secure Boot aktiv ist (`mokutil --sb-state` → `SecureBoot enabled`), verweigert der Kernel das Laden der neu gebauten Kameramodule, bis der von DKMS generierte Schlüssel `/var/lib/dkms/mok.pub` im UEFI registriert wurde:

```bash
sudo mokutil --import /var/lib/dkms/mok.pub
sudo reboot
```

1. Im Terminal ein kurzes Einmal-Passwort vergeben.
2. Beim Neustart im blauen **MOK Management**-Bildschirm:  
   **`Enroll MOK` → `Continue` → `Yes`** → Einmal-Passwort eingeben → **`Reboot`**.

*(Alternativ kann Secure Boot im Surface-UEFI deaktiviert werden.)*

---

## 7. Verifikation der Kameras & PipeWire

Nach dem Neustart prüfen:

### Kernelmodule geladen?

```bash
lsmod | grep -iE "ipu|ov5693|ov8865|dw9719"
# Erwartet: intel_ipu6, intel_ipu6_isys, ipu_bridge, ov5693, ov8865, dw9719
```

### `libcamera` SoftISP liefert Farbbild?

```bash
cam --list
cam -c 1 --info | head -n 15
```

**Erwartete Ausgabe:**
```text
Available cameras:
1: Internal front camera (\_SB_.PCI0.I2C2.CAMF)
2: Internal back camera (\_SB_.PCI0.I2C3.CAMR)
Using camera \_SB_.PCI0.I2C2.CAMF as cam0
0: 2584x1944-ABGR8888
```

> **Hinweis:** Die Meldung `ERROR V4L2 ... 'dw9719 2-000c': Failed to open V4L2 device` ist **normal und beabsichtigt** – `/etc/modprobe.d/sp7-camera.conf` setzt bewusst `options dw9719 devnode=0`, damit der Fokusmotor der Rückkamera nicht dauerhaft Strom zieht.

### In PipeWire / WirePlumber sichtbar?

```bash
systemctl --user restart wireplumber
wpctl status | sed -n "/^Video/,/^Settings/p"
```

**Erwartete Ausgabe:**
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

## 8. Kameras in Browsern & Desktop-Apps freischalten

Da die Kameras über **PipeWire** (statt klassischem `/dev/video*`) bereitgestellt werden, muss PipeWire-WebRTC im Browser aktiv sein:

- **Google Chrome / Chromium:**  
  `chrome://flags/#enable-webrtc-pipewire-camera` öffnen → auf **`Enabled`** stellen → Browser neu starten.
- **Firefox / Firefox ESR (systemweit für alle Benutzer per Policy):**
  ```bash
  sudo mkdir -p /etc/firefox/policies /etc/firefox-esr/policies
  echo '{"policies":{"Preferences":{"media.webrtc.camera.allow-pipewire":{"Value":true,"Status":"default"}}}}' \
    | sudo tee /etc/firefox/policies/policies.json /etc/firefox-esr/policies/policies.json >/dev/null
  ```
  *(Alternativ manuell in `about:config`: `media.webrtc.camera.allow-pipewire = true`.)*
- **Klassische V4L2-Apps (z. B. Zoom, OBS, Discord):**  
  Entweder über den Wrapper `libcamerify <programmname>` starten oder optional `v4l2loopback` nutzen.

---

## 9. Empfohlener Zusatz-Fix: Surface Pro 7 `s2idle`-Standby-Koma beheben

Das Surface Pro 7 unterstützt in der Firmware ausschließlich `s2idle` (*Modern Standby*). Unter Linux kann es dabei beim Aufwachen zu einem schwarzen Bildschirm / Freeze kommen (Intel Panel Self Refresh `PSR` + `ipts`-Touchscreen-Modul).

### 1. Intel Panel Self Refresh (PSR) in GRUB deaktivieren

```bash
grep -q "i915.enable_psr=0" /etc/default/grub || \
  sudo sed -i 's/^GRUB_CMDLINE_LINUX_DEFAULT="\(.*\)"/GRUB_CMDLINE_LINUX_DEFAULT="\1 i915.enable_psr=0"/' /etc/default/grub
sudo update-grub
```

### 2. `ipts` beim Suspend/Resume sauber ent- und neu laden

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

Nach dem nächsten Neustart mit `cat /proc/cmdline` prüfen, dass `i915.enable_psr=0` aktiv ist.

---

## Danksagung & Quellen

Dass die IPU4P-Kameras des Surface Pro 7 unter Linux funktionieren, ist das Ergebnis jahrelanger Entwicklungsarbeit von Upstream-Entwicklern und der Linux-Surface-Community. Diese Debian-13-Anleitung schließt lediglich die letzten distributionsspezifischen Lücken auf Basis ihrer Vorarbeit:

- **[RWS-HeNa93/sp7-camera-dkms](https://github.com/RWS-HeNa93/sp7-camera-dkms)** – DKMS-Paketierung für `linux-surface` `7.3.x`, automatischer Microsoft-Firmware-Download (`ipu4p_fw.bin`), Sensor-Patches und Modprobe-Defaults (`mirror`, `vcm`, `dw9719`).
- **Ruslan Bay ([ruslanbay/ipu4-drivers](https://github.com/ruslanbay/ipu4-drivers))** und Co-Autoren – Autor der IPU4P-Upstream-RFC-Patch-Serie, aufbauend auf dem Mainline-Intel-IPU6-Treiber und **Antti Laakso**s IPU7-Serie.
- **rylos** & **D. Manresa** – Sensor-Treiber-Fixes für `ov5693` und `ov8865` ([linux-surface/kernel#181](https://github.com/linux-surface/kernel/pull/181), [linux-surface/linux-surface#2252](https://github.com/linux-surface/linux-surface/pull/2252)).
- **ConsultingFuture4200 ([ConsultingFuture4200/sp7-camera](https://github.com/ConsultingFuture4200/sp7-camera))** – Dekodierung der Windows-Kamera-Tuning-Dateien (`OV5693`-Farbmatrizen).
- **Das [linux-surface](https://github.com/linux-surface/linux-surface)-Projekt & alle Mitwirkenden in [Discussion #1353](https://github.com/linux-surface/linux-surface/discussions/1353)** – Pflege des gepatchten Surface-Kernels, `iptsd` (Touch/Stift), `libwacom-surface` und zentraler Treffpunkt für den Upstream-Fortschritt.
- **Frühe Surface-Pro-7-Kamera-Pioniere:** [georgemihaila/sp7-ipu4-camera](https://github.com/georgemihaila/sp7-ipu4-camera) und [Elefantenjongleur/surface-pro-7-camera](https://github.com/Elefantenjongleur/surface-pro-7-camera).
- **[libcamera](https://libcamera.org/) & [PipeWire](https://pipewire.org/) / WirePlumber** – Software-ISP (SoftISP) Debayering und modernes Kamera-Routing für Wayland & Browser.

---

## Haftungsausschluss & Lizenz

Diese Anleitung wird ohne Gewähr bereitgestellt; das Bauen von Out-of-Tree-DKMS-Kernelmodulen ersetzt Standard-Kernelmodule auf dem System. Alle Upstream-Treiber, Patches und die Intel-Firmware unterliegen ihren jeweiligen Lizenzen.

(done with a lot of support by Gemini 4 Neon high in Antigravity)
