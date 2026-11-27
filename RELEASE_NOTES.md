# 1.0.0-rc.1 — Embedded Windows friends beta

The custom unsigned backend EXE is replaced by unmodified official Python 3.14.10 x64 Embedded Runtime native files and application-local `.pyc` modules. No separate Python installation is needed. Run Setup.cmd, then NetworkLabStudio.cmd. Existing labs/services are not migrated or stopped automatically.

The runtime ZIP matched the SHA-256 published by Python.org. All 33 native EXE/DLL/PYD files had Valid Windows Authenticode signatures (Python Software Foundation or Microsoft). Application bytecode was compiled by this exact runtime (magic 2b0e0d0a). The `_pth` configuration deliberately restricts imports to the bundled standard library/runtime and application folder; no registry, user-site or PYTHONPATH imports. Native files were not modified. These signatures authenticate their publishers, not Network Lab Studio or the complete ZIP.

The embedded package worked on the prepared Windows host without changing Smart App Control, Defender, security exceptions or certificates. The earlier custom-EXE package remains a preserved, superseded blocked candidate. No guarantees are made about every organization's execution policies.

Source is private; invited friends may use the beta free under TERMS.md. Backend bytecode is recoverable and browser JavaScript remains inspectable. Frontend is bundled/minified without maps. Raw project Python, tests, development reports, images, user labs and configuration are excluded.

Clean Windows installation remains untested. QEMU/Dynamips and licensed device images are supplied separately. Cisco 7200 boot and modern Cisco QEMU appliances remain unverified. This is a limited friends beta, not final 1.0.0. See the support matrices and included third-party notices.
