# Third-party notices — Embedded Windows beta

Project source remains private. Invited friends have free personal use under TERMS.md; no open-source project license is granted. Third-party rights are unaffected.

## Included official runtime

CPython 3.14.10 x64 Embedded Runtime from Python.org. The unmodified publisher LICENSE.txt is retained in runtime and licenses/PYTHON-LICENSE.txt, including incorporated standard-library/native notices. Upstream component inventory is in licenses/PYTHON-SBOM.spdx.json; that inventory may describe upstream build components not all present in this minimal package. OpenSSL 3.5.9 is Apache-2.0 (licenses/OPENSSL-LICENSE.txt); LibTomMath's upstream permissive/public-domain terms are retained in licenses/LIBTOMMATH-LICENSE.txt. Python DLLs/PYDs/executables retain their PSF signatures; supplied CRT files retain Microsoft's signatures and separate terms. See https://docs.python.org/3.14/license.html and https://www.python.org/downloads/release/python-31410/ .

No custom PyInstaller executable, Tcl/Tk, pip, compiler or build-only tool is bundled. Setup uses Windows native dialogs. rjsmin 1.3.0 (Apache-2.0) is build-only; output is project JavaScript, not a distribution of the minifier. No source maps are included.

## External, not bundled

QEMU: GPLv2 plus component/firmware terms, https://github.com/qemu/qemu/blob/master/LICENSE . Dynamips: GPLv2, https://github.com/GNS3/dynamips/blob/master/COPYING . They are separate executables installed by the user; do not redistribute their binaries/DLLs without meeting their notices/source obligations. Tiny Core/Linux/BusyBox runtimes are external, with their separate licenses. Cisco IOS is user supplied; no license-right verification, download service or bypass is offered.

All 33 native files were signature-checked and their hashes retained. The complete ZIP and project bytecode have no project publisher signature. A trusted checksum verifies integrity, not project publisher identity. Check external installers against publisher signatures/checksums when available; Setup performs no downloads. No Windows security settings or exceptions are changed.
