# Pro Launcher

**Pro Launcher is an unofficial Android fork based on Starling.** It keeps the original game runtime and launcher functionality while applying a custom Pro Launcher identity and a dark, layered home-screen design.

- App display name: **Pro Launcher**
- Android application ID: `com.prolauncher.minecraft`
- Home screen: dark navy/blue/purple glass panel with layered glowing elements
- Optional upstream community, sponsor, website and promotional links: disabled in this fork
- Minecraft game engine and existing game-data formats: left unchanged

## Required upstream attribution

This project is based on **Starling** and retains its required source attribution:

- Upstream source: https://github.com/starling-client/starling
- Required licence terms and notices: [`LICENSE`](LICENSE)
- The built APK also includes `assets/LICENSE.txt` and `assets/NOTICE.txt`.

The internal Starling package names, file extensions and storage compatibility identifiers are intentionally retained where changing them could break the Android bridge, existing game data or compatibility. The app itself is branded **Pro Launcher**. The upstream source attribution is not removed.

## Build an APK from a phone

The easiest phone-only route is GitHub Actions; the Android build itself runs on a cloud runner, not on the phone. See [`PRO_LAUNCHER_BUILD.md`](PRO_LAUNCHER_BUILD.md) for the steps.

## Important

Pro Launcher is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft. You need your own legally obtained copy of Minecraft: Java Edition. Before distributing a fork, read `LICENSE` carefully: the Starling Additional Terms require a free, public, complete source release for each distributed build, among other conditions.
