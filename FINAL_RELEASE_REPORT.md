# Final distribution report

## Distribution ready?

**READY FOR LIMITED FRIENDS BETA — 1.0.0-rc.1.** The official signed embedded runtime package worked on the prepared Windows 11 host without changing Smart App Control, Defender, exceptions or certificates. No custom unsigned backend EXE is required. A clean Windows installation was not available: this is a limited beta, not final 1.0.0 certification.

## Final ZIP

`dist/NetworkLabStudio-1.0.0-rc.1-windows-embedded-beta.zip` and adjacent `.sha256`. Earlier RC/custom-EXE packages are preserved as private historical rollback candidates. Publish only this embedded package after owner approval. GitHub publication was authorized by the owner; see the repository README for the release links.

## Installation

Download the application ZIP from Releases; extract all files; run Setup.cmd; run NetworkLabStudio.cmd; add your licensed image and create a lab. Keep `runtime`, `.pyc` files and application assets together. Python is included. Setup reuses installed QEMU/Dynamips and offers native Windows dialogs to select existing paths or open official installation guidance. No automatic downloads, developer tools or manual environment-variable changes are needed. Missing engines still require publisher installation.

## Source protection

31 application modules compiled to sourceless `.pyc` by the exact included CPython 3.14.10 runtime; bytecode magic `2b0e0d0a`. Frontend remains bundled/minified, without maps. Raw project Python, project tests, development artifacts, user data and IOS/guest images are excluded. Bytecode can be decompiled; browser JavaScript can be inspected. Packaging is not complete source secrecy. Source remains private under owner-reserved rights; invited friends have free personal-use permission under TERMS.md.

## Real package tests

- Official Python.org runtime ZIP SHA-256 matched publisher value `90905e64a840557d8c1bc4f5b74db3d7ee85e3ffb217611cac1c7813acea4159`. All 33 EXE/DLL/PYD signatures were Windows Valid (PSF/Microsoft); copied native files are unchanged. These signatures authenticate runtime publishers, not the project bytecode or full ZIP. Runtime provenance, hashes and licenses are included.
- A local test ZIP was extracted to a new folder. With Python removed from PATH: Setup check/idempotence and native setup window, launcher/browser-open request, independent backend/data directory, real IOS image import/hash check, two real Cisco 3725 boots, WebSocket CLI and 5/5 ping in each direction passed. Saved configuration, full backup/restore, stop/reopen and restored-router IP configuration passed. Only these test devices/backend were shut down.
- Actual Chrome on the embedded HTTP backend opened the minified application and both real IOS consoles; IOS 12.4(15)T14 and bidirectional 5/5 ping were visible. Source browser regressions: HTTP 176 passed and direct-file 176 passed.
- Exact distributed Python 3.14.10 backend regressions: 284 total, 281 passed, zero failed, three optional real-engine unit tests skipped. Real IOS live checks above are separate evidence from those skips.
- The first HTTP UI trial exposed an existing static allowlist rejection of app.min.js. A narrow allowlist fix and security regression were added. A later Chrome ping wait timed out; the final run recorded R1's first ping at 4/5 and its subsequent ping at 5/5; R2's ping was 5/5. Earlier failed attempts are retained locally, not counted as successful runs. The final archive runtime/application files are compared byte-for-byte with the tested files.

## Known limitations

No clean Windows first-install test. Other enterprise execution policies may reject scripts/bytecode despite signed Python; never disable or bypass those controls. Project bytecode and ZIP lack a project publisher signature. Engine installation and licensed images remain user responsibilities. Cisco 7200 real boot and modern IOSv/IOSvL2/IOS XE guests are unverified. PC kernel/initrd are external. Native Setup window/checks were exercised; every file-picker interaction was not automated. Existing labs/services/images are preserved; old protocol/endurance evidence is not relabeled as a new runtime regression.

## GitHub publication

The owner authorized both repositories as PRIVATE. Source: https://github.com/BOLATAbdusselam/NetworkLabStudio-Source . Distribution: https://github.com/BOLATAbdusselam/NetworkLabStudio . Pre-release: https://github.com/BOLATAbdusselam/NetworkLabStudio/releases/tag/v1.0.0-rc.1 . No source access is granted to other users. Only invite friends to the distribution repository. Release assets use the existing tested ZIP/checksum, without repackaging.
