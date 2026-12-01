<p align="center">
  <img width="760" alt="Open-Source PC110 logo" src="Docs/branding/open-source-pc110-logo.png" />
</p>

<h1 align="center">Open-Source IBM Palm Top PC110</h1>

<p align="center">
  A complete, open-source reverse engineering of the IBM Palm Top PC110: schematics, PCB layouts,
  ROM and firmware dumps, chip analysis, optical scans, hardware mods, and system tools.
</p>

<p align="center">
  <a href="https://apps.apple.com/us/app/pc-110/id6801404183"><img width="144" height="48" align="middle" alt="Download PC 110 on the App Store" src="https://toolbox.marketingtools.apple.com/api/badges/download-on-the-app-store/black/en-us?size=250x83" /></a>&nbsp;&nbsp;
  <a href="https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas"><img width="162" height="48" align="middle" alt="Get PC110 on Google Play" src="Docs/branding/google-play-badge.svg" /></a>&nbsp;&nbsp;
  <a href="https://apps.microsoft.com/detail/9P4QHSVPL2VF"><img width="133" height="48" align="middle" alt="Get PC110 Atlas from the Microsoft Store" src="Docs/branding/microsoft-store-badge.png" /></a>&nbsp;&nbsp;
  <a href="https://www.meta.com/experiences/pc110-atlas/1424274187425765/"><img width="162" height="48" align="middle" alt="Get PC110 Atlas on the Meta Horizon Store" src="Docs/branding/meta-horizon-store-link.svg" /></a>&nbsp;&nbsp;
  <a href="https://snapcraft.io/pc110-atlas"><img width="162" height="48" align="middle" alt="Get PC110 Atlas from the Snap Store" src="Docs/branding/snap-store-link.svg" /></a>
</p>

<p align="center">
  <a href="https://github.com/ahmadexp/Open-Source-PC110/wiki"><strong>Wiki / project story</strong></a>
  ·
  <a href="PCB/PC110-Schematics-Combined.pdf"><strong>Combined schematics</strong></a>
  ·
  <a href="Discovery/Service-Manual/"><strong>Service manual</strong></a>
  ·
  <a href="Mods/ROADMAP.md"><strong>Modernization roadmap</strong></a>
  ·
  <a href="Mods/"><strong>Mods</strong></a>
  ·
  <a href="Software/"><strong>Software</strong></a>
</p>

<p align="center">
  <img width="360" alt="IBM Palm Top PC110 hardware" src="https://github.com/user-attachments/assets/a9495e3b-ffd1-410e-bfda-8d170861e6be" />
  <img width="360" alt="PC110 reverse-engineering view" src="https://github.com/user-attachments/assets/035395bb-da18-442e-9486-4e40237b8320" />
</p>

A complete, open-source reverse engineering of the **IBM Palm Top PC110** (type 2431, 1995), a Japanese-market, 486-class subnotebook co-developed by IBM Japan and Ricoh / RIOS Systems. This repository gathers everything needed to understand, repair, recreate, and modernize the machine: recreated schematics and PCB layouts, die-level chip analysis, firmware and BIOS dumps with disassembly, high-resolution optical and X-ray scans, datasheets, and hardware mods.

> **Goal:** preserve the PC110 in full, signal-for-signal, so it can be rebuilt, repaired, emulated, and reimagined long after the last original board has corroded away.

---

## PC110 Atlas platform compatibility

PC110 Atlas brings the PC110 hardware reference and emulator to modern devices.
Google Play, Microsoft Store, Meta Horizon Store, and pending channels checked November 15, 2026. Other entries retain their earlier verification dates.

### Released editions

| Platform / channel | Compatibility | Download or installation | Availability |
| --- | --- | --- | --- |
| iPhone and iPad | iOS / iPadOS 17 or later | [App Store](https://apps.apple.com/us/app/pc-110/id6801404183) | Available; 1.0.2 (65), released October 7, 2026 |
| iPhone Duo adaptation | Native iOS edition with adaptive inner/outer-display layouts and hinge alignment | [App Store](https://apps.apple.com/us/app/pc-110/id6801404183) | Available in 1.0.2 (65); simulator-tested, with physical-device and guest-runtime validation pending |
| Apple Watch | watchOS 10 or later, paired iPhone | [App Store companion](https://apps.apple.com/us/app/pc-110/id6801404183) | Available; live display, controls, and guest audio from the iPhone session |
| Apple Vision Pro | visionOS 2 or later | [App Store](https://apps.apple.com/us/app/pc-110/id6801404183) | Available; native visionOS edition with local emulation and an interactive 3D PC110 |
| Meta Quest | Meta Quest 2, Quest Pro, Quest 3, and Quest 3S with tracked controllers | [Meta Horizon Store](https://www.meta.com/experiences/pc110-atlas/1424274187425765/) | Free Early Access release. Explore the 3D laptop, PCB layers, schematics, and history. |
| Apple TV | tvOS 17 or later | [App Store](https://apps.apple.com/us/app/pc-110/id6801404183) | Available; hardware, schematics, and history reference with Siri Remote navigation |
| Android phones, tablets, and foldables | Android 8.0 or later with a 64-bit ARM64 or x86-64 runtime | [Google Play](https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas) | 1.1.6 (12) is active in production. Includes ZIP media import and fold-aware controls. |
| Android XR | Compatible 64-bit Android XR headset | [Google Play](https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas) | Included in Android 1.1.6. The optional 3D laptop is a simulator-tested preview. Physical input and performance checks remain open. |
| Wear OS / PC110 Live | Wear OS 3 or later; paired Android phone with matching app and Google Play services | [Google Play companion](https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas) | Available; 1.1.1 (1000007), published October 8, 2026; live display, controls, and optional guest audio |
| Chromebooks and Android gaming handhelds | Compatible Android runtime with Google Play; same Android requirements above | [Google Play](https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas) | Included in Android 1.1.0; resizable workspace and controller support, with physical-device validation still pending |
| Mac App Store edition | macOS 14 or later, Apple M1 or later | [Mac App Store](https://apps.apple.com/us/app/pc-110/id6801404183) | Available |
| Mac desktop / Homebrew | macOS 12 or later; Intel and Apple silicon | [Intel DMG](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/download/desktop-v1.0.0/pc110-atlas-1.0.0-macos-x64.dmg), [Apple silicon DMG](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/download/desktop-v1.0.0/pc110-atlas-1.0.0-macos-arm64.dmg), or [Homebrew instructions](https://github.com/ahmadexp/homebrew-pc110-atlas#install) | Available; Developer ID signed and Apple notarized |
| Windows / Microsoft Store | Windows 10 build 19041 or later, x64 | [PC110 Atlas on the Microsoft Store](https://apps.microsoft.com/detail/9P4QHSVPL2VF) | Available for free |
| Windows installers | Windows 10 or later, x64 | [MSI](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/download/desktop-v1.0.0/pc110-atlas-1.0.0-windows-x64.msi) or [EXE](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/download/desktop-v1.0.0/pc110-atlas-1.0.0-windows-x64.exe) | Available |
| Windows / Chocolatey | Windows 10 or later, x64 | [Chocolatey Community package](https://community.chocolatey.org/packages/pc110-atlas/1.0.0) | Approved September 23, 2026; `choco install pc110-atlas` |
| Ubuntu / Snap Store | amd64 and arm64; Linux with snapd | [Snap Store](https://snapcraft.io/pc110-atlas) | Available on stable; `sudo snap install pc110-atlas` |
| Linux / APT | amd64 and arm64; tested on Ubuntu 24.04 | [Signed APT repository and setup](https://ahmadexp.github.io/homebrew-pc110-atlas/) | Available; DEB packages |
| Linux / YUM and DNF | x86_64 and aarch64; compatible RPM distributions | [Signed YUM/DNF repository and setup](https://ahmadexp.github.io/homebrew-pc110-atlas/) | Available; RPM packages |
| Pinokio launcher | Pinokio 8.2+; supported macOS, Windows x64, and Linux x64/ARM64 editions | [Public launcher and installation guide](https://github.com/ahmadexp/pc110-atlas-pinokio) | Available; launches the matching installed edition, not a separate emulator |

### Previews and pending distribution

| Platform / channel | Compatibility | Access or release record | Status |
| --- | --- | --- | --- |
| Amazon Fire tablets | Fire OS with API 26+ and a 64-bit ARM64 runtime | [Android source release](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-android-1.1.6) | Separate build tested on an Android simulator. Fire tablet testing and Amazon Appstore availability remain unverified. |
| Raspberry Pi / Pi-Apps | Compatible ARM64 desktop, tested on Raspberry Pi 5 | [Download the 1.0.1 ARM64 review package](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/desktop-v1.0.1) | Available to install manually. Six OS-image tests passed on the fork. [Pi-Apps PR #3051](https://github.com/Botspot/pi-apps/pull/3051) remains open, with two upstream checks failing before app validation. |
| IRIX / Unix X11 | Experimental IRIX 6.5, MIPS n32 target | [Source test kit](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/irix-v1.0.0) and [build instructions](https://github.com/ahmadexp/homebrew-pc110-atlas/blob/main/unix/README.md) | Source only; frontend tested on Linux X11, with SGI hardware testing still required |

### Edition and device notes

- On Meta Quest, point at a key, the TrackPoint, or the pen pad and press the trigger to see its lesson on the laptop LCD. Select **Explore hardware** to open the board and schematic viewers. The Quest edition requires no BIOS or disk image and does not run guest software.
- Apple TV is a reference edition, not a QEMU emulator, and does not import firmware or disk images.
- Apple Watch and Wear OS display a paired phone's running session. QEMU does not run on the watch. Wear OS physical pairing and audio validation remain pending.
- Android requires a 64-bit operating system, not just a 64-bit processor. Android TV / Google TV, cars, 32-bit Android, and Amazon Vega OS are not supported. Physical foldable, Chromebook, handheld/controller, XR, Wear OS, and Fire validation remains incomplete; implementation does not mean every device has been tested.
- The Mac App Store and Homebrew apps are separate editions. The portable desktop 1.0.0 packages for Mac, Windows, and Linux do not include guest audio. The Microsoft Store edition and Raspberry Pi review build are distributed separately.
- Linux packages require compatible system libraries and a graphical desktop. The smaller Unix edition requires a C99 compiler, GNU make, and X11 development libraries.
- Import your own legally obtained compatible system media where supported; guest operating-system compatibility varies by edition.

See [desktop downloads and checksums](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/desktop-v1.0.0),
the [distribution validation record](https://github.com/ahmadexp/homebrew-pc110-atlas/blob/main/desktop/DISTRIBUTION_VALIDATION.md),
and the [Android 1.1.6 corresponding source](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-android-1.1.6). The [wiki status table](https://github.com/ahmadexp/Open-Source-PC110/wiki/Platform-compatibility#previews-and-pending-channels) also covers browser, Tizen, and PlayStation development.

## Start here

| If you want to... | Go here |
|---|---|
| Install PC110 Atlas on your device | [Platform compatibility and downloads](#pc110-atlas-platform-compatibility) |
| Understand the full reverse-engineering journey | [Wiki / A Tribute to the IBM PC110](https://github.com/ahmadexp/Open-Source-PC110/wiki) |
| Repair or inspect original hardware | [Unofficial service manual](Discovery/Service-Manual/) and [power sequence guide](Discovery/Power-Sequence/) |
| Review the recreated boards | [PCB projects](PCB/) and [combined schematic PDF](PCB/PC110-Schematics-Combined.pdf) |
| Explore the custom chips and ROMs | [Components](Components/) and [Flash / ROM dumps](Components/Flash/) |
| Work on emulation or system software | [Discovery notes](Discovery/), [PS2 tools](Software/), and [PC110 emulators & FPGA cores](#pc110-emulators--fpga-cores) |
| Build a modernized PC110 variant | [Mods](Mods/) including ITX boards, CPU upgrade work, RAM expansion, and TFT replacement |
| Find related community projects | [Squadtak: BIOS, emulation, mechanical models, and peripherals](#community-resources) |

## Repository map

| Folder | What you'll find |
|--------|------------------|
| [**Wiki**](https://github.com/ahmadexp/Open-Source-PC110/wiki) | The polished project story and guided tour: why the PC110 matters, how the board was reconstructed, and where to start. |
| [**`PCB/`**](PCB/) | Recreated **KiCad schematics and PCB layouts** for the mainboard, PSU, keyboard membrane, docking station, modem, and 16 MB RAM module. Includes a [combined schematic PDF](PCB/PC110-Schematics-Combined.pdf), fab files, BOMs, and 3D renders. |
| [**`Components/`**](Components/) | **Chip-level reverse engineering**: die-level analysis (with John McMaster), firmware/BIOS/ROM dumps for six chips, disassembly, emulators, and the internal 4 MB disk image. |
| [**`Discovery/`**](Discovery/) | **Deep-dive subsystem notes** for each major chip and bus, plus an unofficial, comprehensive **service & technical reference manual**, a **live hardware dump** from a running unit, and a reverse-engineering of IBM's `PS2.EXE` tool. Start here to understand how it all fits together. |
| [**`Software/`**](Software/) | **Tools for the PC110** — including **PS2TUI**, **PS2GUI**, and **COMrade**, the serial bridge for DOS and Windows 95 control. |
| [**`Mods/`**](Mods/) | **Hardware modifications and redesigns**: ITX-form-factor recreations, a CPU upgrade adapter, a new docking station, a +4 MB RAM mod, a TFT display swap, and Altium ports. |
| [**`Optical/`**](Optical/) | **High-resolution optical scans, X-ray captures, and individual copper-layer images** of every board and the custom chips. |
| [**`Datasheets/`**](Datasheets/) | Datasheets, pinouts, and connector maps for the chips and connectors across the motherboard and peripheral boards. |
| [**`Docs/`**](Docs/) | The project's story — ["A Tribute to the IBM PC110"](Docs/) — covering the sanding, scanning, decapping, and schematic-extraction journey. |

---

## Recreated PCBs ([`PCB/`](PCB/))

All boards are recreated in **KiCad 9.0** (requires the [Alternate KiCad Library](https://alternatekicadlibrary.com/)), with fab files and BOMs.

| Board | Description | Layers |
|-------|-------------|--------|
| Mainboard | Motherboard | 10 |
| PSU | Power supply | 4 |
| Keyboard | Keyboard membrane | 2 + 2 |
| Docking Station | Port expansion | 4 |
| Modem | 14.4 kbps internal modem | 6 |
| RAM-16MB | 16 MB RAM module | 4 |

**[Combined schematic PDF →](PCB/PC110-Schematics-Combined.pdf)**

### Mother Board
- Schematic

<img width="756" alt="Mainboard schematic" src="https://github.com/user-attachments/assets/9c982810-b3e1-4d82-ad55-4d1de2c18353" />

- Layout

<img width="753" alt="Mainboard layout" src="https://github.com/user-attachments/assets/24e71d16-02dd-4cf2-a335-273538d7219c" />

### Power Supply
- Schematic

<img width="727" alt="PSU schematic" src="https://github.com/user-attachments/assets/f9e14b88-f7f9-4c00-bfa1-00295bc050f9" />

- Layout

<img width="766" alt="PSU layout" src="https://github.com/user-attachments/assets/467c653b-4416-476a-ba74-c6799add9fb2" />

### Keyboard Membrane
- Schematic

<img width="675" alt="Keyboard schematic" src="https://github.com/user-attachments/assets/98c4f22a-432f-49ea-99f2-28a8ce58fc91" />

- Layout

<img width="895" alt="Keyboard layout" src="https://github.com/user-attachments/assets/28b69eb5-7d7e-4dd0-a96d-93a32787889b" />

### Port Expansion (Docking Station)
- Schematic

<img width="754" alt="Dock schematic" src="https://github.com/user-attachments/assets/e7c5dda2-cd30-4ed0-bb2a-d4e0f0acf984" />

- Layout

<img width="856" alt="Dock layout" src="https://github.com/user-attachments/assets/54e36843-14c5-4dc8-8dfd-77612298fb27" />

### 14.4 kbps Internal Modem
- Schematic

<img width="638" alt="Modem schematic" src="https://github.com/user-attachments/assets/727293b9-b339-4447-a33d-4b19658e620c" />

- Layout

<img width="659" alt="Modem layout" src="https://github.com/user-attachments/assets/9f466b57-1cae-421f-9bf0-a55499aed11d" />

### 16 MB RAM Module
- Schematic

<img width="747" alt="RAM schematic" src="https://github.com/user-attachments/assets/29b935ec-0abb-413a-bb73-6f45181ac445" />

- Layout

<img width="326" alt="RAM layout front" src="https://github.com/user-attachments/assets/63ea09f8-2a62-4767-a2ea-7ffe4497582d" />
<img width="296" alt="RAM layout back" src="https://github.com/user-attachments/assets/5574484b-f86c-4c51-978d-42033861f85c" />

---

## Component Reverse Engineering ([`Components/`](Components/))

### Die-level investigation

A collaboration with [John McMaster](https://siliconpr0n.org/archive/doku.php?id=ibm:pc110) — laser-decapped chips with high-resolution die imaging.

| Designator | Part | Function | Notes |
|------------|------|----------|-------|
| U61 | VL82C420FC5 | "SCAMP IV" chipset (DMA, PIC, PIT, RTC) | [Notes](Components/U61-VL82C420FC5/) |
| U35 | Pluto | Custom I/O gate array | [Notes](Components/U35-Pluto/) |
| U21 | Bowman | Custom system-controller gate array | [Notes](Components/U21-Bowman/) |
| U75 | D17137AGT | TrackPoint controller | [Notes](Components/U75-D17137AGT/) |

### Flash & ROM dumps

Raw readouts plus reverse-engineering analysis (reports, extracted strings, hexdumps, disassembly, and in some cases emulators) for the programmable chips. See [`Components/Flash/`](Components/Flash/).

| Chip | Size | Role |
|------|------|------|
| [Intel E28F002BXT](Components/Flash/E28F002BXT/) | 256 KiB | Main/system **BIOS** (IBM VGA-compatible, APM) — includes BIOS disassembly project |
| [OKI MSM538032E](Components/Flash/OKI-MSM538032E/) | 1 MiB | Japanese/system **font mask ROM** |
| [Eon EN29F040A](Components/Flash/EN29F040A/) | 512 KiB | **Modem/fax board** flash |
| [Mitsubishi M38813E4HP](Components/Flash/M38813E4HP/) | ~16 KiB | **Keyboard controller** firmware (U67) |
| [Mitsubishi M38223E4HP](Components/Flash/M38223E4HP/) | ~16 KiB | **Power-sense** MCU firmware (U6) — includes an emulator |
| [Atmel AT29LV512](Components/Flash/AT29LV512/) | 64 KiB | SanDisk PCMCIA ATA FlashDisk controller (68000) |

### Internal disk image

Images of the PC110's internal 4 MB solid-state drive in [`Components/Internal-Disk-Image/`](Components/Internal-Disk-Image/) (raw `.img` and PowerQuest `.PQI`).

---

## Discovery — subsystem deep-dives ([`Discovery/`](Discovery/))

Reconstructed from schematic recreations, firmware disassembly, die scans, and the datasheets of architectural-twin parts.

| Folder | Subject |
|--------|---------|
| [**Service-Manual**](Discovery/Service-Manual/) | Unofficial comprehensive service & technical reference manual — **start here** |
| [Chipset](Discovery/Chipset/) | VLSI VL82C420 "SCAMP IV" system controller, full pin map |
| [Bowman](Discovery/Bowman/) | U21 main system-controller ASIC |
| [Pluto](Discovery/Pluto/) | U35 I/O gate array (with 6502 disassembler) |
| [65535](Discovery/65535/) | C&T F65535 flat-panel/CRT VGA controller |
| [ES488](Discovery/ES488/) | ESS ES488F "AudioDrive" + YM3812 (OPL2) FM chain |
| [Modem](Discovery/Modem/) | MN195001 single-chip fax engine |
| [PSU-MB-M38](Discovery/PSU-MB-M38/) | U6 M38223E4HP power-sense MCU + connector map |
| [Power-Sequence](Discovery/Power-Sequence/) | Power-on sequence & "won't power on" repair guide |
| [Trackpoint](Discovery/Trackpoint/) | U75 µPD17137A pointing-device controller |
| [Debug](Discovery/Debug/) | 80486SX debug / JTAG headers + a homebrew debug pod |
| [PS2](Discovery/PS2/) | IBM's `PS2.EXE` configuration tool, fully reverse-engineered — including the hidden `_@` commands |
| [Live-Dump](Discovery/Live-Dump/) | Chipset / BIOS / OS state captured from a **running PC110** over a serial link |

---

## Modifications & redesigns ([`Mods/`](Mods/))

| Project | Description |
|---------|-------------|
| [PC110-ITX](Mods/PC110-ITX/) | An ITX-form-factor motherboard reimplementing the PC110, with original BGA parts converted to QFP for easier assembly |
| [PC110-ITX-all-in-one](Mods/PC110-ITX-all-in-one/) | ITX variant that merges the motherboard and docking-station PSU into one board |
| [CPU Upgrade](Mods/CPU%20Upgrade/) | BGA-to-socket adapter work toward a faster CPU (shares the VL82C420 with Taka's 230cs upgrade) |
| [NewDock](Mods/NewDock/) | A redesigned docking station as a standalone KiCad project |
| [RAS4](Mods/RAS4/) | Enables an extra 4 MB of internal RAM by repurposing `VL_D12` as `RAS#4` |
| [TFT](Mods/TFT/) | TFT display replacement, including a BIOS patch image |
| [Altium](Mods/Altium/) | The PCB projects ported from KiCad to Altium |

---

## Optical scans & X-rays ([`Optical/`](Optical/))

High-resolution optical scans, X-ray captures, and individual copper-layer images of every board and the custom chips — including the full 10-layer copper stack of the mainboard, x-rays of the BGA/QFN packages, and corner-stitch die photos for the 486SX, VL82C420, F65535, Bowman, and Pluto. See [`Optical/README.md`](Optical/).

---

## Community

Join the discussion, ask questions, and share your work:

**Discord:** [discord.gg/WvRh6C6WT](https://discord.gg/WvRh6C6WT)
**Facebook group:** [IBM PC110 community](https://www.facebook.com/groups/985746629171739)

---

## How can you help?

- **Review** the schematics and PCB layouts to spot bugs, errors, and issues.
- **Verify** the layout against the schematic and against real hardware.
- **Find** missing datasheets for the custom and undocumented parts.
- **Contribute** firmware / ROM analysis and disassembly.
- **[Fund the next iteration of PCBA](https://gofund.me/716b7dae)** so we can fabricate and test the recreated motherboard.

---

## Press

Featured on **Hackaday**:
- [Reverse Engineering The IBM PC110, One PCB At A Time](https://hackaday.com/2025/04/06/reverse-engineering-the-ibm-pc110-one-pcb-at-a-time/)

Featured on **Taka's blog**:
- [PC110 New PSU](https://garakutaen.sakura.ne.jp/misc2/MlogmP3.html#e0318)
- [PC110 PCB Pattern](https://garakutaen.sakura.ne.jp/misc2/MlogmP1.html#e0130)
- [PC110 PCB Layout creation](https://garakutaen.sakura.ne.jp/misc2/MlogmP2.html#e0208)
- [PC110 New Docking Station PCB](https://garakutaen.sakura.ne.jp/misc2/MlogmP3.html#e0324)
- [X-ray photos of the inside of the PC110's LSI](https://garakutaen.sakura.ne.jp/misc2/MlogmP2.html#e0225)

**Jeff Geerling's YouTube Channel**:
- [Reverse engineering Episode](https://youtu.be/p7IvioiveOo?si=PUlHSzOhwXYEpZJ3&t=217)

**LGR YouTube Channel**:
- [LGR Vlog: VCFMW20](https://www.youtube.com/watch?v=yIwXQicYClw&t=7595s)

**VCFMW20 YouTube Channel**:
- [Archaeology of the IBM PC110](https://www.youtube.com/watch?v=8Uja7g9hQlo)

---

## Acknowledgements

This project would not have been possible without **Kevin Moonlight** (microcontroller ROM extraction), **Mike Lycett** (fundraiser & coordination), **Nick Rogers** (debugging & verification), **John McMaster** (high-resolution die imaging), **CLC / Fred Nielsen** (decapping & silicon prep), and the wider **open hardware & retrocomputing community**.

---

## PC110 Emulators & FPGA cores

**[PC110-EMU](https://github.com/ahmadexp/PC110-EMU)**: an experimental emulator built around the *real* machine artifacts documented here. It boots the actual PC110 BIOS, runs PC DOS and Personaware, and loads the power-sense and keyboard-controller MCU firmware and the Japanese font flash — the very dumps that live in this repository's [`Components/Flash/`](Components/Flash/) folder.

Highlights:

- Boots the real PC110 BIOS and runs **PC DOS** and supported **Personaware** disk images, including the ROM-backed graphical **Easy-Setup** screen.
- Renders the Personaware launcher with **Japanese DBCS glyphs** pulled from the PC110 font flash ([`MSM538032E`](Components/Flash/OKI-MSM538032E/)).
- Loads the **M38223** power-sense MCU and **M38813** MELPS 740 keyboard-controller firmware for diagnostics and controller responses.
- Models the **front LCD status strip** (the startup `IBM` segment display, time, disk, PMCU, KBC, speaker, and setup state).
- Two frontends: a native **macOS SwiftUI** app for bring-up and diagnostics, and a **portable CMake** build (Linux / Windows / macOS) with a headless runner and an optional SDL2 GUI.
- Rich diagnostics: copy-ready CPU state, traces, memory, and text-screen dumps.

> The emulator ships **no copyrighted ROMs** — use the legally obtained dumps from hardware you own. This repo documents where those dumps come from and what each one does.

The macOS frontend running **Personaware**, with live diagnostics and the modeled front LCD:

<img width="900" alt="PC110 EMU running Personaware with diagnostics and front LCD" src="https://github.com/ahmadexp/PC110-EMU/raw/main/Docs/images/pc110-emu-personaware-dashboard.png" />

The ROM-backed graphical **BIOS Easy-Setup** screen:

<img width="640" alt="PC110 BIOS Easy-Setup screen" src="https://github.com/ahmadexp/PC110-EMU/raw/main/Docs/images/easy-setup-bios.png" />

**[Get the emulator → ahmadexp/PC110-EMU](https://github.com/ahmadexp/PC110-EMU)**

**[PC110-QEMU](https://github.com/ahmadexp/pc110-qemu)**: a QEMU based emulator for the PC110 with support for the BIOS and is able to boot into DOS7 and run Personaware.

It turns out stock QEMU can run the PC110's software once you give it the handful of PC110-specific
hardware bits the software insists on. PC110-QEMU adds three small QEMU device models, all fed by
the *real* ROM dumps archived in this repository:

- **`pc110-fontrom`** — the banked 1 MB **kanji font ROM** (I/O port `0x1160` selects one of 128 ×
  8 KB banks into a window at `0xDE000`, exactly the mechanism DOS/V's `$FONT.SYS` probes), fed by
  the [MSM538032E dump](Components/Flash/OKI-MSM538032E/). This is what makes Personaware's
  Japanese text render.
- **`pc110-chipset`** — a VLSI/SCAMP + power-MCU shim with an optional full-ROM shadow overlay,
  enough to boot the **real PC110 BIOS** ([E28F002BXT dump](Components/Flash/E28F002BXT/)) on QEMU.
- **`pc110-setupcfg`** — a SeaBIOS-safe config-register + power-MCU interface for the Easy-Setup
  program.

With those in place (`-cpu 486 -m 20M -vga cirrus -device pc110-fontrom,romfile=...`):

- **Personaware**, IBM's Japanese pen-centric GUI, boots to its full home screen in ~20 s — every
  applet (Schedule, ToDo, Notebook, Address, EMail, FAX, IR, WorldClock, DrawMemo, …), live clock,
  working mouse, and sharp DBCS kanji rendered from the real font ROM.
- The graphical **BIOS Easy-Setup** runs under SeaBIOS too: the LZW-compressed setup image is
  extracted from the BIOS flash and chain-loaded by a custom floppy boot sector that enters it
  exactly like the real BIOS does — full main menu, config screens, and the bird mascot — and
  exiting Easy-Setup drops you back into Personaware, just like on the real machine.

The repo also ships the supporting tooling: the LZW Easy-Setup extractor, the Easy-Setup boot
loader (with exit/restart routed back to the hard disk), a partition-dump → bootable-disk
converter (the PC110's internal disk images are partition dumps that need an MBR prepended), and
build/run scripts. No ROMs or disk images are included — supply your own legally obtained dumps,
which this repository documents how to make.

**[Get it → ahmadexp/pc110-qemu](https://github.com/ahmadexp/pc110-qemu)**

**[PC110_MiSTer](https://github.com/ahmadexp/PC110_MiSTer)**: the PC110 as an **FPGA core** — not
emulation but a hardware reimplementation, targeting the **MiSTer** platform (**DE10-Nano**) and built
on the `ao486` core infrastructure. Like the emulators above, it is fed by the *real* dumps archived
here.

Verified milestone: **a zero-error POST, IBM Easy-Setup with working keyboard navigation, and an
unattended PC DOS J7.0/V boot into the PersonaWare V1.0 desktop.**

What the core implements, and where it lines up with this repository:

- **486-class CPU** (forced 30 MHz) plus the AT peripheral set — IDE, floppy, VGA, keyboard, mouse.
- **The stock PC110 memory map**: 4 MiB planar RAM + a 16 MiB expansion module — i.e. the factory 20 MB
  configuration documented in [`Discovery/RAM-Module`](Discovery/RAM-Module/readme.md).
- **256 KiB flash mapped at `C0000h–FFFFFh`** — the [E28F002BXT BIOS dump](Components/Flash/E28F002BXT/).
- **Font-ROM banking** with a 1 MiB font image — the [MSM538032E dump](Components/Flash/OKI-MSM538032E/)
  and the `0x1160` bank-select mechanism, which is what makes Japanese text render.
- **PCMCIA and CMOS** interfaces, the **inking** interface
  ([`Discovery/Inking`](Discovery/Inking/)), and PC110-specific board **I/O decode**.

The project is refreshingly candid about its scope — it calls itself *"an engineering core, not yet a
cycle-exact replacement for the whole PC110 planar,"* and documents which parts are **measured** versus
**placeholder** separately. Building needs **Quartus 17.0.2** (provided via a Docker container), with
scripts for ROM preparation, build, and deployment to MiSTer hardware over SSH.

**[Get the core → ahmadexp/PC110_MiSTer](https://github.com/ahmadexp/PC110_MiSTer)**

## PC110 System Configuration tools

**[PS2TUI](https://github.com/ahmadexp/PS2TUI)**: a text UI based tool to configure, test and perform system level operations on the PC110.

`PS2.EXE` is IBM's command-line utility for configuring the PC110: ~50 cryptic, largely
undocumented switches controlling power management, device I/O assignment, display, keyboard, and
low-level chipset settings. We disassembled it and decoded its hardware interface in
[`Discovery/PS2`](Discovery/PS2/) — the full command reference **including the hidden `_@`
commands**, how it drives the APM BIOS (`INT 15h AX=5300/530A`), IBM's **vendor APM extension**
(`AX=5380`), and where the settings are stored in extended CMOS
([`DISASM.md`](Discovery/PS2/DISASM.md) has the annotated disassembly).

**PS2TUI** turns that knowledge into a tool you'd actually want to use: a full-screen,
keyboard-driven menu for all of it, written in assembly as a ~3.4 KB DOS `.COM`.

<img width="640" alt="PS2TUI main menu" src="Software/PS2TUI/screenshot.png" />

- Covers the documented **and hidden** setting groups (power, display, audio, IR/serial/modem
  routing, keyboard, PCMCIA, and more); every change shows the exact `PS2` command and asks for
  confirmation before running it.
- **Native read paths** — no `PS2.EXE` needed: live battery / AC status straight from the APM
  BIOS, and the current settings read directly from CMOS.
- Extras `PS2.EXE` never had: byte-perfect **dumps of the system BIOS, video BIOS, and the 1 MB
  font ROM** to disk (CRC-verified against the dumps in this repo), plus an Easy-Setup-style
  **system test** (RAM, video, keyboard, speaker).
- Settings are *applied* by invoking IBM's own `PS2.EXE`, so all writes go through IBM's tested
  hardware paths.
- Built with NASM; developed and verified **on real PC110 hardware** over a serial
  [COMrade](Discovery/Live-Dump/) session.

Prebuilt binary and source: [`Software/PS2TUI/`](Software/PS2TUI/) · standalone repo:
**[ahmadexp/PS2TUI](https://github.com/ahmadexp/PS2TUI)**

**[PS2GUI](https://github.com/ahmadexp/PS2GUI)**: a graphical IBM Easy-Setup-style system manager for the IBM PalmTop PC110.

**PS2GUI** builds on the same PS2TUI command tree and turns it into a VGA mode 12h
(640x480x16) icon-grid interface that closely matches the PC110's own BIOS Easy-Setup screen.

<img width="640" alt="PS2GUI main menu" src="Software/PS2GUI/screenshot.png" />

- Recreates the Easy-Setup look: white border, mauve desktop, dark-red selection, matching DAC
  palette, heavy title lettering, and a 5x2 grid of white icon tiles.
- Covers the same ten top-level categories and option lists as PS2TUI, with hand-drawn pixel-art
  icons for each category and item.
- Runs as a self-contained real-mode DOS `.COM`; the native APM / CMOS / SCAMP / PCIC / 8042
  read paths, dumps, diagnostics, and tests are built in, so no external `PS2TUI.COM` is needed.
- Supports keyboard navigation and INT 33h mouse input, including an Easy-Setup-style arrow cursor
  and graphical value-picker dialogs.
- Applies configuration changes through IBM's own `PS2.EXE` / `ULTRACHG.COM`, keeping writes on
  the original tested hardware paths.

Prebuilt binary and source: [`Software/PS2GUI/`](Software/PS2GUI/) · standalone repo:
**[ahmadexp/PS2GUI](https://github.com/ahmadexp/PS2GUI)**

**[COMrade](Software/COMrade/)**: a serial control bridge for PC110 bring-up and
remote diagnostics. The DOS TSR supports screen and console capture, file
transfer, keyboard injection, real-mode memory, port I/O, and hardware probes.
The included `COMR95.EXE` is a separate Win32 agent for Windows 95 with file,
keyboard, screen, and small GDI desktop-thumbnail support, using the same wire
protocol and Python MCP bridge.

Prebuilt agents and source: [`Software/COMrade/`](Software/COMrade/) · upstream:
**[yyzkevin/COMrade](https://github.com/yyzkevin/COMrade)**

---

## Community resources

### Squadtak: PC110 hardware, firmware, and software

**[Squadtak's GitHub profile](https://github.com/squadtak)** brings together related
PC110 projects spanning BIOS research, emulation, mechanical reconstruction, and
peripheral development. The following guide describes the upstream files and
notes reviewed on November 30, 2026.

| Resource | What it contains and when it is useful |
| --- | --- |
| [PC110 BIOS patches](https://github.com/squadtak/pc110biospatch) | Python patchers for the 32 MB memory hang, LBA28 disk access, and additional `PS2.EXE` settings in Easy-Setup. The `pc110_32mbpostpatch.py` variant documents RAM-bank sizing, the C&T 65535 framebuffer overlap, detection of an ADDHI hardware modification, and on-screen POST codes. Useful for comparing BIOS fixes and understanding memory-map constraints. Upstream marks PCMCIA ATA support for the LBA patch as untested and the Easy-Setup menu work as incomplete. |
| [PC110 BIOS flasher](https://github.com/squadtak/pc110biosflasher) | Assembly source for `XFLASH.COM`, targeting the 256 KB Intel E28F002BX-T flash. The source describes comparing blocks, writing changed blocks including the boot block, verifying writes, and checking the PC110's flash-write lock. Useful for studying the original machine's firmware-update path; the repository's usage documentation is minimal. |
| [PC110 emulator](https://github.com/squadtak/pc110emu) | An 86Box-based PC110 emulator fork. The source includes PC110 machine, MCU, and modem implementations, SCAMP chipset code, C&T 65535 video, and a Qt PC110 control panel. Useful for emulator development and comparing hardware models. Its README largely retains the general 86Box documentation, so check the fork's current code and issues for PC110-specific behavior. |
| [PC110 mechanical designs](https://github.com/squadtak/pc110mech) | A PC110 STEP model and connector/package reconstruction work: Molex 52960 on the replicator side, Molex 53711 on the PC110 side, redesigned versions using Hirose FX6 connectors, the Hosiden TCX5108-0111177 connector, and Ricoh PBGA-256/PBGA-169 packages. Useful for enclosure, docking, connector-replacement, and PCB-model research. Upstream explicitly labels all designs as untested/unchecked and the PC110 model as work in progress. |
| [PC110 hardware/software notes](https://gist.github.com/squadtak/e1ccc459e53275c5761e683f25b99298) | Short Japanese-language notes on the BIOS ROM write gate, recording the Ctrl+F boot combination and the diskette boot-sector marker at offset `0x0A`. Useful alongside the flasher source when researching the firmware-update mechanism. |
| [Open-Source-PC110 fork](https://github.com/squadtak/Open-Source-PC110) | Squadtak's fork of this hardware reverse-engineering project, providing another entry point into their work on the shared schematics and technical documentation. |

Related peripheral and operating-system projects:

- **[OXCFU950 dual USB-A CompactFlash card](https://github.com/squadtak/oxcfu950dualusba):**
  KiCad schematic, PCB, and project files for an Oxford Semiconductor OXCFU950
  CF card with two USB-A ports. Relevant to peripheral-expansion research; the
  repository currently has no README documenting PC110 compatibility or test results.
- **[Windows 95 HID driver](https://github.com/squadtak/w95hid):** USB Human
  Interface Class driver work for Windows 95 OSR2.x, with keyboard support,
  mouse support, and experimental generic HID support. Upstream documents
  mouse-wheel/multiple-endpoint limitations and VirtualBox keyboard issues;
  generic HID devices such as gamepads are untested. The documented build uses
  MSVC 5.0 and the Windows 98 DDK. Useful for legacy USB-input experiments,
  with compatibility dependent on the USB controller and driver stack.

These projects are maintained independently. Follow each repository's current
instructions, validation notes, and license when using its code or designs.

## License

This project is licensed under the Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).

You are free to:
- Share, copy and redistribute the material in any medium or format
- Adapt, remix, transform, and build upon the material

Under the following terms:
- Attribution: You must give appropriate credit, provide a link to the license, and indicate if changes were made.
- NonCommercial: You may not use the material for commercial purposes.

For full details, see: https://creativecommons.org/licenses/by-nc/4.0/

As the project creator, I reserve the right to use this material commercially or under any other terms.

Apple and the Apple logo are trademarks of Apple Inc., registered in the U.S. and other countries and regions. App Store is a service mark of Apple Inc.

Google Play and the Google Play logo are trademarks of Google LLC.
