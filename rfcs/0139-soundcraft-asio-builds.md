# RFC-0139: ASIO in SoundCraft's official Windows builds

SoundCraft's official Windows builds use WASAPI. Most audio interfaces on Windows are meant to be used through ASIO, and WASAPI's shared mode can't match it for latency or channel count. Without ASIO, SoundCraft can't be used for real recording on Windows. This RFC proposes a narrow exception to the licence rules so that official Windows builds can include ASIO under Steinberg's royalty-free proprietary agreement.

## 1. Where things stand

1. SoundCraft already supports ASIO through cpal's ASIO host, behind the opt-in `asio` feature of `soundcraft-playback` (`crates/playback/Cargo.toml`). Building with it downloads Steinberg's ASIO SDK at build time and needs LLVM (libclang). It has been verified with an SSL 2+ (`docs/hardware-parity.md`).
2. Official builds leave the feature off, so users get WASAPI only. People keep asking for ASIO (#681, #213). In Discord, a tester recording through a Behringer X32 on Windows on ARM pointed out that the generic WASAPI driver gives them 8 inputs and outputs, while the interface's ASIO driver gives 32.
3. Since October 2025 the ASIO SDK has had two licences. The SDK download from Steinberg carries the licence text; a copy is on GitHub ([licence](https://github.com/audiosdk/asio/blob/main/LICENSE.txt), [readme](https://github.com/audiosdk/asio/blob/main/README.md)):
    1. **Steinberg's proprietary ASIO licence.** It costs nothing, but "before publishing a software under the proprietary license, you need to obtain a copy of the License Agreement signed by Steinberg". The SDK may not be redistributed, in part or whole, without Steinberg's written agreement.
    2. **GPLv3.** A build that includes the SDK under GPLv3 must itself be distributed under GPLv3, with its source.
4. `standards/licences.md` allows neither: the proprietary agreement isn't an open-source licence, and GPLv3 isn't on the allowlist.

## 2. Decision

1. SoundCraft's official Windows builds may enable the `asio` feature, using the ASIO SDK under Steinberg's proprietary licence agreement.
2. The exception covers SoundCraft only, on Windows only. No other Craft app and no craft-libs crate gains it, and SoundCraft's source stays MIT OR Apache-2.0.
3. Before the first official build with ASIO ships, an owner of the storytold organisation signs Steinberg's ASIO licence agreement on the organisation's behalf, and receives the copy countersigned by Steinberg. Until then, official builds stay on WASAPI.
4. The SDK is never committed to any Craft repository. It is fetched at build time, as cpal does today, and the build pins the SDK version.
5. The agreement covers three release channels: tagged releases, nightly builds, and the copies of those builds that the ArtCraft Launcher installs.
6. SoundCraft's `ATTRIBUTION.md` and `NOTICE` record the SDK, its version and the agreement. The About window and documentation name ASIO as Steinberg's trademark wherever SoundCraft uses the ASIO name or logo, following the *Steinberg ASIO Usage Guidelines* that come with the SDK.
7. Contributors' own builds are unaffected: anyone can still build with `--features asio` themselves, under whichever SDK licence applies to them.

## 3. Why the proprietary agreement and not GPLv3

1. The proprietary agreement keeps every official SoundCraft binary under the same licence as its source. Nothing else in the build has to be checked for GPLv3 compatibility.
2. A GPLv3 Windows build would be a second licence for the same app. Every bundled dependency, font and asset would need checking for GPLv3 compatibility, and the combined build would ship under GPLv3 with its source.
3. The proprietary agreement costs nothing. The cost is one signature from the organisation.

## 4. Open questions

1. Who signs: which owner of the storytold organisation, and whether Steinberg wants a company or an individual's name on the agreement.
2. Whether one signed agreement covers all three channels (§2.5) and future releases, or Steinberg wants each listed.
3. Whether the agreement asks for anything beyond the licence text quoted above, for example a notice in the installer. The agreement PDF ships with the SDK; whoever signs should read it in full.

## 5. Not in this RFC

1. A GPLv3 build of SoundCraft.
2. Porting another project's ASIO backend instead of cpal's. That's an engineering choice, and also needs a decision on where its `unsafe` code may live (#2507).
3. ASIO for any other Craft app.
