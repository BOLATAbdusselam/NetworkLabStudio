# Network Lab Studio

Build isolated networks and practise real Cisco IOS configurations in your browser on Windows. Arrange devices, connect Ethernet links and use real device consoles. A separate simulation mode is available for introductory exercises.

**Free, closed-source friends beta — 1.0.0-rc.1.** Not affiliated with Cisco. No Cisco images or emulator engines included.

![Network Lab Studio workspace — simulation example](screenshots/workspace.png)
![Wide terminal workspace — simulation example](screenshots/terminal.png)

## Features

- Real Cisco 3725 and NM-16ESW labs using your external Dynamips installation.
- QEMU virtual machines and external Tiny Core PC runtime support.
- Topology editor, isolated links and tabbed device consoles.
- Real routing, VLAN, DHCP/DNS, NAT and ACL practice supported by your image.
- Saved configurations and full lab backup/restore.
- Multiple localhost backends, resource monitoring and ownership-aware shutdown.

## System requirements

Windows 11 x64; writable local folder; modern multicore x64 CPU. Plan for 8 GB RAM minimum for a small lab, 16 GB recommended; only a 32 GB host was measured. Reserve 4 GB for Windows. Allow 3 GB free disk space plus your images/backups. Capacity depends on guest load. QEMU can use software emulation; no Windows security changes are required.

**Official Python Embedded Runtime is included: no Python installation, VS Code or command-line setup is required.** Dynamips is needed for classic IOS; QEMU for QEMU guests. You supply compatible, licensed device images. External PC kernel/initrd assets are not bundled.

## Download

[GitHub Release — Windows Embedded Beta](https://github.com/BOLATAbdusselam/NetworkLabStudio/releases/tag/v1.0.0-rc.1) · [Download application ZIP](https://github.com/BOLATAbdusselam/NetworkLabStudio/releases/download/v1.0.0-rc.1/NetworkLabStudio-1.0.0-rc.1-windows-embedded-beta.zip) · [SHA-256](https://github.com/BOLATAbdusselam/NetworkLabStudio/releases/download/v1.0.0-rc.1/NetworkLabStudio-1.0.0-rc.1-windows-embedded-beta.zip.sha256)

Download the attached application ZIP, not GitHub's automatic **Source code (zip)**. This repository is private: sign in with a GitHub account invited by the owner. Python is included; QEMU/Dynamips and licensed images are supplied separately. This is a limited beta; clean Windows installation has not been tested.

## Installation

1. Download the application ZIP; compare its SHA-256 with the release value.
2. Extract the whole ZIP into a writable local folder; keep `runtime` and the `.pyc` application files together.
3. Run **Setup.cmd**. Review detected engines; follow the installation guide for missing components; choose No in Setup to select existing engine files.
4. Run **NetworkLabStudio.cmd**. Your browser opens automatically.
5. Select **Local QEMU / Dynamips emulation**, import your licensed Cisco image in Image Manager and create a lab.

Setup downloads nothing automatically. Missing engines require an external publisher installation and another Setup check. See [installation guide](INSTALL.html). No administrator access is needed by the application; an external installer may have its own requirements.

## Add a Cisco image

Open **Image Manager (İmaj Yöneticisi)** in emulation mode, select your own licensed image and choose the matching platform. `.image` classic IOS files use Dynamips, not QEMU. Validation checks format/platform, not license rights or guaranteed boot.

## Your first lab

Create a lab; add two Cisco 3725 routers using the imported image, 256 MB each. Connect their FastEthernet0/0 ports while stopped, start both, then open their real consoles. Confirm port names with `show ip interface brief`.

On R1 configure:

```text
enable
configure terminal
interface FastEthernet0/0
ip address 10.0.0.1 255.255.255.252
no shutdown
end
copy running-config startup-config
```

Repeat on R2 with `10.0.0.2`, then `ping 10.0.0.2` from R1. Save the lab topology and IOS configuration separately. For full backups, save guest state, stop the lab and export a full backup; JSON topology alone does not include NVRAM/disks.

## Supported devices and limits

Cisco 3725 IOS 12.4(15)T14 and NM-16ESW have real evidence. Cisco 7200 controller support is preserved without a real boot claim. IOSv, IOSvL2 and IOS XE are experimental. [Devices](SUPPORTED_DEVICES.md) · [Protocol evidence](SUPPORTED_PROTOCOLS.md) · [Known limits](KNOWN_LIMITATIONS.md).

The embedded package was tested in a fresh folder on a prepared Windows host without Python on PATH. Clean Windows installation has not been tested. This is an invited-friends beta on a prepared Windows host, not a generally certified 1.0 release. Packaging does not make source recovery impossible.

## Troubleshooting

- **Missing DLL/engine:** use Setup to select a working publisher installation; do not download random DLLs or disable Defender.
- **Cannot start/port occupied:** read the launcher message. It tries another safe port and preserves existing services; never delete a live data lock.
- **No real console:** wait for boot and check image/engine compatibility. A failed guest is not replaced by a simulated CLI.
- **Security warning:** stop and contact the owner. Do not disable Windows security. The runtime has verified PSF/Microsoft signatures; application bytecode and ZIP are not publisher-signed.
- **PC runtime missing:** provide compatible external kernel/initrd assets; this package does not include them.

Save configurations before using **NetworkLabStudio-Stop.cmd**. Stopping active devices requires confirmation; a launcher cannot shut down an unrelated backend.

## Rights and third-party software

Closed-source, free personal use for invited friends; [all rights reserved](TERMS.md). [Third-party notices](THIRD_PARTY_LICENSES.md) and [security](SECURITY.md). No IOS images are distributed.
