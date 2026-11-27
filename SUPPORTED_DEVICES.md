# Supported devices

“Tested” means real guest execution was observed, not merely accepting an image extension.

| Device / image | Engine | Evidence and status |
| --- | --- | --- |
| Cisco 3725, IOS 12.4(15)T14 | External Dynamips 0.2.19-x86 | Tested: boot, console, saved configuration, isolated router traffic |
| Cisco 3725 + NM-16ESW | Dynamips | Tested: real module, VLANs, trunk and STP forwarding; not a full Catalyst replacement |
| Cisco 7200 / NPE-400 | Dynamips | Controller/template and ELF validation tested; real boot not verified |
| Tiny Core 16.2 PC, Linux 6.12.11 | QEMU TCG | Real shell, Ethernet, DHCP/DNS, ping and persistent PC config tested; runtime must be supplied separately |
| Generic x86-64 RAW/QCOW2 | QEMU | A diagnostic BIOS guest/disk restore was tested; no universal guest compatibility promise |
| Cisco IOSv / IOSvL2 | QEMU | Experimental, no licensed image available for a real boot/network test |
| Cisco IOS XE virtual appliances | QEMU | Experimental; image-specific NIC, CPU, boot, console, memory and licensing requirements unverified |

QEMU templates currently offer generic BIOS/serial configurations (`linux-virtio`, `bios-e1000`, pc/q35). They are not validated IOSv/IOSvL2/CSR/C8000 templates. No UEFI/OVMF, appliance-specific day-zero/configuration drive, multi-disk or vendor entitlement workflow is advertised. A QCOW2/RAW extension or valid header does not prove the appliance will work.

You must choose the declared architecture and a matching template. Dynamips IOS is MIPS ELF, not a QEMU disk. The importer checks supported formats, platforms and integrity; it cannot certify image license rights or vendor support. No modern image was downloaded to fill the test gap.
