# RFC-NNNN: Stable build and promotion

## 1. Why a draft is not enough

1. Shared [`release.yml`](https://github.com/storytold/craft-common-actions/blob/5a2488a00469f7a48851b1eaf2ada30668d4ca14/.github/workflows/release.yml#L897-L964) can push Flatpak OCI stable tags during the build, before a GitHub release goes live. Its [draft upload](https://github.com/storytold/craft-common-actions/blob/5a2488a00469f7a48851b1eaf2ada30668d4ca14/actions/draft-release/action.yml#L99-L114) can also overwrite same-named files with `--clobber`. A draft does not hold back every channel or prove the file you tested is still there.
2. In [WordCraft 0.20.1](https://github.com/storytold/wordcraft/actions/runs/47401075439), the tested Windows installer shipped, but a build retry moved Flatpak stable tags before GitHub published. On 7 December 2026, Craft Anything 0.7.0 was on a GHCR stable tag while [GitHub stable was 0.6.1](https://github.com/storytold/craft-anything/releases/tag/v0.6.1).

## 2. Build once, test, then promote

1. **Build and sign once per candidate on a protected ref.** The build can sign but cannot publish. It never touches a production registry, release, feed, or download channel.
2. **Seal the signed output.** Keep the final signed files and one SHA-256 manifest immutable and unpromoted during review. They reach no release channel, though signed-in GitHub users can still download them deliberately; use private staging only for embargoed or sensitive builds. The manifest lists the source commit, exact files, and digests, including OCI images and any detached signatures. Any change to the files or manifest starts a new candidate that needs fresh tests and sign-offs.
3. **Review those exact files.** Tests and sign-offs must name the same manifest digest and use the exact signed files it lists. Approval roles and manual OS coverage are out of scope here; they belong to the release process in [#117](https://github.com/storytold/craft-contrib/pull/117), if accepted.
4. **Promote without rebuilding.** A separate step checks required evidence, verifies files against the approved manifest, and publishes those exact bytes by digest to every supported stable channel. It never rebuilds, repackages, re-signs, or replaces approved files. Verify what each destination serves; if a channel fails, report it as incomplete and do not substitute another build.

## 3. Pilot and open questions

1. Pilot with AniCraft Flatpak OCI on a private shadow remote, touching no production tags or feeds. Prove both supported architectures get the same digests, clean clients install and launch them, and mismatched content is rejected.
2. Where do we store unpromoted files and the manifest, and how long do we keep a candidate?
3. What order should channels switch in, and how do we resume an interrupted promotion without rebuilding or stranding older updater clients?
