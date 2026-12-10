# RFC-0127: Allow `BSD-3-Clause-Clear` for SVT-AV1, and record the AOM patent licence

The maintainers decided on 2026-12-10 to use SVT-AV1, the Alliance for Open Media's AV1 encoder, for
fast AV1 exports: in the video helper (EffectCraft, [RFC-0031](0031-hardware-video-helper.md)) and
possibly inside FilmCraft. SVT-AV1 is licensed under `BSD-3-Clause-Clear`, which is not on the allowlist
in [`standards/licences.md`](../standards/licences.md), and it comes with a separate patent licence that
has no SPDX identifier. This RFC adds the identifier for that one use, and says how the patent licence is
recorded and shown to users.

**Affects:** craft-libs, EffectCraft and FilmCraft (and any repository that ships an AV1 encoder or
decoder, §5).

**Legal review.** The patent paragraphs (§3, §5, §6) need a reviewer with legal background before merge
(§6). Nothing here is legal advice.

## 1. Where it comes from

1. SVT-AV1 ([github.com/AOMediaCodec/SVT-AV1](https://github.com/AOMediaCodec/SVT-AV1)), release
   v4.3.1, commit `462771f87694e959cc1d3f9addde23d7015662e3`. Its `LICENSE.md` is the "BSD 3-Clause
   Clear License", Copyright (c) 2021, Alliance for Open Media. Its `PATENTS.md` is the Alliance for
   Open Media Patent License 1.0.
2. It is built from vendored, pinned source in craft-libs (`vendor/svt-av1/`) into a static library by
   the craft-libs crates `craft-svt-av1-sys` and `craft-svt-av1`. No prebuilt library is downloaded.
3. The vendored tree also contains code under licences already on the list: `third_party/fastfeat`
   (`BSD-3-Clause`), `third_party/safestringlib` (`MIT`), `third_party/googletest` (`BSD-3-Clause`,
   tests only) and `third_party/aom`, `third_party/aom_dsp` (`BSD-2-Clause`, to be confirmed from the
   file headers when the source is vendored).
4. It ships in two places only: the video helper program built from craft-libs, and, if FilmCraft's
   maintainers choose it, FilmCraft's `filmcraft-platform` behind a cargo feature.

## 2. The copyright licence

1. **BSD-3-Clause-Clear** is the three-clause BSD licence with one added sentence: it says that no patent
   rights are granted by it.
2. The copyright conditions are the same as `BSD-3-Clause`: keep the copyright notice, the conditions and
   the disclaimer with source and binary copies, and don't use the copyright holder's name to endorse the
   product. `ATTRIBUTION.md` and `NOTICE` meet them the same way they meet `BSD-3-Clause` today.

## 3. The patent licence

**Alliance for Open Media Patent License 1.0** is where the patent permission comes from. In summary
(the text in `PATENTS.md` governs):

1. §1.1: each Licensor grants a royalty-free, worldwide, non-exclusive patent licence to its Necessary
   Claims to make, use, sell, offer for sale, import or distribute any Implementation (an AV1 encoder or
   decoder as the licence defines them).
2. §1.2: as a condition, the licensee makes its own Necessary Claims available under the same licence,
   and reproduces the licence with the Implementation: for source, in the root directory of the source;
   for any other form, in the documentation, legal notices or other written materials.
3. §1.3: defensive termination. A licensee who starts patent litigation claiming that an Implementation
   infringes Necessary Claims loses the licences granted to it, with stated exceptions.

## 4. Decision

1. Add `BSD-3-Clause-Clear` to `standards/licences.md` in a new list of **scoped identifiers**. A scoped
   identifier MAY be used only where its entry says. For `BSD-3-Clause-Clear`:
   - it MAY be used for SVT-AV1 vendored in storytold/craft-libs, for the crates that build and wrap it,
     and for programs and apps that link it (the video helper, FilmCraft's `filmcraft-platform`);
   - it MUST NOT be used for any other dependency until an RFC widens the scope.
2. Record the patent licence as `LicenseRef-AOM-Patent-License-1.0`. It is not a copyright licence and
   is not added to the allowlist; it is a notice that MUST travel with the code it covers:
   - the vendored source MUST keep `PATENTS.md` at the root of `vendor/svt-av1/`, unmodified (the
     licence's condition for source distribution);
   - `ATTRIBUTION.md` rows for SVT-AV1 MUST name it next to the licence, as
     `BSD-3-Clause-Clear; patent licence: LicenseRef-AOM-Patent-License-1.0`;
   - the full text MUST be kept in `licenses/aom-patent-1.0/PATENTS.md` in each repository that ships an
     AV1 Implementation in binary form.
3. **Notices.** A repository that ships SVT-AV1 or another AV1 Implementation relying on the patent
   licence MUST:
   - add to `NOTICE` the SVT-AV1 copyright line, the BSD-3-Clause-Clear text (or a pointer to the
     retained `LICENSE.md`), and the AOM Patent License 1.0 text (or a pointer to
     `licenses/aom-patent-1.0/PATENTS.md`);
   - add an `ATTRIBUTION.md` row with source URL, commit and licence, as for any vendored code;
   - include both texts in the legal notices a user can see in the shipped product: the app's About or
     legal screen where it has one, and the `NOTICE` file in every package (app bundle, installer,
     archive, Flatpak). An app without such a screen SHOULD add one; until then the packaged `NOTICE`
     file is the place.
   - The video helper, when packaged on its own, MUST carry its own `NOTICE` with both texts.
4. The `deny.toml` of a repository that links SVT-AV1 MAY allow `BSD-3-Clause-Clear` for the SVT crates
   only (a per-crate exception), and `LicenseRef-AOM-Patent-License-1.0` is not used in crate `license`
   fields.

## 5. The AV1 code we already ship

1. EffectCraft and FilmCraft already ship an AV1 encoder and decoder of our own (craft-video, `av1`
   features), and rav1e is an optional dependency that carries the same `PATENTS` file.
2. If we rely on the AOM patent licence for that code, its §1.2 asks us to reproduce the licence in our
   legal notices, and today no `NOTICE` or `ATTRIBUTION.md` in craft-libs, EffectCraft or FilmCraft does.
   §4.3 applies to those repositories too, so that fix lands with this RFC whether or not SVT-AV1 ships
   first.
3. Whether our own encoder and decoder count as an "Implementation" under the licence's definitions is a
   question for the legal review (§6), not something this RFC decides.

## 6. Legal review

Before merge, a reviewer with legal background checks: the scope of the §1.1 grant for our own AV1 code
and for SVT-AV1; the §1.2 condition that a licensee makes its own Necessary Claims available (we know of
no patents held by the project, but this is not verified); the effect of §1.3 on contributors and
distributors; and whether the notice placement in §4.3 meets §1.2(b). The reviewer's conclusion is
recorded in the pull request. This RFC states what the texts say; it does not state a legal conclusion.

## 7. Not in this RFC

1. Patent questions for H.264, HEVC and AAC, which the apps also encode (tracked separately).
2. libaom, dav1d or any other AOM-licensed library. Each needs its own RFC, even under the same licence.
3. The build policy for C libraries (vendored source, built per target in CI, never a prebuilt library
   downloaded at build time) and the `unsafe` exception for the SVT crates: those are decided by the
   RFC-0031 amendment that lets the video helper host software encoders
   ([storytold/craft-contrib#128](https://github.com/storytold/craft-contrib/pull/128)), and in craft-libs' `AGENTS.md`.

## 8. Alternatives

1. **Add `BSD-3-Clause-Clear` to the allowlist without a scope.** Simpler, but the "no patent rights"
   sentence means each use needs a look at its patent situation; scoping keeps that look per RFC.
2. **Use libaom (`BSD-2-Clause` + the same patent licence) instead.** Needs no new identifier, but it was
   not measured for speed here, and it relies on the same patent licence, so the notice work is the same.
3. **Run `SvtAv1EncApp` as a program the user installs.** Avoids shipping it, but loses the options the
   export needs and puts the install on users.
