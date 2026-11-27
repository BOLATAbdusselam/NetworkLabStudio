# Known limitations

Limited invited-friends beta, version 1.0.0-rc.1. Clean Windows installation is unverified; no general-production certification is claimed. Project rights are reserved under TERMS.md; the owner has authorized free personal use by invited friends.

## Compatibility and operational limits

- Only the interpreter/engine combinations listed in the support matrix have real evidence. The embedded beta uses Python 3.14.10; previous source builds used Python 3.13; other declared compatible Python versions were not separately certified.
- Modern Cisco QEMU appliances and a real Cisco 7200 boot remain unverified/experimental. They do not block evaluation of the tested classic platform.
- Commands accepted by IOS are not automatically tested protocol behaviour. See SUPPORTED_PROTOCOLS.md.
- The measured host had 32 GB RAM and 24 logical CPUs with existing guests. The 8/16 GB planning recommendations are not measured capacities.
- Official embedded Python and required runtime libraries are bundled. Emulators, their DLLs, Linux guests and Cisco images are not. Setup provides installation guidance without automatic downloads.
- New services bind only to loopback. This is not a hostile-guest sandbox or a remote multi-user platform.
- Save IOS running-config and guest files before stopping. Unsaved RAM state cannot be recovered by a topology export. Full disk backups require stopped guests or supported safe handling.
- Existing backends are not force-upgraded or adopted for shutdown. A controlled operator-approved maintenance transition is required.
- Legacy Dynamips/NM-16ESW tests sometimes contained duplicate ICMP replies. Unique replies succeeded; duplicate counts remain in the private evidence. Exact hardware timing/fidelity is not guaranteed.
- No project-signed application/MSI, automatic Internet updater, log rotation or clean-machine certification is provided. Unsigned status is disclosed, not a claim of malware-free publisher identity.

- Runtime native signatures were verified; project bytecode/ZIP are unsigned. Existing Smart App Control accepted this embedded package on the test host; other enterprise policies may refuse scripts/bytecode. Do not change or bypass those policies.
- Keep the exact included Python runtime with its compiled bytecode. Setup uses native Windows dialogs because Embedded Python omits Tk.
