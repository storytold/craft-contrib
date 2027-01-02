# RFC-0151: Daily performance benchmarks on each published nightly

## 1. Why performance regressions are found late

1. **Nothing measures speed between releases.** Correctness has CI on every pull request and a gate on every nightly ([RFC-0118](0118-nightly-delivery.md)). Speed has neither. A regression is found when a user compares two releases on their own machine, or when someone stops and benchmarks versions by hand. By then, weeks of merges sit between the good version and the bad one.
2. **A recent case in WordCraft.**
   1. [wordcraft#7101](https://github.com/storytold/wordcraft/pull/7101), the UI port onto the craft framework, merged on 20 November 2026.
   2. On 23 November, [wordcraft#7674](https://github.com/storytold/wordcraft/issues/7674) reported that WordCraft used about 85% of a core while idle, against about 10% on v0.18.1.
   3. A manual longitudinal benchmark ([wordcraft#8112](https://github.com/storytold/wordcraft/issues/8112)) exported the deterministic 100-page workload once as `bench-100p.docx` and opened that same `.docx` file on every release from v0.15.0 to v0.19.1, plus `main`. Because older revisions' `perf_probe` did not emit idle or memory metrics, those runs kept the production crates unmodified and instrumented `perf_probe` with the study's `idle_60_frames_ms`, `DrainRenderer` and `/proc/self/status` memory counters:

      | Metric (`bench-100p.docx`, instrumented `perf_probe`) | v0.19.1 | `main` (`c6d71b829`) |
      | :--- | ---: | ---: |
      | Idle frame, median | 1.0 ms | 10.3 ms (10×) |
      | Window resize, median | 1.4 ms | 32.2 ms (23×) |
      | Ribbon tab switch, median | 5.1 ms | 34.7 ms (7×) |
      | Typing in a long paragraph, two frames | 30.7 ms | 82.9 ms (2.7×) |
      | Wheel scroll, frames over 33 ms | 0 | 28 |
      | Peak memory (`VmHWM`) | 233 MiB | 699 MiB; 381 MiB after [wordcraft#7908](https://github.com/storytold/wordcraft/pull/7908)–[#7914](https://github.com/storytold/wordcraft/pull/7914) |

      From v0.15.0 to v0.19.1 the same numbers barely move: idle 0.9–1.0 ms, resize 1.3–1.4 ms, ribbon 4.8–5.2 ms. The jump comes after v0.19.1.
   4. **What it cost.** From the report on 23 November to 13 December: the epic [wordcraft#7905](https://github.com/storytold/wordcraft/issues/7905), about 15 merged pull requests in WordCraft and craft-libs (about 4,500 changed lines), and three pull requests still open. Idle is back to parity. Window resize is still about 7× slower and ribbon switching about 3× slower than v0.19.1 ([wordcraft#8194](https://github.com/storytold/wordcraft/issues/8194)).
3. **What a daily run would change.** Neither the pre-port (`09faec42e`) nor the post-port (`b5e0be787`) `perf_probe` shipped `--synthetic` or `idle_60_frames_ms`; both took a `.docx` file path and emitted frame-time stats for typing, scrolling, zoom, ribbon tab switching (`ribbon_tab_ms`) and window resize (`resize_ms`). The pilot therefore replays `09faec42e` against `b5e0be787` on one shared `.docx` input (`bench-100p.docx`, SHA-256 `233e926d2908dd966fc22d59ed4039fd8205c267228856f5b021675ab6f57c9e`) using each commit's unmodified `perf_probe` and their overlapping shipped metrics (`resize_ms`, `ribbon_tab_ms`, `typing_long_para.two_frames_ms`, `scroll_wheel.frame_ms`) to verify whether the first nightly after 20 November would have been flagged (§4.1). Going forward, `perf_probe` on `main` also emits `idle_60_frames_ms` and `memory` (`VmRSS`/`VmHWM`), so a regression like §1.2 narrows the search window to one day of merges rather than several releases.
4. **Other apps show the same pattern.** Users find CPU regressions by running two releases side by side: [texturecraft#458](https://github.com/storytold/texturecraft/issues/458) (mask-editing stalls, 0.4.0 against 0.6.1) and [vectorcraft#10246](https://github.com/storytold/vectorcraft/issues/10246) (v0.25 against 0.24.1). Some reports are GPU- or driver-specific, such as [figcraft#2774](https://github.com/storytold/figcraft/issues/2774) and [photocraft#8332](https://github.com/storytold/photocraft/issues/8332). This RFC does not claim to catch those (§6.3).
5. **The benchmarks already exist; only the schedule and the memory are missing.**
   1. WordCraft: `perf_probe` (`crates/ui-egui/examples/perf_probe.rs`) on `main` opens a `.docx` file (or generates a workload with `--synthetic`) and prints JSON with the count, median, p95 and maximum of each scenario's frame times, plus RSS and peak memory.
   2. VectorCraft: `export_bench` (`crates/engine/examples/export_bench.rs`) exports each example file several times and currently prints only the median and minimum as text.
   3. Nobody runs them on a schedule, and nobody keeps the results.

## 2. What this RFC does not change

1. **Nothing gates on speed.** No benchmark is a required check, an input to signing, or a reason to skip a nightly or hold a release. [testing.md](../standards/testing.md) F2 keeps wall-clock assertions out of tests because shared runners are noisy ([wordcraft#6873](https://github.com/storytold/wordcraft/pull/6873): one test took 0.95 s locally and 23 s under coverage). A report is information, not a check.
2. **Nightly selection and publication are unchanged.** RFC-0118 decides which commit ships. This RFC only reads what it recorded, after publication.
3. **Complexity checks stay where they are.** `craft-testkit`'s `growth::assert_linear` ([RFC-0035](0035-shared-test-and-dev-tooling-crates.md)) catches quadratic growth by counting steps, without a clock ([wordcraft#3614](https://github.com/storytold/wordcraft/issues/3614)). This RFC covers what step counts cannot see: frame time, idle CPU, wall-clock time and memory on realistic documents. That is the kind of regression in §1.2.

## 3. Proposal

1. **Where it runs: outside the app's repository.** The benchmarks run in one shared repository, `storytold/craft-perf`, not in the app's nightly workflow.
   1. *Why.* The nightly publication gate refuses any check on the candidate or baseline commit that is neither a reviewed required check nor part of the producer run, and fails closed (`craft-common-actions/docs/nightly-builds.md`). A benchmark job in the app repository, even one allowed to fail, could therefore stop a nightly. A workflow in another repository creates no check runs on the app's commits, so it cannot reach the gate at all.
   2. The measurement job runs read-only (`permissions: {}`, reading public app repositories without any write token or secret). A plan job that runs no app code chooses what is measured, and a separate publisher job handles writes (§3.7). None of them holds any signing, packaging, release or check-run permission.
2. **Which commits.** Once a day, after the app's nightly window, it reads all nightlies *published* since the last benchmarked nightly `A`, in publication order. If no newer nightly has published since `A`, it skips and says why.
   1. *Publication record.* RFC-0118 §2.5 records what each run selected, not whether it published, so the job reads the app repository's GitHub Releases. A nightly is published when its `-nightly.` tag has a release with `draft: false` and `prerelease: true`. The commit is `source_commit` in that release's `NIGHTLY.json`.
   2. *Order.* Sort by the release's `published_at` from the GitHub API, which also orders several manual runs between two polls. Do not use the `published_at` inside `NIGHTLY.json`: it is the build identity's time, set before signing.
   3. *Selected but not published.* The job also lists the app's nightly producer runs (`nightly.yml` on `main`) since `A`. The release tag carries the producer's run ID and attempt, so a run matches its release exactly. A finished run whose commit has no published release is an unmeasured commit (§3.3.2). If its build or signing is still in progress, it is recorded as pending and checked again at the next poll.
3. **What it compares against.**
   1. *Consecutive pairs, side by side.* Starting from the last benchmarked nightly `A`, the job compares each consecutive published pair in order (`A→B`; if `B` and `C` both published before the poll, `A→B` and `B→C`) on the same runner with their iterations interleaved, advancing the last-benchmarked cursor after each completed pair. Both commits in a pair see the same machine, so runner-to-runner noise cancels and a slowdown introduced in `B` and retained in `C` cannot escape the alert.
   2. *Missing intervals.* If a per-run pair cap defers older pairs, an intermediate nightly `B` fails to build in the benchmark, or a selected commit `B` was never published (§3.2.3), the job records the unmeasured interval explicitly in the JSON result, job summary and any issue update rather than silently comparing only `B→C`. When it bypasses an unbuildable or unpublished `B`, it compares `A→C` and lists `B` with its commit, the reason (`build-failed`, `not-published` or `pending`) and, for an unpublished `B`, a link to its producer run.
   3. *Trend.* Each result is also kept (§3.7), so a slow drift that no single day shows still appears.
4. **What it builds.** The benches are `cargo` examples, not shipped binaries, so each commit is built from source with the app's release profile and the shared Rust cache. Each commit uses the toolchain its repository selects (note that some repositories select a floating channel rather than an exact version — for example, VectorCraft's `rust-toolchain.toml` selects `stable`, and WordCraft specifies only `rust-version` in `Cargo.toml`). Every run records the exact resolved compiler (`rustc -Vv`: version, commit hash and host triple) for both commits so compiler updates are visible in the trend.
5. **Scenarios.** Each app that opts in lists a few deterministic, headless scenarios, starting from the benches it already has: startup then idle frames or idle CPU; opening a large document; edit latency (p50 and p95); export. Each scenario produces structured JSON preserving individual sample values and explicit units (such as `ms`, `MiB`, `bytes`, `count`), either directly from the probe or through a thin adapter in `storytold/craft-perf`.
6. **Measurement and flags.**
   1. Warm-up, then at least 7 interleaved iterations per commit. Preserve every individual sample and its unit in the run's JSON, along with the resolved compiler (§3.4) and peak RSS where the platform exposes it (Linux `/proc` today).
   2. Compute median and p95 only from preserved individual samples. Neither pilot probe prints individual samples today: VectorCraft's `export_bench` prints a median and minimum as text, and WordCraft's `perf_probe` prints `n`, `med`, `p95` and `max` per scenario. Before reporting p95 for such a probe, emit individual samples with units (for example via a raw-samples mode, or one timed sample per interleaved invocation when measuring fresh-session exports). Until then, keep each invocation's emitted median as one sample, compare the median of those across the interleaved iterations, and omit p95: per-invocation p95 values cannot be combined into a p95 of all frames.
   3. A scenario is flagged when the new commit is slower than the previous one by more than the threshold. The pilot starts at 20% and sets the final value from measured run-to-run spread (§4.1).
   4. A flagged scenario is rerun once. It is reported only if it is still over the threshold.
7. **Output and privilege separation.**
   1. *Trusted plan job.* A `plan` job that runs no app code applies §3.2 and §3.3 and fixes the app, its repository, the commit pair, the scenarios, any unmeasured interval and the destination path on the `data` branch. The app, repository and path come from the opt-in configuration committed to `storytold/craft-perf`. The plan reaches the other jobs as job outputs, not as an artifact, because the measured code could replace an artifact. Each app and commit pair runs in its own workflow run.
   2. *Read-only measurement job.* The job that builds and runs app code holds no write permissions or secrets. It writes only the structured JSON result, to a workflow artifact. App code can write arbitrary bytes there, so the artifact is untrusted input, and so is anything this job writes to its own job summary.
   3. *Separate publisher job.* A distinct publisher job in the same `storytold/craft-perf` workflow run starts after measurement completes, executes no app code, and is the only actor allowed to write, after the checks in §3.7.4:
      - Using `storytold/craft-perf`'s `GITHUB_TOKEN` (`contents: write`), it commits one JSON file per app per run to the `data` branch of `storytold/craft-perf` (keeping history beyond the 90-day Actions artifact expiry).
      - Using a dedicated GitHub App installation (`craft-perf-publisher`, configured by org maintainers with `issues: write` restricted to opted-in app repositories and no `contents`, `checks`, `statuses`, `actions` or signing permissions), it opens or updates one tracking issue in the planned app's repository when a confirmed flag is present. The token for each run is limited to that one repository. These writes stay disabled during the pilot and until the boundary is verified (§4.3).
   4. *Binding the artifact to the plan.* A valid schema does not show which app or commits an artifact belongs to. From the pilot onward, the publisher:
      - takes the destination repository, the `data` path and the expected commit identities only from the plan, and reads only the artifact of its own workflow run;
      - requires the app and both full commit SHAs in the artifact to equal the plan's. On any mismatch or failed check it rejects the whole artifact, writes nothing to `data` or to any issue, does not advance the last-benchmarked cursor, and fails its own run;
      - accepts only planned scenarios, known units, finite numbers and status values from a fixed list, and limits the file size, the number of samples and the length of every string. The remaining text, such as the `rustc -Vv` fields, must match a strict pattern;
      - recomputes medians, p95 where §3.6.2 allows it, and flags from the samples, instead of trusting a verdict in the artifact;
      - builds every URL, Markdown table and issue title and body from its own templates, using the plan's identities and the checked values. It never uses a destination, link or Markdown from the artifact.
   5. *What this does not prove.* The checks stop a measurement from redirecting a write or injecting content. They cannot show that the numbers are honest: app code can still misreport its own results for the planned pair.
   6. The publisher's job summary and any issue update contain a Markdown table with links to both commits, the commit range between them, and any unmeasured interval (§3.3). A flag is never a failed check.
8. **Fixtures.**
   1. Scale fixtures are generated by code from a fixed seed, as `perf_probe --synthetic` already does ([clean-room.md](../standards/clean-room.md) §4.1).
   2. Real-format files come from the app's corpus repository or a committed manifest pointing to a pinned release or commit and verified by sha256, as [testing.md](../standards/testing.md)'s Fixtures section and [clean-room.md](../standards/clean-room.md) §4.2 say. Nothing over 100 KB is committed to an app repository. For WordCraft, a pinned snapshot of `wordcraft-book.docx` built from [batistalucasv/wordcraft-book](https://github.com/batistalucasv/wordcraft-book) (15 chapters, 187 pages, 44 tables, 67 embedded images, about 25 MB) is a candidate real-format fixture that exercises `.docx` parsing (`open_ms`), mixed layout and image memory pressure without using any proprietary file. Its [source licence notice](https://github.com/batistalucasv/wordcraft-book/blob/6d65031ef290432dd85ad183b12d7474ac103eb3/README.md#L52-L54) has exceptions: text and figures are under `CC-BY-SA-4.0` and build tools under `MIT`, while ArtCraft and WordCraft names, logos and icons are trademarks of ArtCraft and are not covered (see [licences.md](../standards/licences.md) Trademarks and [clean-room.md](../standards/clean-room.md) §3.7).
   3. Every fixture records its provenance and snapshot-specific terms in the fixture manifest and `ATTRIBUTION.md` ([clean-room.md](../standards/clean-room.md) §4–5): the exact pinned commit or release, SHA-256, how the snapshot was built or obtained, and the licence and exceptions that apply to the items inside that chosen snapshot (including embedded images, fonts and trademarked marks), rather than inferring terms for every item from the source repository's top-level licence.
9. **Ownership.**
   1. Each app that opts in names who reads its flags. It is not the release managers' job: RFC-0118 §2.5 makes them responsible for delivering the nightly, not for its speed.
   2. If an app's scenarios fail to run for 7 days in a row, its owner fixes them or the app is paused. A broken benchmark never blocks anything else.

## 4. Rollout

1. **Pilot, report-only, two weeks.** WordCraft (`perf_probe` on current `main` nightlies using `--synthetic` as the generated scale workload and, once its pinned snapshot manifest and item terms under §3.8.3 are recorded, a pinned `wordcraft-book.docx` snapshot) and VectorCraft (`export_bench`), Linux x86_64 on a GitHub-hosted runner. Both report medians only until their probes emit individual samples (§3.6.2). The measurement job runs read-only, and the publisher applies §3.7.4 and commits only to `storytold/craft-perf` (no app-repo issue updates during the pilot). Record, per scenario, the samples §3.6.2 allows with their units, the resolved compiler (`rustc -Vv`), the run-to-run spread of the side-by-side comparison, and the runner minutes used.
   - *Historical replay of wordcraft#7101.* Run one side-by-side replay comparing `09faec42e` (pre-port) and `b5e0be787` (post-port) with **common input** `bench-100p.docx` (SHA-256 `233e926d2908dd966fc22d59ed4039fd8205c267228856f5b021675ab6f57c9e`), **harness** each commit's own unmodified `crates/ui-egui/examples/perf_probe.rs` built with `--release`, and **common metrics** `resize_ms`, `ribbon_tab_ms`, `typing_long_para.two_frames_ms` and `scroll_wheel.frame_ms`. Neither commit shipped `--synthetic` or `idle_60_frames_ms`, so neither is used. Compare medians only, as §3.6.2 describes: the unmodified probes print summaries, not individual samples, so the replay reports no p95. Report whether that replay flags the regression in §1.2.
2. **Review.** Report the spread, the minutes, and every flag with whether it was real. Set the threshold from the spread: at least 20%, and at least three times the worst spread seen. If hosted runners are too noisy for that, decide on a dedicated runner before adding apps.
3. **Enable app issue writes.** The end of the pilot does not enable them. They stay disabled until negative tests, run against the real publisher, show that it rejects each of these artifacts and writes nothing to `data` or to any issue:
   1. a schema-valid artifact that claims another opted-in app;
   2. a schema-valid artifact for the planned app that claims a different commit pair;
   3. an artifact with an unplanned scenario, an oversized field, or Markdown or a URL in a text field.

   The tests stay in `storytold/craft-perf`'s CI, so a later change to the publisher cannot remove the boundary unnoticed.
4. **Share.** Once both pilot apps run cleanly, any app opts in by adding its scenarios to `storytold/craft-perf`. No change to the app's own workflows is needed.

## 5. Cost

1. **Runner time.** Two release builds (mostly from cache) and the scenario runs per app per day, on one Linux runner. The pilot measures the real figure (§4.1). Expanding beyond the pilot needs that number.
2. **People.** One named owner per app reads flags. No release manager, reviewer or contributor takes on new work, and no pull request waits longer.
3. **Against that.** §1.2 is about 15 pull requests and three weeks of work after the fact, with the gap still open. A one-day search window costs a fraction of that.

## 6. Out of scope

1. Gating pull requests, nightlies or releases (§2.1).
2. Complexity checks (§2.3).
3. GPU- and driver-specific regressions, such as [photocraft#8718](https://github.com/storytold/photocraft/issues/8718) and figcraft#2774. Hosted runners have no matching hardware.
4. Benchmarks on pull requests. A pull request author can still run the same scenarios by hand.

## 7. Alternatives

1. **A job inside the nightly workflow, allowed to fail.** Simplest to wire, and it could reuse the nightly's runner. It is rejected for now because of the fail-closed gate in §3.1.1: an app would risk its nightly for a report. If the gate later gains an authenticated exemption for diagnostics, this RFC can be amended to move the job.
2. **Benchmarks on every pull request.** Finds a regression before it merges, but costs a run per push and needs a stable runner to be trustworthy at that granularity. The daily run gives most of the value for a small part of the cost, and its results are what a later per-PR check would need to calibrate.
3. **Keep comparing releases by hand.** This is what we do today. It costs nothing until it costs what §1.2 cost.
