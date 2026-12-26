# Release 0.4.0

The 26 December 2026 build is 21,872 bytes. The 8086 instruction audit passed.
Static data, 48 KiB of heap and 4 KiB of stack use 61,424 of 65,520 near bytes
before arguments and environment. The executable SHA-256 is
`8fb550bcaccce55d8f350571f743885ff700a569c8cb29065cc63e4f387f72dc`.

The host suite, ASan/UBSan and native file and UI tests under elksemu passed.
The 80×25 screen test checks the ten highlighted letters and compares incremental
navigation with a full refresh. Tests also cover literal digits in prompts,
split escape sequences, cancellation and terminal restoration.

In an ELKS 0.9.2 QEMU snapshot, EPT upgraded the 8088retro 0.3.1 package
(executable 0.3.0) to the staged 0.4.0 package. The binary checksum and
`man cmdr` output matched expectations. A separate clean install passed.
QEMU monitor key injection and VGA text memory reads confirmed that F1–F10
reached their commands, 1 and H opened Help, S opened the shell and all ten
shortcut initials had reverse video. F4 was checked using its directory
rejection and destructive prompts were cancelled. The host keyboard mapping
in a graphical QEMU window still needs independent confirmation.

The staged 0.4.0 binary ran on a physical PPC 512 over Telnet. Both panels
listed more than 200 entries in /bin. The output highlighted H P V E C M N D S Q.
H, N and S, number commands, Escape cancellation, viewing, copying, overwrite
refusal, moving, creating and deleting a directory, shell return and bracketed
paste suppression passed. Quit and Ctrl-C restored the original stty settings.

One fragmented Linux-style F1 sequence was missed on the first Telnet run.
All four F1 forms passed with TCP_NODELAY on the client and 25 ms between
writes. A size probe timed out and left the default 80×25 display until R was
pressed. Refresh then negotiated 120×40 and 100×30. The tests cover remote
input on the PPC. Physical keyboard confirmation below refers to beta2.

# Development beta 0.4.0-beta3: redraw performance

The user confirmed the beta2 console function-key fix, then reported slow
scrolling. Inspection found that every navigation key formatted and repainted
both complete panes. Beta3 caches only previous selection/viewport positions:
within-page movement repaints the old/new selected rows and counter; scrolling
repaints the affected pane; Tab updates active paths and selection highlights.
The bottom key legend is still emitted at the end of each frame. Full repaints
remain for directory changes, dialogs, file operations and resizing. No
screen-sized heap allocation is added. `CatchISig|FullBuffer` enables the TUI
library's buffered output, and refresh preserves the viewport.

Host, ASan/UBSan and native-emulator tests pass. New tests replay the ANSI output
and compare incremental text/attributes with an explicit full refresh after
arrows, Home/End, Page Up/Down and Tab. Within-page output is bounded below 600
bytes in the regression test. Existing file-operation and terminal-restoration
coverage remains passing. Native instruction and memory audits pass: 61,440 of
65,520 near bytes before argv/environment, 32 bytes more than beta2.

Native executable SHA-256:
`5ac3ad055161ef2317cc33b5301270bc61680ef598bf324861cc5945ad7a75b2`.

## PPC Telnet comparison — 25 November 2026

Same physical PPC, `/bin` and `/lib`, 80x25 UI; timings run from sending a key
until the frame's final output arrives. This includes network/terminal costs and
is not a direct measurement of the physical LCD or keyboard path.

| Action | Beta2 average | Beta3 average | Output bytes, before → after |
| --- | ---: | ---: | ---: |
| Within-page down arrow (8 samples) | 1.894 s | 0.202 s | 3,005 → 257 |
| Edge scrolling (5 samples) | 1.902 s | 0.650 s | 3,005 → 1,063 |
| Page Down (1 sample) | 1.890 s | 0.659 s | 3,005 → 1,063 |
| Tab (1 sample) | 1.866 s | 0.220 s | 3,005 → 313 |

The complete beta3 PPC Telnet regression also passed: both panels enumerate all
210 current `/bin` entries; fragmented function keys, number commands, bare
Escape, 120x40/100x30 sizing, viewing/pagination, copy/move/mkdir/delete,
overwrite refusal, shell return and paste suppression work. Quit and Ctrl-C
restore identical terminal settings. FTP read-back verified the executable,
copied/moved fixture contents and cleanup. The stable executable, beta2 binary
and EPT installation registry remain byte-identical to their pre-test copies.

The separate performance build is `/root/cmdr0425/cmdr-spd`. Local-console
responsiveness comparison is pending. The beta2 `cmdr-fix` binary and stable
0.3.0 installation are preserved. This change does not eliminate filesystem
scan costs when opening directories or refreshing their contents.

# Development beta 0.4.0-beta2: console function keys

On 25 November 2026, the user tested beta1 on the physical PPC console and
reported that every requested check passed except the function keys. Their
photo confirms the beta1 80x25 display, 209 `/bin` entries and visible command
rows. This is user-reported physical-keyboard evidence, distinct from the
scripted Telnet tests below.

The ELKS scancode keyboard driver emits ESC a..j for F1..F10; the polling ANSI
console uses ESC [ a..j. The imported decoder treated ESC + lowercase letter
as Alt-letter input. Beta2 maps these sequences to function keys only when
`iselksconsole` is true, leaving remote Alt-letter input unchanged.

- Host file/UI tests: PASS.
- Native 8086 build and instruction/memory audits: PASS.
- Native file/UI tests under isolated elksemu: PASS.
- All ten console function-key encodings, both forms, and unchanged remote
  behavior checked explicitly: PASS (console detection flag set in test harness).

Beta2 native executable SHA-256:
`a96767ac3ab8b75090b2958fea31e59c8fc9b48cc8b258c09573580ee603413c`.
Near-memory budget remains 61,408/65,520 bytes before arguments/environment.
The user subsequently confirmed that physical PPC function keys work in beta2.
The separately staged test executable is `/root/cmdr0425/cmdr-fix`; the beta1 and
stable installations are retained.

# Development beta 0.4.0-beta1

The beta directly compiles the ELKS TUI import from upstream
`a450d52405b8451fecd2959b769b08462104b398`. The native toolchain remains IA16 GCC
6.3.0 with the previously validated ELKS/libc build at
`df2a61c5d72415ff4825aab33be427de9306c230`; no libc upgrade is required.

- Host file-operation, allocation-failure and PTY UI tests: PASS.
- AddressSanitizer/UndefinedBehaviorSanitizer versions of the host tests: PASS.
- Native 8086 build, instruction audit and near-memory audit: PASS.
- Native file-operation and PTY UI tests under isolated elksemu: PASS.
- Both-panel 600-file coverage and operations beyond entry 128: PASS.
- SS3, VT, CSI and Linux-console function-key sequences delivered in separate
  writes with 25 ms gaps; bare Escape cancellation: PASS.
- Number commands, literal digits in filename prompts, bracketed-paste
  suppression, exit and terminal restoration: PASS.
- 120x40 layout, resize/refresh to 100x30, ANSI DSR size detection, no-response
  fallback and preservation of a typed key during probing: PASS.
- Oversized and malformed DSR parameters fall back safely: PASS.
- External shell and reinitialization: host PASS; this emulator fixture does
  not contain an ELKS `/bin/sh`, so it does not cover native shell return.
- Original imported-file hashes and applying the saved upstream diff back onto
  the pristine import: PASS. Installed names remain 8.3-compatible.

Native executable SHA-256:
`eec61d2f3e9bc32bfabc9dbf3aa56d9044ec14347786790dc59eae0c269e556d`.
The audit reports 61,408 bytes of static data + 48 KiB heap + 4 KiB stack before
arguments/environment, leaving 4,112 bytes in the 65,520-byte data segment.

## Physical PPC Telnet validation — 25 November 2026

The unchanged beta executable above was staged at `/root/cmdr0425/cmdr` on the
physical Amstrad PPC 512 running ELKS 0.9.2. FTP read-back matched its SHA-256
before and after testing. The stable `/bin/cmdr` remains 0.3.0.

- 80x25 startup with no DSR response, all 209 `/bin` entries in both panels,
  End/Tab/refresh and selection retention: PASS.
- Fragmented SS3, VT, Linux-console and CSI function-key sequences delivered
  over Telnet; number-key help/path commands and bare Escape cancellation: PASS.
- ANSI DSR response expands the UI to 120x40; refresh changes it to 100x30: PASS.
- Number-key text viewing and pagination, copy cancellation, confirmed copy,
  overwrite refusal, move, mkdir with a numeric name, enter/parent navigation,
  delete cancellation and confirmed empty-directory deletion: PASS.
- Both copied/moved destination contents read back by FTP and matched the
  original fixture exactly; source and temporary directory removed: PASS.
- Number-key external shell and return to the sized UI: PASS.
- Bracketed paste ignored without executing its embedded panel commands: PASS.
- Normal exit returned zero; both quit and Ctrl-C restored identical `stty`
  settings: PASS.
- Stable executable, EPT registry/configuration, inittab and console launcher
  remained byte-identical to their pre-test copies.

The dimensions and escape sequences were supplied by a scripted Telnet client
connected to the physical PPC. This tests the actual native executable and
network terminal path, not physical keyboard events or an interactive terminal
emulator's key mapping. **The user subsequently confirmed all requested local-console checks except
function keys on beta1. HP tests remain pending.** The
exact macOS/QEMU function-key failure reported in the discussion has not been
reproduced or verified fixed on that setup.

Before promotion, check 80x25 local-console startup and physical keys on the
PPC/HP, plus the reported macOS/QEMU setup. The isolated beta remains available
at `/root/cmdr0425/cmdr`; its files are not registered as an EPT upgrade.

The stable GitHub/EPT release remains 0.3.0. CP437/Unicode rendering and external
image viewers are deferred. The earlier large-directory PPC performance limit
below has not been resolved by this terminal integration.

# Release 0.3.0

Rebuilt from the merged changes with the final 0.3.0 version string on
21 November 2026. Host tests, native file/UI tests under isolated elksemu,
8086 ISA audit and near-memory audit passed. Staged installed files were packed
into the release ZIP and verified against the native build. The final near-memory
budget is 60,784 bytes before argv/environment.

Release executable SHA-256:
`c9c7d25c2bca8acebf4eccbbe8a9a5f0dad44c4b1a987066b6e7db8e5b355496`.

## EPT upgrade on the physical PPC 512

The final release was published in the stable catalogue at
<http://ept.8088retro.com/> on 21 November 2026. Public HTTP verification passed
for ten endpoints, including exact bytes, Content-Length and no redirects or
content compression.

With that repository selected, `ept update` followed by `ept install cmdr`
upgraded the physical Amstrad PPC 512 running ELKS 0.9.2 from 0.2.0 to 0.3.0.

- EPT exited successfully; all three installed files matched the release hashes
  and expected modes (755 for the executable, 644 for documentation).
- `cmdr --version` reported 0.3.0, and EPT registered all three stable-package
  files at 0.3.0. Other package records and the EPT executable were unchanged.
- The installed `/bin/cmdr` opened over Telnet with all 206 `/bin` entries in
  each panel. End, panel switching and refresh retained the final selections.
- Help and return passed. Normal quit returned status 0; both quit and Ctrl-C
  restored the original terminal settings.
- Original EPT configuration and cached catalogues were restored afterward;
  cmdr 0.3.0 remains installed and registered.

The broader development-build hardware results and unresolved large-directory
performance limitation follow.

# Development validation: 0.3.0-dev

Validated on 21 November 2026 with the same upstream ELKS/IA16 environment
recorded for 0.2.0 below.

- Host file-operation and real-PTY tests: PASS.
- AddressSanitizer and UndefinedBehaviorSanitizer runs of the same tests: PASS.
- Native 8086 build, instruction audit and near-memory audit: PASS.
- Native file-operation and real-PTY tests under isolated elksemu: PASS.
- 600 files plus `..`, complete sorted enumeration and 20 reloads: PASS.
- End/refresh/copy beyond entry 128 without a controlling terminal: PASS.
- Injected allocation failures in array and filename allocation: incomplete
  listing reported, refresh recovers, and storage can be freed safely.
- Existing copy/move/delete safety and terminal-restoration checks: PASS.

The native build uses a 48 KiB heap and 4 KiB stack; the audited static+heap+stack
budget is 60,800 bytes before arguments/environment, below the 65,520-byte
segment budget with a further 1 KiB reserve. Capacity is memory-dependent,
not unlimited. Name/path limits remain unchanged.

`fm` was used as a reference for dynamically allocated listings and working
with inherited terminal descriptors. cmdr keeps its own UI and file operations.
The native allocator is unchanged. Array growth allocates the replacement before
freeing the old array, so allocation failure leaves the collected entries valid.

The test-only elksemu preparation now also fixes two guest-memory overruns:
`fd_set` is 32 bits in ELKS, and Linux `d_reclen` is not a filename length.
Directory conversion copies at most ELKS MAXNAMLEN (26) bytes and terminates the
name. These changes affect the isolated host emulator, not the PPC kernel or
application. The earlier LP64 timeval conversion fix is retained.

## Physical PPC 512 / ELKS 0.9.2

The development executable SHA-256 is
`f7f6c62c372c6ff231e2a6b632bd5cabff5269df1b7b87df74a4f6a3c47008ef`.
Its FTP transfer was verified byte-for-byte before testing.

- Telnet startup with inherited terminal descriptors: PASS.
- Both panels showing all 206 `/bin` entries; End reaches entry 206 and refresh
  retains selection with no incomplete-list warning: PASS.
- Temporary-file viewing, copy cancellation, confirmed copy, overwrite refusal,
  move, mkdir, enter/parent navigation and empty-directory deletion: PASS.
- Destination contents after copy and move verified byte-for-byte by FTP; source
  removed after move, and the temporary directory removed: PASS.
- Help, external shell and return to cmdr: PASS.
- Normal quit returns status 0; `stty` output identical before/after: PASS.
- Ctrl-C exits and restores the same terminal settings: PASS.

A larger hardware fixture was attempted. Extracting 1,200 test files made remote
services slow to respond; the test's `tar` process was stopped. The resulting
590/443-file directories did not reach the first cmdr screen within 120 seconds.
The cause of that delay is not isolated. These are **not** claimed as passing
large-directory hardware tests; 600-entry coverage above is host/emulator only.
A subsequent small-directory Telnet run and the 206-entry tests passed.

At the time of this development test, the stable EPT package remained 0.2.0.
The development binary was staged at `/root/cmdnew21/cmdr` without changing
`/bin/cmdr` or the EPT registry. The final 0.3.0 upgrade is recorded above.

The same development binary also passed physical-console startup with all 206
`/bin` entries and SIGTERM cleanup. The original console launcher and inittab
were verified restored/unchanged after capture. [Console screenshot](images/ppc-dynamic.png).

Upstream `fm` was also captured from the physical console for comparison:
[fm screenshot](images/ppc-fm.png). Both PNGs render actual B8000 video memory
using the previously captured PPC BIOS font; the 200 scanlines are doubled
vertically. Raw character/attribute data is retained alongside each PNG.
They are not terminal mockups.

# Validation for 0.2.0

Validated on 21 November 2026 against upstream ELKS
`df2a61c5d72415ff4825aab33be427de9306c230`, with the matching freshly built libc
and IA16 GCC 6.3.0. The build explicitly targets i8086.

- Host tests: PASS.
- Native 16-bit executable build and instruction/near-memory audit: PASS.
- Native tests under elksemu: PASS.
- Staged install and 8.3 destination path checks: PASS.
- Patched upstream `./buildext.sh cmdr scrcap` from fresh public clones: PASS.
- Upstream ExtApplications install selection: PASS.
- EPT recipe build commands and declared source-file checks: PASS.

Direct builds, external builds and the staged executables had identical SHA-256
checksums. The published ZIPs contain the tested executable, license and usage guide.
The original EPT Docker/server publishing cycle was not run; inclusion on that
server is pending. Independent 8088retro publication and PPC installation are
recorded below.

The emulator test copy uses the isolated LP64 `select` timeval fix supplied by
`tests/prepare_emulator.py` in Cmdr. This changes the host test harness, not the
ELKS application or target kernel. Tests run against temporary files and synthetic
framebuffers; they do not access a palmtop or its batteries.

Cmdr tests cover binary copy, overwrite/self-copy refusal, cancellation, move,
symlink/device handling, empty-only directory deletion, directory limits, key
mappings, interactive navigation/viewing, confirmation, and terminal restoration.
Host fault injection covers short writes, disk-full rollback and failed source
removal after a move copy.

The predecessor ELX Commander was exercised on HP 200LX hardware. On
21 November 2026, the standalone 0.2.0 release binary was also exercised on a
physical Amstrad PPC 512 running ELKS 0.9.2: startup, `/etc`, `/bin` and `/lib`
listings, the 128-entry warning, and SIGTERM console cleanup. The binary transfer
was verified byte-for-byte; the original console launcher was restored afterward.
[Hardware screenshots and reproducible capture details](images/README.md) are
included. This limited smoke test does not cover physical-keyboard interaction,
copy/move/delete on the PPC, or retesting the standalone binary on the HP.

## EPT publication and physical PPC installation — 21 November 2026

- cmdr 0.2.0 was published in the stable catalogue at
  <http://ept.8088retro.com/index>, using the unmodified release ZIP.
- The public index, package files and source archive returned exact expected
  bytes with Content-Length, no redirects and no content compression.
- On a physical Amstrad PPC 512 running ELKS 0.9.2, `ept install cmdr` downloaded
  the package from that public repository and exited successfully.
- `/bin/cmdr`, `/lib/cmdr/copying` and `/lib/cmdr/usage.txt` were read back and
  matched the package SHA-256 hashes. Modes were 755, 644 and 644 respectively.
- EPT registered cmdr 0.2.0 while preserving unrelated installed-package records.
- `cmdr --version` passed over Telnet. Full-screen startup in that Telnet session
  failed with "Cmdr: needs an 80x25 text terminal: No such device"; interactive
  Telnet operation is not validated.
- The EPT-installed `/bin/cmdr` also started on the physical console. A concurrent
  scrcap test wrote to the same display, so this run is not presented as a clean
  screenshot. Earlier physical-console captures use this identical binary.
- The original `/etc/ept.cfg` and cached catalogues were restored afterward;
  the installed cmdr files and its EPT registration were retained.

This installation check supplements the earlier physical-console screenshots.
It does not claim a new copy/move/delete regression test on hardware.
