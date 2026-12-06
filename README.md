### Hi, I'm Kevin

Making useful things for curious people, from the Pacific Northwest. Most of it is under [Cascadia Collections](https://github.com/cascadiacollections).

#### Radio

[ShoutKit](https://github.com/cascadiacollections/shoutkit) is free internet radio. No accounts, no ads, no tracking, no API keys. Stations come from [Radio-Browser](https://www.radio-browser.info/).

- [Apple](https://github.com/cascadiacollections/shoutkit): iPhone, iPad, Mac, Apple Watch, and Apple TV, in Swift. Public [TestFlight](https://testflight.apple.com/join/ZBSBTbRU) beta.
- [Android](https://github.com/cascadiacollections/shoutkit-android): Kotlin, including Android TV and Wear OS. The FOSS build has no Google services. F-Droid and the signed GitHub nightlies use that build.
- [Browser](https://github.com/cascadiacollections/shoutkit-browser-extension): search and play in Chrome or Edge. The stream keeps running after the popup closes.

#### Podcasts

- [Podr](https://github.com/cascadiacollections/podr): Preact podcast player at [podrapp.com](https://podrapp.com), built with Heft and Rushstack, hosted on Cloudflare Pages.

#### Games

- [Saltline](https://github.com/cascadiacollections/saltline): artillery roguelike. Rust simulation, Godot 4.7 via gdext. The Android APK uses a custom stripped Godot engine.
- [Racer](https://github.com/cascadiacollections/racer): portrait pseudo-3D roguelike racer (still a codename). Deterministic Rust core and Godot 4.7 via gdext, playable on Android.
- [Paddle Quest](https://github.com/cascadiacollections/paddlequest): wall-bounce paddle ball for Quest 3 and 3S, in Godot 4.7 with OpenXR.
- [godot-xdg-portals](https://github.com/KevinTCoughlin/godot-xdg-portals): Linux desktop portals for Godot (GameMode, idle inhibition, power saver, opening URIs, notifications), including Flatpak.
- [godot-device-power](https://github.com/KevinTCoughlin/godot-device-power): frame cap and refresh rate from power source, battery saver, thermal status, and Android game mode.

#### Game servers

- [cs-server](https://github.com/KevinTCoughlin/cs-server): Counter-Strike 1.6 ScoutzKnivez on rootless Podman Quadlets, with AMX Mod X plugins and images on GHCR.
- [minecraft-server](https://github.com/KevinTCoughlin/minecraft-server): PaperMC, with Kotlin plugin development, in Docker.
- [mc-dad-server](https://github.com/KevinTCoughlin/mc-dad-server): a Paper server in about two minutes. The current release runs Paper 26.3 on Java 25.
- [deathban-pro](https://github.com/KevinTCoughlin/deathban-pro): Paper plugin for escalating death bans. The current alpha targets Paper 26.3.

#### Libraries

- [lazydeck](https://github.com/KevinTCoughlin/lazydeck): terminal UI for a fleet of Steam Deck and Steam Machine devkits. [Homebrew tap](https://github.com/KevinTCoughlin/homebrew-lazydeck). Site: [lazydeck.dev](https://lazydeck.dev/).
- [citibike](https://github.com/cascadiacollections/citibike): TypeScript client for Citi Bike's GBFS feeds (stations, live availability, nearest station). 3.0.0 shipped in November 2026. A Cloudflare Worker proxies station status for the docs site.
- [randomuser](https://github.com/cascadiacollections/randomuser): small Node.js client for the randomuser.me API.
- [fluentui-compat](https://github.com/cascadiacollections/fluentui-compat): Rush monorepo of Fluent UI React helpers focused on render performance.
- [Bauhaus](https://github.com/cascadiacollections/bauhaus): daily style-transfer art from CC0 museum collections, served by a [Cloudflare Worker](https://bauhaus.cascadiacollections.workers.dev/api/today). The [Android app](https://github.com/cascadiacollections/bauhaus-android) sets that image as wallpaper and has a FOSS build for F-Droid.

#### Working on now

ShoutKit on the Apple platforms and Android: add a station from a stream URL, search on Apple TV and Android TV, and less CPU while the screen is locked. That playback path was decoding at 44.1 kHz and resampling every buffer to the iPhone's 48 kHz route, which heated the phone. Saltline and Racer on phones, on a patched stripped Godot engine. Podr had a WCAG 2.2 AA pass. [godot-perfetto](https://github.com/KevinTCoughlin/godot-perfetto) is new: Perfetto tracing from GDScript on stock Godot 4 export templates.

Oxlint is on the active TypeScript repos as of December 2026. Podr, randomuser, and fluentui-compat run it before Heft or Rushstack ESLint. citibike and the ShoutKit browser extension lint with Oxlint alone.

Also outside this account: an Android editor crash fix in [Organic Maps](https://github.com/organicmaps/organicmaps), merged in October.

#### Find me

[kevintcoughlin.com](https://kevintcoughlin.com) · [Bluesky](https://bsky.app/profile/kevintcoughlin.bsky.social) · [LinkedIn](https://www.linkedin.com/in/kevintcoughlin/) · [Cascadia Collections](https://cascadiacollections.com)
