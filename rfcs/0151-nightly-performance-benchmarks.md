# RFC-0151: Daily performance benchmarks on each published nightly

## 1. Why performance regressions are found late

1. **Nothing measures speed between releases.** Correctness has CI on every pull request and a gate on every nightly ([RFC-0118](0118-nightly-delivery.md)). Speed has neither. A regression is found when a user compares two releases on their own machine, or when someone stops and benchmarks versions by hand. By then, weeks of merges sit between the good version and the bad one.
2. **A recent case in WordCraft.**
   1. [wordcraft#7101](https://github.com/storytold/wordcraft/pull/7101), the UI port onto the craft framework, merged on 20 November 2026.
   2. On 23 November, [wordcraft#7674](https://github.com/storytold/wordcraft/issues/7674) reported that WordCraft used about 85% of a core while idle, against about 10% on v0.18.1.
   3. A manual longitudinal benchmark ([wordcraft#8112](https://github.com/storytold/wordcraft/issues/8112)) ran every release from v0.15.0 to v0.19.1, plus `main`, with the same synthetic 100-page document and `perf_probe`:

      | Metric (`perf_probe --synthetic`) | v0.19.1 | `main` (`c6d71b829`) |
      | :--- | ---: | ---: |
      | Idle frame, median | 1.0 ms | 10.3 ms (10×) |
      | Window resize, median | 1.4 ms | 32.2 ms (23×) |
      | Ribbon tab switch, median | 5.1 ms | 34.7 ms (7×) |
      | Typing in a long paragraph, two frames | 30.7 ms | 82.9 ms (2.7×) |
      | Wheel scroll, frames over 33 ms | 0 | 28 |
      | Peak memory (`VmHWM`) | 233 MB | 699 MB; 381 MB after [wordcraft#7908](https://github.com/storytold/wordcraft/pull/7908)–[#7914](https://github.com/storytold/wordcraft/pull/7914) |

      From v0.15.0 to v0.19.1 the same numbers barely move: idle 0.9–1.0 ms, resize 1.3–1.4 ms, ribbon 4.8–5.2 ms. The jump comes after v0.19.1.
   4. **What it cost.** From the report on 23 November to 13 December: the epic [wordcraft#7905](https://github.com/storytold/wordcraft/issues/7905), about 15 merged pull requests in WordCraft and craft-libs (about 4,500 changed lines), and three pull requests still open. Idle is back to parity. Window resize is still about 7× slower and ribbon switching about 3× slower than v0.19.1 ([wordcraft#8194](https://github.com/storytold/wordcraft/issues/8194)).
3. **What a daily run would have changed.** The same `perf_probe` run on each nightly would have shown a 10× idle-frame jump on the first nightly after 20 November. The search would have started from one day of merges, with the author of the change still on it, instead of from several releases.
4. **Other apps show the same pattern.** Users find CPU regressions by running two releases side by side: [texturecraft#458](https://github.com/storytold/texturecraft/issues/458) (mask-editing stalls, 0.4.0 against 0.6.1) and [vectorcraft#10246](https://github.com/storytold/vectorcraft/issues/10246) (v0.25 against 0.24.1). Some reports are GPU- or driver-specific, such as [figcraft#2774](https://github.com/storytold/figcraft/issues/2774) and [photocraft#8332](https://github.com/storytold/photocraft/issues/8332). This RFC does not claim to catch those (§6.3).
5. **The benchmarks already exist; only the schedule and the memory are missing.**
   1. WordCraft: `perf_probe` (`crates/ui-egui/examples/perf_probe.rs`) opens a `.docx` file (or generates a workload with `--synthetic`) and prints JSON with the count, median, p95 and maximum of each scenario's frame times, plus RSS and peak memory.
   2. VectorCraft: `export_bench` (`crates/engine/examples/export_bench.rs`) exports each example file several times and prints the median and fastest run.
   3. Nobody runs them on a schedule, and nobody keeps the results.

## 2. What this RFC does not change

1. **Nothing gates on speed.** No benchmark is a required check, an input to signing, or a reason to skip a nightly or hold a release. [testing.md](../standards/testing.md) F2 keeps wall-clock assertions out of tests because shared runners are noisy ([wordcraft#6873](https://github.com/storytold/wordcraft/pull/6873): one test took 0.95 s locally and 23 s under coverage). A report is information, not a check.
2. **Nightly selection and publication are unchanged.** RFC-0118 decides which commit ships. This RFC only reads what it recorded, after publication.
3. **Complexity checks stay where they are.** `craft-testkit`'s `growth::assert_linear` ([RFC-0035](0035-shared-test-and-dev-tooling-crates.md)) catches quadratic growth by counting steps, without a clock ([wordcraft#3614](https://github.com/storytold/wordcraft/issues/3614)). This RFC covers what step counts cannot see: frame time, idle CPU, wall-clock time and memory on realistic documents. That is the kind of regression in §1.2.

## 3. Proposal

1. **Where it runs: outside the app's repository.** The benchmarks run in one shared repository, `storytold/craft-perf`, not in the app's nightly workflow.
   1. *Why.* The nightly publication gate refuses any check on the candidate or baseline commit that is neither a reviewed required check nor part of the producer run, and fails closed (`craft-common-actions/docs/nightly-builds.md`). A benchmark job in the app repository, even one allowed to fail, could therefore stop a nightly. A workflow in another repository creates no check runs on the app's commits, so it cannot reach the gate at all.
   2. It needs read access to public app repositories only. It holds no signing, packaging or release token.
2. **Which commit.** Once a day, after the app's nightly window, it reads the commit the last *published* nightly recorded (RFC-0118 §2.5). If there is no new published nightly since the last benchmark, it skips and says why.
3. **What it compares against.**
   1. *Side by side.* In the same job, on the same runner, it builds and runs the new nightly commit and the previous published nightly commit, with their iterations interleaved. Both runs see the same machine, so runner-to-runner noise cancels. The search window is the merges between two nightlies, usually one day.
   2. *Trend.* Each result is also kept (§3.7), so a slow drift that no single day shows still appears.
4. **What it builds.** The benches are `cargo` examples, not shipped binaries, so each commit is built from source with the app's release profile and the shared Rust cache. Each commit uses the toolchain it pins.
5. **Scenarios.** Each app that opts in lists a few deterministic, headless scenarios, starting from the benches it already has: startup then idle frames or idle CPU; opening a large document; edit latency (p50 and p95); export. A scenario is a command that prints the JSON shape `perf_probe` already prints.
6. **Measurement and flags.**
   1. Warm-up, then at least 7 interleaved iterations per commit. Report the median and p95 time, and peak RSS where the platform exposes it (Linux `/proc` today).
   2. A scenario is flagged when the new commit is slower than the previous one by more than the threshold. The pilot starts at 20% and sets the final value from measured run-to-run spread (§4.1).
   3. A flagged scenario is rerun once. It is reported only if it is still over the threshold.
7. **Output.**
   1. One JSON file per app per run, committed to a data branch of `storytold/craft-perf`. This keeps history indefinitely; Actions artifacts expire after 90 days.
   2. A Markdown table in the job summary, linking both commits and the `git log` range between them.
   3. A flag opens, or updates, one issue in the app's repository with the table and the commit range. It is never a failed check.
8. **Fixtures.**
   1. Scale fixtures are generated by code from a fixed seed, as `perf_probe --synthetic` already does ([clean-room.md](../standards/clean-room.md) §4.1).
   2. Real-format files come from the app's corpus repository or a committed manifest pointing to a pinned release or commit and verified by sha256, as [testing.md](../standards/testing.md)'s Fixtures section and [clean-room.md](../standards/clean-room.md) §4.2 say. Nothing over 100 KB is committed to an app repository. For WordCraft, a pinned snapshot of `wordcraft-book.docx` built from [batistalucasv/wordcraft-book](https://github.com/batistalucasv/wordcraft-book) (15 chapters, 187 pages, 44 tables, 67 embedded images, about 25 MB; text and figures under `CC-BY-SA-4.0`, build tools under `MIT`, both on [licences.md](../standards/licences.md)) exercises real `.docx` parsing (`open_ms`), mixed layout and image memory pressure without using any proprietary file.
   3. Every fixture records its provenance (clean-room.md §4).
9. **Ownership.**
   1. Each app that opts in names who reads its flags. It is not the release managers' job: RFC-0118 §2.5 makes them responsible for delivering the nightly, not for its speed.
   2. If an app's scenarios fail to run for 7 days in a row, its owner fixes them or the app is paused. A broken benchmark never blocks anything else.

## 4. Rollout

1. **Pilot, report-only, two weeks.** WordCraft (`perf_probe` on a pinned `wordcraft-book.docx` snapshot from [batistalucasv/wordcraft-book](https://github.com/batistalucasv/wordcraft-book), with `--synthetic` as the generated scale workload) and VectorCraft (`export_bench`), Linux x86_64 on a GitHub-hosted runner. Record, per scenario, the run-to-run spread of the side-by-side comparison and the runner minutes used. Also run `perf_probe` once on the commit before and after wordcraft#7101, to check that the setup flags the regression in §1.2.
2. **Review.** Report the spread, the minutes, and every flag with whether it was real. Set the threshold from the spread: at least 20%, and at least three times the worst spread seen. If hosted runners are too noisy for that, decide on a dedicated runner before adding apps.
3. **Share.** Once both pilot apps run cleanly, any app opts in by adding its scenarios to `storytold/craft-perf`. No change to the app's own workflows is needed.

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
