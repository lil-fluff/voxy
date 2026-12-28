# Voxy — Unofficial 26.4 Build

Voxy is an LoD rendering mod for Minecraft.

## ⚠️ PROCEED AT YOUR OWN RISK

This branch is an **unofficial community fork/build** targeting **Minecraft 26.4**, based on
[JustFossa's PR #799](https://github.com/MCRcortex/voxy/pull/799). It is not affiliated with,
endorsed by, or supported by MCRcortex (the original author) or the upstream Voxy project.

- **Experimental / unstable:** This is an unreviewed, unmerged port. Expect crashes, rendering
  glitches, broken shader/Iris integration, corrupted LOD data, and possible **world damage**.
  Back up your worlds and Voxy storage before using it. Do not use it on worlds you cannot afford
  to lose.
- **AI tools used:** This branch—including the README warnings, version bump, and build
  preparation—was prepared with the help of AI coding tools (OpenCode with an AI coding agent).
  The underlying port in PR #799 also disclosed partial AI assistance. The code has not been fully
  reviewed, audited, or tested by the upstream maintainer. Treat it as experimental and verify
  everything yourself.
- **No warranty:** Provided "AS IS", without warranty of any kind. The author(s) and contributors
  are not liable for any damages, including lost worlds or data.
- **License:** Upstream is "All Rights Reserved. Do not redistribute." This build is intended for
  personal use only; do not redistribute the jar. See `LICENSE.md`.
- **Not an official release:** For the official mod, use the upstream repository and Modrinth page.
  If you are on Minecraft 26.4.1, use the `26.4.1` branch instead.

## Requirements (Minecraft 26.4)

- Minecraft 26.4
- Fabric Loader 0.20.1+
- Fabric API 0.169.3+26.4 (built against this version)
- Sodium mc26.4-0.9.4-fabric
- Iris 1.12.4+26.4-fabric (optional; required for shader support)
- Java 25+

## Building

```sh
./gradlew build
```

The mod jar is written to `build/libs/`.
