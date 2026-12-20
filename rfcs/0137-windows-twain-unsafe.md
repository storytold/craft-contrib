# RFC-0137: A reviewed `unsafe` module for Windows TWAIN 2.x scanning

## 1. Where it comes from

1.1 Many Windows multifunction and network scanners, especially office devices configured with SNMPv3 or strict network policies (for example Kyocera ECOSYS MFPs), do not expose WIA or eSCL on Windows and only acquire pages through their vendor-supplied TWAIN 2.x driver (`TWAINDSM.dll`). Some scanners ship native 64-bit TWAIN drivers, while others ship only 32-bit TWAIN drivers (for example certain Brother models), which can only be loaded by a matching 32-bit Windows build because a 64-bit process cannot load a 32-bit driver DLL.

1.2 TWAIN 2.x on Windows is a C ABI DLL interface (`DSM_Entry` function pointer, `#[repr(C, packed(2))]` data structures, Win32 `HGLOBAL` DIB memory handles via `GlobalLock`, `GlobalUnlock`, and `GlobalFree`, and a Win32 STA message loop). Windows ships no built-in CLI for TWAIN, WinRT has no TWAIN API, and there is no maintained safe Rust wrapper crate on crates.io (`twain 0.1.0` from 2021 is unmaintained).

1.3 [RFC-0102](0102-no-script-hosts.md) forbids spawning script hosts such as PowerShell with inline `Add-Type` P/Invoke because antivirus and EDR products flag script-host P/Invoke patterns.

1.4 `AGENTS.md` rule 13 allows `unsafe` only in modules that `## This repository` names, and `storytold/craft-libs` enforces `unsafe_code = "forbid"` across the workspace (with `crates/font-os-windows` as the existing Windows FFI precedent). Changing that rule requires an RFC merged in `storytold/craft-contrib` (`AGENTS.md` rule 2).

## 2. Decision

2.1 `storytold/craft-libs` MAY name one bounded Windows-only TWAIN 2.x FFI crate or module in its `## This repository` section of `AGENTS.md`, following the `crates/font-os-windows` precedent: copy the workspace lints with `unsafe_code = "deny"` instead of `[lints] workspace = true`, and place `#[allow(unsafe_code)]` only on the specific functions that make Win32 or `DSM_Entry` FFI calls.

2.2 The module is strictly bounded:

- 2.2.1 It is compiled only on Windows (`cfg(windows)`, covering both 64-bit and 32-bit Windows builds with architecture-specific ABI checks matching the target pointer width) and exposes only a safe Rust public API for scanner discovery, page acquisition, cancellation, and typed errors.
- 2.2.2 It loads the architecture-matching TWAIN DSM (`TWAINDSM.dll`, and `twain_32.dll` on 32-bit builds if needed) exclusively from the executable's own directory or the Windows System / Windows directories resolved via `GetSystemDirectoryW` or `GetWindowsDirectoryW`, never from `PATH` or the current working directory, to prevent DLL search-order hijacking. No binary `.dll` files are committed to or redistributed by any Craft repository.
- 2.2.3 It uses an allowlisted, maintained binding crate (`windows-sys` or `windows`, licensed `MIT OR Apache-2.0`) for Win32 calls where available, limiting manual `#[repr(C, packed(2))]` definitions and the `DSM_Entry` function pointer type strictly to the TWAIN 2.4 C specification because no maintained Rust TWAIN binding crate exists.
- 2.2.4 Every `unsafe` block carries a `// SAFETY:` comment documenting pointer and handle validity, ownership, and release guarantees (`GlobalUnlock` and `GlobalFree` on every acquired DIB handle, `DSM_MemFree` on capability containers, `MSG_ENDXFER` and `MSG_RESET` on transfer unwind, and balanced `MSG_DISABLEDS`, `MSG_CLOSEDS`, and `MSG_CLOSEDSM` transitions).
- 2.2.5 All DIB-to-BMP header parsing, pixel-buffer length validation, DPI resolution handling, and PDF creation remain in pure safe Rust outside the `unsafe` FFI functions, and multi-page feeder batches enforce an explicit memory cap.
- 2.2.6 It contains no other `unsafe` code, starts no script hosts, and performs no privilege elevation.
- 2.2.7 **On-demand driver loading:** Neither the TWAIN DSM nor any vendor driver is loaded at application startup or during background discovery. The DSM is loaded only when the user explicitly opens TWAIN scanning or chooses to list TWAIN scanners, and a vendor's data source (`MSG_OPENDS`) is opened only once the user picks that scanner.
- 2.2.8 **Crash guard on vendor drivers:** Because a vendor's `.ds` driver runs inside the application process and can crash the application while documents are open, the caller records a persistent in-flight marker before loading the DSM or opening a vendor driver and clears it once the driver and DSM close cleanly. If the application crashed while a driver (or DSM enumeration) was active, subsequent runs do not load that driver (or re-run TWAIN enumeration) automatically without first telling the user why and asking for explicit confirmation.

2.3 All other crates in `storytold/craft-libs` and all Craft applications (`storytold/pdfcraft` and sibling apps) keep `[lints] workspace = true` with `unsafe_code = "forbid"`.

2.4 Verification requirements for the implementation PR:

- 2.4.1 Unit tests verify TWAIN `#[repr(C, packed(2))]` struct sizes against the TWAIN 2.4 ABI for the target architecture, DPI bounds validation, and safe DIB-to-BMP validation (truncated headers, incomplete pixel data, and non-square DPI handling).
- 2.4.2 A Windows smoke test verifies that device discovery returns `Ok` or a typed `Err` without panicking on CI runners where `TWAINDSM.dll` or hardware may be absent.
- 2.4.3 Physical Windows hardware verification (enumerate, open, scan, cancel, and clean recovery on a subsequent scan) is recorded on the implementation PR before merge.
- 2.4.4 Automated validation includes a test with a synthetic pre-seeded stale crash-guard marker on disk (without requiring a real driver crash) verifying that startup and background discovery do not load the TWAIN DSM, that retrying requires explicit user confirmation with an explanation of why, and that the marker clears after a clean cancel or close.

## 3. What this asks of each repository

3.1 Craft applications that do not acquire pages from Windows TWAIN scanners ask for nothing and keep their existing rules unchanged.

3.2 `storytold/craft-libs` adds the bounded Windows TWAIN 2.x backend in a separate pull request after this RFC merges and names the module in `## This repository` of its `AGENTS.md`.

3.3 `storytold/pdfcraft` (and any other Craft application that offers scanner acquisition) consumes the merged `storytold/craft-libs` revision through a normal pin update while keeping `unsafe_code = "forbid"` across the entire application workspace.

## 4. Not in this RFC

4.1 `unsafe` for any other Windows subsystem (such as WinRT, WIA COM, printing, clipboard formats, or file access), each of which requires its own RFC or an allowlisted safe crate.

4.2 Bundling or redistributing `TWAINDSM.dll` binaries in any Craft repository or installer.

4.3 Starting PowerShell or any other script host to invoke TWAIN or WIA; [RFC-0102](0102-no-script-hosts.md) remains unchanged.

4.4 Non-Windows scanner protocols (Linux SANE, network eSCL), which already operate without `unsafe`.

## 5. Alternatives considered

5.1 Rely only on WIA and eSCL on Windows. This fails on network and enterprise multifunction scanners that expose only a 64-bit or 32-bit TWAIN driver on Windows (for example Kyocera ECOSYS devices with SNMPv3 enabled, or Brother models that ship a 32-bit TWAIN driver).

5.2 Call `TWAINDSM.dll` through PowerShell and inline C# (`Add-Type` P/Invoke). While this avoids `unsafe` in Rust, it violates [RFC-0102](0102-no-script-hosts.md), triggers antivirus and EDR detections, fails under AppLocker or Constrained Language Mode, and adds cold-start compiler latency.

5.3 Depend on an existing crates.io TWAIN wrapper crate. The only published crate (`twain` 0.1.0, 2021) is unmaintained. If a well-maintained, allowlisted safe Rust TWAIN 2.x crate becomes available later, the bounded module authorized in §2.1 can be replaced by it without changing the public `craft-libs` API.

5.4 Keep the TWAIN crate inside `storytold/pdfcraft` directly (as in `storytold/pdfcraft#8173`). This departs from `AGENTS.md` rule 9 (reusable protocols live in `craft-libs`) and would require duplicating scanner support in other Craft apps.

## 6. References

- `AGENTS.md` rules 2, 9, 10, 13, 20, and 26.
- `storytold/craft-libs` `AGENTS.md` (`crates/font-os-windows` precedent).
- [RFC-0102: No script hosts, nothing encoded, and only named programs elevate](0102-no-script-hosts.md).
- `storytold/craft-contrib#125` (Windows clipboard `unsafe` module RFC).
- `storytold/craft-contrib#139` (RFC-0139: ASIO driver loading and crash-guard rules).
- `storytold/pdfcraft#7366` and `storytold/pdfcraft#8173` (64-bit Windows TWAIN 2.x scanner support).
- `storytold/craft-libs#7757` (shared scanner acquisition library).
- TWAIN 2.4 Specification (TWAIN Working Group).
