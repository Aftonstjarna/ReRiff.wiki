> [Research notes](Research) · Research
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# Tier 2 — Matching assembly (assembly reference evidence)

> **Provenance:** This note documents **RiffRacer** recovery (`Aftonstjarna/RiffRacer`, branch `decomp`, `/var/home/afton/.dev/RiffRacer`). `Decomp/…`, `verification/…`, `analysis/…` paths are in the **RiffRacer** checkout unless explicitly marked ReRiff; `ReRiff` references are `Aftonstjarna/ReRiff` `reriff/main`. Published to ReRiff wiki Research per project policy; **submission records provenance only; grants no byte/source credit.** Original `Game.exe` evidence from preserved originals.


> Primary evidence (read/verified, not a web snippet): reassembled assembly
> source; strict byte comparison against original `.text`/`.rdata`;
> `verification/coverage.json` (legacy accepted fragment ledger);
> `rr::matching::coverageForSpans` + `recoveredCoverage` in `Decomp/coverage.hpp`;
> `rr::matching::compare` in `Decomp/matching.hpp`; `Decomp/native_blocks.hpp`
> (`nativeBlocks()` + `exe-entry`); `Decomp/native/*.S`; `Decomp/native/STARTUP.md`;
> `Decomp/recovered/test_fs_frame.S`, `test_fs_runtime.cpp`, `test_runtime.S`
> (test support, **no recovery credit**); original supported `Game.exe`.
> Original hash **SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`**,
> **8,635,392 bytes**, x86 PE32, image base `0x400000`, `.text` RVA `0x1000`,
> `.text` raw size **5,421,056** (virtual 5,420,831; raw used; includes padding).
> Reference `/var/home/afton/.dev/RiffRacerOriginals/351991/1687655/Game.exe`; depot
> `/var/home/afton/Applications/SteamDepotDownloader/depots/351991/1687655/`
> (app 351990 depot 351991 build 1687655); `ReRiff packaging/vanilla-reference.json`.
> Original VA = RVA + `0x400000`. Original native symbol names unresolved (no `Game.pdb`).

> **Reference vault moved (2026-12-01):** the preserved originals now live at
> `/var/home/afton/.dev/RiffRacerOriginals`; the old
> `/var/home/afton/.dev/RiffRacerOriginals` path no longer exists.

## Tier definition

**Matching assembly / assembly reference evidence.** Assembly source (reviewed
transcription and/or mechanical extraction) that, when assembled, reproduces the
original byte span exactly. This is **byte-identical reassembly**, **not**
compiler-built high-level source reconstruction. The project explicitly says:
**"Assembly transcription, semantic review and high-level source recovery
[are] distinct"; "Matching assembly is a separate reference tier. Distinguish
instruction transcription from assembly with reviewed semantic evidence. Dense
labels, renaming symbols or successful reassembly do not themselves demonstrate
source recovery."** Original code/data bytes are **not** inserted as blobs;
no `masked_bytes`; no relocation masking; no padding trimming; **no original
instruction bytes embedded as data**; **"Copied instruction bytes, embedded
original code blobs and unreviewed decompiler output do not earn source-recovery
credit."** `matching::compare` on a reassembled span can show `byte_equal=true`
but sets `source_rebuild_verified=false`, note *"Binary equality alone does not
prove reconstruction from source."*; and `coverageForSpans` emits
`whole_executable_compared=false`, `source_rebuild_verified=false`, `masked_bytes=0`,
note *"Registered source-built fragment coverage only; not a complete EXE rebuild."*
**`source_rebuild_verified=false`** for this tier. **"Stricter assembly
qualification remains pending"; "assembly evidence itself adds no certified
high-level-source credit or behavioral claim."** **Not Tier 1; not added to Tier 1;
not overall recovery/port completion; no behavioral-completion percentage.**

## Byte progress (this tier only; not additive with Tier 1/3)

Ledger `verification/coverage.json`. `coverageForSpans` sorts spans, rejects
overlapping ranges & duplicate names, requires non-empty spans in-bounds, credits
whole matching spans only, `verified = size if byte_equal`, `remaining = size - verified`,
`verified_percent = 100*verified/original_size`, `masked_bytes=0`,
`all_registered_blocks_match = exactCount==spans.size()`. Re-scanned here
independently against original section table; totals match ledger
`verified_bytes=179851`, `remaining_bytes=8455541`, `verified_percent=2.082719580072335`,
`registered_blocks=812`, `exact_blocks=812`, `all_registered_blocks_match=true`,
`masked_bytes=0`, `original_size=8635392`, `original_sha256=2d1af8a0…87a58e2`.
`.text` portion recomputed: **179,823** + **28** outside `.text`. (Root `README.md`
rounds `.text` to **3.31712%**; exact `100*179823/5421056=3.3171212398469967`.)
**`.text` denominator = raw 5,421,056, includes padding; not a proven instruction-only total.**

| Tier | Spans | Credited bytes | Whole-file fraction | Whole-file % | `.text` bytes | `.text` fraction | `.text` % |
|---|---:|---:|---:|---:|---:|---:|---:|
| **2. Matching assembly** (legacy ledger) | **812** matching spans; `all_registered_blocks_match=true`; `masked_bytes=0`; `source_rebuild_verified=false` | **179,851** | **179,851 / 8,635,392 = 0.02082719580072335** | **2.082719580072335%** | **179,823** in `.text` (+ **28** in `.rdata` `crt-scope`) | **179,823 / 5,421,056 = 0.03317121239846997** | **3.3171212398469967%** |

README rounds 2.08272% / 3.31712%. **28 bytes outside `.text` are exception
metadata in `.rdata`** (`crt-scope`, file offset 7983552, size 28; `.rdata` raw
@5422080 size 2574848; not `.text`). Padding counted. **Non-overlapping**;
`coverageForSpans` rejects overlap. **Tier-1 certified ranges overlap existing
assembly evidence; the two rows must not be added together.** "Registered
source-built fragment coverage only; not a complete EXE rebuild."

## What's in the 812 spans (not all are whole functions)

`nativeBlocks()` (811) + `exe-entry` (1) = **812**. `name`, `rva`, `size`;
`available` (missing/shortened/mismatching spans earn no credit);
`byte_equal`; `reference_sha256`; `candidate_sha256`. Blocks = named functions,
but also **code padding**, **CRT scope data**, etc.; **not every byte is inside a
function; not every span is a whole function; original symbol names not implied.**
Examples (registered names; **not exhaustive**; full list `verification/coverage.json`
+ `Decomp/native_blocks.hpp`; per-block semantic notes in `Decomp/native/STARTUP.md`
and `Decomp/native/*.md`, `Decomp/RERIFF-EVIDENCE.md`):

- **PE entry** `exe-entry`, RVA `0x4FD6D0`, **6 bytes**, `jmp [0x92D690]` →
  `mscoree!_CorExeMain`, source `Decomp/native/exe-entry.S`; `test-entry`
  `make -C Decomp test-entry GAME=...`; hash-gated; `objcopy` extracts instruction;
  **no original code bytes inserted; verifies only the PE entry instruction, not
  CRT startup, CLR behavior, a native body, or whole-EXE equivalence.**
- **CRT startup recovery** (`Decomp/native/STARTUP.md`): CRT entry wrapper,
  security-cookie initializer, common startup body, local exception filter/handler,
  SEH frame helpers, scope table, game application entry, startup object helpers,
  message pump, worker lifecycle, request handoff, dispatcher, cleanup, display
  requests, window handling, cookie verification. **"All 30,382 code/padding bytes
  and 140 data bytes rebuild from assembly source and match exactly"** in
  `development`; `masked_bytes=0`; no original blobs; `crt-scope` `.rdata`;
  normal-path FS:[0] support `test_install_fs`/`test_get_fs_head`
  (`Decomp/recovered/test_fs_*`, `test_runtime.S`; no recovery credit; **not**
  Windows exception dispatch/unwinding; no `mscoree`/CLR startup reconstruction;
  no CRT/SEH behavior beyond spans). Total `30,382 + 140 = 30,522`.
- **Five UTF-16 string helpers** (+338 mechanically transcribed reference
  assembly; boundaries/deps from original instructions + targeted Ghidra; no
  masking; **assembly evidence only, no high-level credit**): move construction,
  storage transfer, destruction, terminated-pointer assignment, length/terminator
  update; storage helper `0x44F890` **empties source after transferring ownership**
  (corrects earlier copy-helper description). The **length setter `0x44FAB0`
  `wide-set-length`** also has separate **Tier-1** C++ certification
  (`Decomp/recovered/msvc/wide_length.cpp`, `msvc-wide-length-v1`, +37 bytes);
  the **other four remain reference-only**; **not added to Tier 1**. (Tier-1
  `narrow-*` strings are separate recovered native spans.)
- Other reviewed native blocks (strings, buffer alloc, resource cleanup,
  window-frame, shader mgmt, collision, script VM, audio, worker/resource,
  UI/sprite, archive, PE helpers, etc.); `Decomp/draft_assembly.cpp` symbolic
  drafter `test-draft` `reriff-match` … **"never grants coverage credit to
  unreviewed output"; raw extracted bytes are not reconstruction evidence.**

## Original evidence & Unresolved

**Original evidence:** original bytes at `file_offset`; section table;
`nativeBlocks()`; `*.S` source; `GNU as --32` + `objcopy`; `reriff-match`
`coverage`/`native-check`/`compare`; `test-entry`; `test-fs`; `STARTUP.md`.
**Unresolved / limits:** original symbol names; semantic review status per block
("current ledger does not enforce the newer provenance classifications"; stricter
assembly qualification pending); external relocations/imports & separate qualified
recipe; normal-path FS only, no Windows SEH dispatch; CRT startup/CLR not
reconstructed as source; `crt-scope` semantics beyond exception metadata;
padding/data spans not functions; `.text` raw vs virtual; **no source rebuild;
`source_rebuild_verified=false`; `whole_executable_compared=false`; no matching
whole EXE; no Tier-1 credit; no behavioral claim; not port completion.** No claim
this list names what every span does; see per-block evidence.

## Reproduction

```sh
distrobox enter development -- make -C "$PWD/Decomp" \
  OUT=../build/decomp-container GAME="/path/to/unmodified/Game.exe" coverage test-draft -j2
# outputs build/decomp-container/coverage.json (812 blocks; verified_bytes; no masking; no overlap)
make -C Decomp test-entry GAME="/path/to/unmodified/Game.exe"
make -C Decomp/recovered test-fs ...   # normal-path FS support only
build/decomp/reriff-match compare ORIGINAL OUTPUT out.json
```

**See also:** [Research notes](Research);
Tier 1 page [Research-tier1-compiler-built-matching-source](Research-tier1-compiler-built-matching-source);
Tier 3 page [Research-tier3-behavior-validated-source](Research-tier3-behavior-validated-source).
