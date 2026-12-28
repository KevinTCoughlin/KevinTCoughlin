### Hi, I'm Kevin

Making useful things for curious people, from the Pacific Northwest. Most of it is under [Cascadia Collections](https://github.com/cascadiacollections).

[kevintcoughlin.com](https://kevintcoughlin.com) and the [blog](https://kevintcoughlin.com/blog/) are static HTML on Cloudflare Pages. These project pages still load on that host: [cs-server](https://kevintcoughlin.com/cs-server/), [deathban-pro](https://kevintcoughlin.com/deathban-pro/), [mc-dad-server](https://kevintcoughlin.com/mc-dad-server/), [godot-device-power](https://kevintcoughlin.com/godot-device-power/), [godot-xdg-portals](https://kevintcoughlin.com/godot-xdg-portals/), [gravatar-avatar-sync](https://kevintcoughlin.com/gravatar-avatar-sync/), [mat-longevity-preview](https://kevintcoughlin.com/mat-longevity-preview/), [radio-slate](https://kevintcoughlin.com/radio-slate/), [shoutkit-browser-extension-www](https://kevintcoughlin.com/shoutkit-browser-extension-www/), and [tumblr-2048](https://kevintcoughlin.com/tumblr-2048/).

#### Radio

[ShoutKit](https://github.com/cascadiacollections/shoutkit) is free internet radio. No accounts, no ads, no tracking, no API keys. Stations come from [Radio-Browser](https://www.radio-browser.info/).

- [Apple](https://github.com/cascadiacollections/shoutkit): iPhone, iPad, Mac, Apple Watch, and Apple TV, in Swift. Public [TestFlight](https://testflight.apple.com/join/ZBSBTbRU) beta (0.5.1).
- [Android](https://github.com/cascadiacollections/shoutkit-android): Kotlin, including Android TV and Wear OS. The FOSS build has no Google services, and the signed GitHub nightlies use it. An F-Droid recipe is in the repo; no listing has been submitted.
- [Browser](https://github.com/cascadiacollections/shoutkit-browser-extension): search and play in Chrome or Edge. The stream keeps running after the popup closes.
- [radio-slate](https://github.com/KevinTCoughlin/radio-slate): a free internet radio player for macOS, Linux, and Windows, with a command line player and a Linux tray.
- [shoutkit.koplugin](https://github.com/KevinTCoughlin/shoutkit.koplugin): internet radio for KOReader, with Radio-Browser discovery, ICY metadata, and pluggable audio backends.

#### Podcasts

- [Podr](https://github.com/cascadiacollections/podr): Preact podcast player at [podrapp.com](https://podrapp.com), built with Heft and Rushstack, hosted on Cloudflare Pages. It targets WCAG 2.1 AA.
- [podcast.koplugin](https://github.com/KevinTCoughlin/podcast.koplugin): podcast subscriptions, episode downloads, and playback for KOReader.

#### Games

- [Saltline](https://github.com/cascadiacollections/saltline): artillery roguelike. Rust simulation, Godot 4.8 via gdext. The Android release APK uses a custom stripped Godot engine.
- [Racer](https://github.com/cascadiacollections/racer): portrait pseudo-3D roguelike racer (still a codename). Deterministic Rust core and Godot 4.8 via gdext.
- [Paddle Quest](https://github.com/cascadiacollections/paddlequest): solo wall-bounce paddle-ball demo for Meta Quest 3 / 3S, built with Godot 4.8 and OpenXR.
- [godot-xdg-portals](https://github.com/KevinTCoughlin/godot-xdg-portals): Linux desktop portals for Godot (GameMode, idle inhibition, power saver, opening URIs, notifications), including Flatpak.
- [godot-device-power](https://github.com/KevinTCoughlin/godot-device-power): frame cap and refresh rate from power source, battery saver, thermal status, and Android game mode.
- [gdslim](https://github.com/KevinTCoughlin/gdslim): prototype for smaller Godot 4.8 exports. The analyze command writes a build profile that disables engine classes and build options the project does not use. On [magic-square](https://github.com/KevinTCoughlin/magic-square), a UI-only game, the safe web preset was pixel-identical to the official build, with a smaller brotli download.

#### Game servers

- [cs-server](https://github.com/KevinTCoughlin/cs-server): Counter-Strike 1.6 ScoutzKnivez on the ReHLDS stack, with rootless Podman Quadlets, AMX Mod X, and images on GHCR.
- [i386-arm64-kit](https://github.com/KevinTCoughlin/i386-arm64-kit): run 32-bit x86 game servers in containers on Apple silicon using qemu-i386.
- [minecraft-server](https://github.com/KevinTCoughlin/minecraft-server): Paper 26.3, with Kotlin plugins, in Docker.
- [mc-dad-server](https://github.com/KevinTCoughlin/mc-dad-server): a Go installer for a Paper server in about two minutes. The current release runs Paper 26.3 on Java 25.
- [deathban-pro](https://github.com/KevinTCoughlin/deathban-pro): Paper plugin for escalating death bans. The current alpha targets Paper 26.3 on Java 25.

#### Libraries

- [lazydeck](https://github.com/KevinTCoughlin/lazydeck): terminal UI for a fleet of Steam Deck and Steam Machine devkits. [Homebrew tap](https://github.com/KevinTCoughlin/homebrew-lazydeck). Site: [lazydeck.dev](https://lazydeck.dev/).
- [lazyadb](https://github.com/KevinTCoughlin/lazyadb): lazydocker-style terminal UI for a fleet of Android devices. Every attached phone, tablet, emulator, and wireless target in one keyboard-driven panel, with their logcat streams merged into one tagged view. The status is early, and the current release is v0.4.9.
- [rattle-action](https://github.com/KevinTCoughlin/rattle-action): reusable GitHub Action and workflow that compile the same Rust-dialect crate with rustc/cargo and with proved rattle, then fail if the harness stdout digests diverge. Tagged v1.
- [citibike](https://github.com/cascadiacollections/citibike): Node.js client for Citi Bike's GBFS feeds (station information and live availability). 3.0.0 shipped in November 2026. A Cloudflare Worker proxies station status for the docs site.
- [randomuser](https://github.com/cascadiacollections/randomuser): small Node.js client for the randomuser.me API.
- [fluentui-compat](https://github.com/cascadiacollections/fluentui-compat): Rush monorepo of Fluent UI React helpers focused on render performance.
- [Bauhaus](https://github.com/cascadiacollections/bauhaus): daily style-transfer art from CC0 museum collections, served by a [Cloudflare Worker](https://bauhaus.cascadiacollections.workers.dev/api/today). The [Android app](https://github.com/cascadiacollections/bauhaus-android) sets that image as wallpaper and ships a FOSS build, and [bauhaus-tv](https://github.com/KevinTCoughlin/bauhaus-tv) shows it full-screen on Apple TV, iOS, and macOS.

#### Sites

- [Juniper Leaves](https://github.com/cascadiacollections/juniperleaves): storefront at [juniperleaves.com](https://juniperleaves.com), on Cloudflare Pages.

#### Working on now

ShoutKit on Apple and Android: fuzzing the parsers, a manual TestFlight archive workflow, and Mac Catalyst AirPlay through AudioStreaming 1.5.0. Saltline is on Godot 4.8, including a low-processor mode that presents no frames while play is still. Racer is still the portrait racer. [godot-perfetto](https://github.com/KevinTCoughlin/godot-perfetto) 0.4.0 writes Perfetto traces from GDScript on stock Godot 4 export templates.

Oxlint is on the active TypeScript repos as of December 2026. Podr and randomuser run it before ESLint. citibike and the ShoutKit browser extension lint with Oxlint alone. fluentui-compat uses it in the Rush monorepo.

Also outside this account: an Android editor crash fix in [Organic Maps](https://github.com/organicmaps/organicmaps), in the November 2026 update (tapping the street or self-service option twice).

#### Find me

[kevintcoughlin.com](https://kevintcoughlin.com) · [Blog](https://kevintcoughlin.com/blog/) · [Bluesky](https://bsky.app/profile/kevintcoughlin.bsky.social) · [LinkedIn](https://www.linkedin.com/in/kevintcoughlin/) · [Cascadia Collections](https://cascadiacollections.com)
