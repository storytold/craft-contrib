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
4. The SDK is never committed to any Craft repository. Official builds fetch a named SDK version, check its SHA-256 against a value recorded in the repository, and pass it to cpal through `CPAL_ASIO_DIR`. They don't use cpal's default download, which fetches an unversioned URL with no hash check.
5. ASIO goes only into the release channels that the executed agreement covers. Three are intended: tagged releases, nightly builds, and the copies of those builds that the ArtCraft Launcher installs. Each carries ASIO only once the countersigned agreement in §2.3 covers it; until that is confirmed (§5.2), and for any channel it doesn't cover, that channel stays on WASAPI. This applies on top of §§2.9, 2.10 and 3.
6. SoundCraft's `ATTRIBUTION.md` and `NOTICE` record the SDK, its version and the agreement. The About window and documentation name ASIO as Steinberg's trademark wherever SoundCraft uses the ASIO name or logo, following the *Steinberg ASIO Usage Guidelines* that come with the SDK.
7. Contributors' own builds are unaffected: anyone can still build with `--features asio` themselves, under whichever SDK licence applies to them.
8. WASAPI stays the default and fully supported audio path on Windows. ASIO is used only when the user picks it in the Playback Engine.
9. A tagged release ships with ASIO only on an architecture that has passed the validation gate in §3. Each architecture is gated on its own: x64 can ship once it passes, and Arm64 stays on WASAPI until it has passed too. x64 nightlies are the one exception, and only once the agreement is signed: they may carry ASIO before the gate passes, so testers can run it (§2.10). "Once the agreement is signed" in this RFC means the countersigned copy in §2.3 has been received, not merely that the organisation has signed its side.
10. Nightly builds come first. Once the countersigned agreement in §2.3 has been received, x64 nightlies may carry ASIO so testers can run the gate. Tagged releases follow when it passes, with the results recorded in the RFC-0117 release matrix.

## 3. Validation gate

An architecture's tagged releases include ASIO only after these checks pass on that architecture, with the results posted on this RFC or its tracking issue. x64 nightlies may carry ASIO before then, once the countersigned agreement in §2.3 has been received, so these checks can be run on them (§2.10).

**Drivers and devices**
1. ASIO4ALL, plus at least one native vendor driver.
2. At least one interface with more than two channels.
3. x64 and Arm64 are checked separately (§2.9). Arm64 needs a tester with Arm64 hardware and an Arm64 ASIO driver.

**What to check on each**
1. Recording through a loopback lands the take in the right place at 64, 256 and 1024 frames, at 44.1 and 48 kHz, and at 96 kHz where the interface supports it.
2. The driver's native sample format (16-, 24- or 32-bit integer, or float) converts correctly: a known test tone records at the expected level, without clipping or distortion near full scale. A format SoundCraft can't convert is refused with a clear message, never played or recorded wrongly.
3. Changing the buffer size and sample rate with a session open, then recording again, works.
4. Unplugging and replugging the device while playing and while recording recovers without a restart.
5. A 30–60 minute multitrack recording runs with no dropouts.
6. When another application already holds the driver, SoundCraft shows a clear message instead of hanging.
7. When settings change in the driver's own control panel (buffer size, clock), SoundCraft follows the driver's reset request and keeps working without a restart.
8. Switching between ASIO and WASAPI in the Playback Engine and back, then recording, works without a restart.
9. Sleep and wake with the device connected works.

**Driver safety**
1. ASIO drivers load inside SoundCraft's process, so a driver is loaded only once the user picks ASIO.
2. If SoundCraft crashed while an ASIO driver was loaded, the next launch falls back to WASAPI and says why.

**Known issues the gate must catch**
1. On `main`, ASIO4ALL can't record an input (storytold/soundcraft#1737 fixes it).
2. ASIO4ALL's reported latency was about 13 ms short of the measured round trip.

## 4. Why the proprietary agreement and not GPLv3

1. The proprietary agreement leaves SoundCraft's source under MIT OR Apache-2.0 (§2.2). It settles the terms for the ASIO SDK only, not the licensing of every bundled component: each other dependency, font and asset keeps its own licence and its usual licence check. Unlike a GPLv3 build (§4.2), it adds no GPLv3 compatibility check.
2. A GPLv3 Windows build would be a second licence for the same app. Every bundled dependency, font and asset would need checking for GPLv3 compatibility, and the combined build would ship under GPLv3 with its source.
3. The proprietary agreement costs nothing. The cost is one signature from the organisation.

## 5. Open questions

1. Who signs: which owner of the storytold organisation, and whether Steinberg wants a company or an individual's name on the agreement.
2. Whether one signed agreement covers all three channels (§2.5) and future releases, or Steinberg wants each listed.
3. Whether the agreement asks for anything beyond the licence text quoted above, for example a notice in the installer. The agreement PDF ships with the SDK; whoever signs should read it in full.

## 6. Not in this RFC

1. A GPLv3 build of SoundCraft.
2. Porting another project's ASIO backend instead of cpal's. That's an engineering choice, and also needs a decision on where its `unsafe` code may live (#2507).
3. ASIO for any other Craft app.
