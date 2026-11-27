# Security

Run only trusted application packages and appropriately licensed/trusted guests. Keep the application and data in a local writable directory under your own Windows account.

## Boundaries

- The backend listens on 127.0.0.1 only. Host/Origin/custom-header/session checks and WebSocket binding checks are retained.
- The Windows launcher checks listener PID, process creation time, data directory and application instance. Only a launcher-owned backend can use its private shutdown capability.
- Running-device shutdown requires explicit consent tied to the current device/PID list. Processes owned by other backends are not terminated.
- Private launcher state is protected with a current-user Windows DACL. Do not publish `.desktop`, data directories, logs, captures or configuration files.
- Backup and update imports validate paths, sizes, hashes, duplicate entries and archive bounds. Update staging does not execute imported files or replace a live installation.
- Only read-only expired desktop-session requests may renew after OS identity verification. Shutdown is not automatically replayed.
- Guest networking uses isolated loopback-backed links; no physical bridge or Internet access is created.

These controls do not defend against a malicious program running as the same Windows user or a malicious emulator/guest escaping its engine. Do not expose the service remotely, disable Defender/VBS/Hyper-V, delete live locks, or use an unrelated process ID as a shutdown target.

The complete package/project bytecode is unsigned; only the official runtime native binaries have verified PSF/Microsoft signatures. Check the SHA-256 against an independently trusted release value; that does not authenticate the publisher. Verify external installers using their publisher's signature/checksum when available.

Do not open a public issue containing passwords, IOS binaries, NVRAM, full backups or private paths. Until the owner establishes a private reporting channel, contact the repository owner privately. No security contact URL or account is invented here.
