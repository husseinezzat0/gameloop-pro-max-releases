# GameLoop Pro Max — Official Releases

Official public binary release distribution for **GameLoop Pro Max** (Windows x64 binaries, SHA-256 checksums, and release channel manifests only; no source code).

- **Official Download Page:** https://gameloop-pro-max.vercel.app/
- **Official Support & Data Deletion Guide:** https://gameloop-pro-max.vercel.app/support
- **Latest Stable Release (1.0.11):**
  - File: GameLoop-Pro-Max-1.0.11.exe (109,190,228 bytes)
  - SHA-256: 65da0d48eb11d36464424fbf66a9745fa95cdcc49319b46b094b040f6a52f03

## Privacy & Deleting Previously Sent Diagnostics Data

Starting with **1.0.11**, automatic background diagnostic reporting is completely disabled.
If you previously opted in on versions 1.0.8–1.0.10 and want to erase your previously sent server and local records, run:

`powershell
.\GameLoop-Pro-Max-1.0.11.exe --delete-diagnostics-data
`

If you are offline when running this command, local deletion credentials are preserved automatically so you can safely retry once internet connectivity returns. Full instructions are published on the [Official Support Page](https://gameloop-pro-max.vercel.app/support).