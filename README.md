# Cloud Client

A Minecraft Java Edition launcher — isolated profiles, Modrinth mod installs, offline mode, and a bundled Fabric client mod.

This repository hosts **releases only**. Download the latest build from the [Releases](https://github.com/Gamercasp123/Cloud-Client/releases) page; the source is not published here.

## Downloads

| Platform | File |
| --- | --- |
| Windows 10/11 x64 | `Cloud-Client-1.0.0-beta.1-x64-nsis.exe` |
| Linux x64 | `Cloud-Client-1.0.0-beta.1-x64.tar.gz` |

Linux: extract the archive, then run `./cloud-client`.

## Requirements

- A Microsoft account that owns Minecraft: Java Edition, for online play.
- Java 17+ for Minecraft 1.20.4 and the bundled Cloud Client mod.
- Windows 10/11 x64, or a Linux x64 desktop.

## Features

- **Microsoft sign-in** through an in-app OAuth2 window (Xbox Live → XSTS → Minecraft Services), plus Offline Mode with deterministic UUIDs.
- **Isolated profiles** — each profile has its own game directory and `mods/`. Create one, pick an icon, switch Minecraft version and loader (Fabric, Quilt, NeoForge, Forge, Vanilla).
- **Open Folder** on every profile card, creating `mods/` first if it is missing.
- **Import Modpack** — install a local `.mrpack` through the same verified pipeline as the Mods tab.
- **Modrinth integration** — search, version selection, dependency resolution, SHA-512 verification.
- **Mod safety scanner** — hash matching, ZIP traversal and symlink checks, zip-bomb caps, executable rejection, RAT bytecode scanning, optional VirusTotal hash lookup.
- **Live console** with report copy and Groq-powered crash analysis.

## Known limitations

- Builds are unsigned. Windows SmartScreen warns on first run.
- Public beta — expect rough edges, particularly around unusual modpack layouts.
- Linux ships as a `.tar.gz` only; no AppImage or `.deb` for this release.

## License

MIT — see [LICENSE](LICENSE).

Developed by **NeonFracture**. Not affiliated with or endorsed by Mojang Studios or Microsoft. Minecraft is a trademark of Mojang Studios.
