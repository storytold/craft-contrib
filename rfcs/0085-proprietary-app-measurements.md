# RFC-0085: Measuring a Proprietary App's Output

Updates: [RFC-0072](0072-shared-agents-md.md)

Standards: [standards/clean-room.md](../standards/clean-room.md)

## Summary

This RFC settles item 3, "Measurements", of `standards/clean-room.md` § 2 "Observing a proprietary app", which today forbids any work that uses numbers measured from an app's output. Measuring is allowed and the results may tune our own work. What we commit or publish must not contain the app's output, and we say how tuned values were obtained.

## Motivating cases

- **Cameras missing from open data.** `rawtoaces-data` has no spectral sensitivities for the Canon EOS 6D or the Rebel T100 / 2000D / 3000D / 4000D, so LightCraft cannot build accurate colour matrices for them. Contributors have raw files from these cameras and can export them from the vendor's own converter to measure against.
- **The Highlights slider.** AlexChambers measured Lightroom's Highlights on 350 of their own Sony raws (lightcraft#523): at -100 today's slider closes 12 to 16% of the gap, the frame-relative rule in lightcraft#4100 about 40%, and a fitted model about 90%. That work has been paused since RFC-0072 merged.

## Standard text

In `standards/clean-room.md` § 2, replace item 3 with:

```markdown
3. **Measurements.** You MAY measure the app's output and use the results to tune your own work. What you commit or publish MUST NOT contain the app's output. You SHOULD state how tuned values were obtained.
```

and in item 4, "Captures", add "exports" to the list:

```markdown
4. **Captures.** Screenshots, recordings, exports and observation notes stay in the gitignored `plan/` folder. You SHOULD NOT commit, publish, link, embed or trace them, and SHOULD NOT attach them to issues or pull requests.
```
