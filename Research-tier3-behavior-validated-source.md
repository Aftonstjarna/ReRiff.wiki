> [Research notes](Research) · Research
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# Tier 3 — Behavior-validated source (not byte-identical)

> **Provenance:** This note documents **RiffRacer** recovery (`Aftonstjarna/RiffRacer`, branch `decomp`, `/var/home/afton/.dev/RiffRacer`). `Decomp/…`, `verification/…`, `analysis/…` paths are in the **RiffRacer** checkout unless explicitly marked ReRiff; `ReRiff` references are `Aftonstjarna/ReRiff` `reriff/main`. Published to ReRiff wiki Research per project policy; **submission records provenance only; grants no byte/source credit.** Original `Game.exe` evidence from preserved originals.


> Primary evidence (read/verified, not a web snippet): recovered **original IL**
> (CLR metadata, 5,720 bodies preserved byte-exactly; not source reconstruction);
> original native disassembly/Ghidra; recovered **unmatched** C++; **sampled
> differential behavior tests vs original / byte-checked original assembly**
> (recorded inputs/outputs/side effects; tolerances; untested paths);
> original-behavior + native-compiler (MSVC2013/GCC) compatibility reruns;
> `Decomp/recovered/render_helpers.cpp`, `render_helpers.hpp`,
> `test_render_helpers.cpp`; `Decomp/recovered/validation.json`; `Decomp/recovered/README.md`;
> `Decomp/recovered/managed/`, `Decomp/recovered/batches/`,
> `Decomp/recovered/flac-pcm/`, `Decomp/recovered/rhythm`, `sbic`, `volume`,
> `volume-bars`, `degara`, `feature-matrix`, `native/`, `Decomp/native/FLAC-ANALYSIS-RATE.md`;
> `Decomp/matching.hpp` `baseline`; `Decomp/recovered/msvc/comparison.json`
> historical; `Decomp/RERIFF-EVIDENCE.md` (leads); original supported `Game.exe`
> SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`,
> 8,635,392 bytes; `Decomp/README.md`; root `README.md`; `AGENTS.md`.
> No byte-identity claim. `matching::compare` on these would report differences
> (e.g. GCC `native-check` rejects `matrix`/`binding`/`shader` wrong size, exit 2,
> writes no comparison JSON); no matching credit.

## Tier definition

**Behavior-validated source.** Readable, buildable C/C++ (substantive new
implementation C++/C/Rust; Python only simple tools) recovered from original
evidence and **validated against original behavior on representative cases**, with
**documented original reference, inputs, outputs, side effects, tested cases,
known differences and untested paths**. **Not byte-identical**; **different
machine code**; **no padding/relocation matching;** **`source_rebuild_verified=false`;
no matching-source credit.** "A passing sample is not proof of all-input
equivalence or binary identity." **"Useful recovery may compile differently."**
Kept **separate** from Tier 1 (compiler-built matching source) and Tier 2
(matching assembly). **Intentional mods/native-port changes belong to ReRiff,
not faithful recovery; not counted.** Original reconstruction vs native Linux
port kept distinct; **numerical parity on sampled inputs does not establish
matching decompilation.** **A systematic count of behavior-validated source has
not been established; no byte totals; no whole-file/`.text` fraction or
percentage for this tier; no behavioral-completion percentage without a defined
audited denominator.**

## Byte progress (this tier only)

| Tier | Spans | Credited bytes | Whole-file fraction | Whole-file % | `.text` bytes | `.text` fraction | `.text` % |
|---|---:|---:|---:|---:|---:|---:|---:|
| **3. Behavior-validated source** (unmatched) | n/a | **0 matching bytes added** | **not byte-identical; no fraction** | **n/a** | **n/a** | **n/a** | **n/a** |

**No matching totals; not additive with Tier 1 (5,374) or Tier 2 (179,851);
not overall recovery/port completion.** `README.md`: *"A systematic count of
behavior-validated source and working port features has not yet been
established; no overall port-completion percentage is claimed."*

## What it includes (examples, not exhaustive; no byte credit)

- **Three readable render-helper reconstructions** (`Decomp/recovered/README.md`,
  `render_helpers.cpp/.hpp`; **unmatched high-level source**, GCC i386 `thiscall`
  adapter; `-O0`, scalar SSE2, no fast math; Linux freestanding harness; not
  drop-in patch / not 64-bit portable; fixed vtable `0x9fe7e0` test-only not
  dereferenced; original member names unresolved):
  - **`elMatrix.scaleBy`, MethodDef `0x06001651`, original VA `0x458810..0x4588A2`,
    146 ref bytes.** Multiplies f0–2 X, f3–5 Y, f6–8 Z; translation 9–11
    unchanged. GCC C++ **148** bytes; `native-check` rejects wrong size.
    **5,896 matrix cases** (225 edges + 512 random ×4 rounding ×2 FTZ; all output
    bits + untouched translation + complete `MXCSR`; masked FP; DAZ off;
    unmasked traps untested). **Known `-O2` difference:** input `0x7fc12345` &
    factor `0xffc54321` retain input NaN payload orig, GCC retains factor at
    indices 2,5,8 (commuted multiply); GCC `-O0` passes recorded sample; not
    generalized; oracle not weakened. **Tier-1 separate certified MSVC variant
    exists** (`matrix.cpp`, `ui-matrix-scale`, 146, Tier 1); this GCC variant
    itself unmatched. **scalar SSE order affects exceptional values.**
  - **`wsShader` base initializer, original VA `0x5421B0..0x542222`, 114 ref
    bytes.** vtable `0x9fe7e0`; clear 0x0C..0x38,0x44,0x50,0x54; gaps untouched.
    GCC C++ **103**; rejected wrong size. **1,024 initializers** random preexisting
    bytes, complete output + returned pointer + untouched gaps. **Tier-1 separate
    certified MSVC `shader.cpp`** (`shader-base-ctor`,114,Tier 1); GCC variant
    unmatched. (No `matching::compare` JSON written on rejection.)
  - **Shader binding callbacks, original VA `0x52F5B0..0x52F5F3`, 67 ref bytes.**
    280 cols × 6 tables stride `0x460` base `+0xE1C`; non-null → vtable slot 4
    (`+0x10`, ECX=this); no clear/dedupe; callbacks can mutate future entries;
    callback target unknown; error/unwind unresolved; original name "cleanup"
    not proof slot4 frees. GCC C++ **102**; rejected wrong size. **5 scenarios**:
    empty, sparse, full, aliased, mutating-future; call order/count/identity +
    complete storage + untouched prefix. **Tier-1 separate certified MSVC
    `binding.cpp`** (`shader-binding-cleanup`,67,Tier 1); GCC variant unmatched.
- **Four certified-Tier-1 render-helper *are* byte-identical in Tier 1**, not
  Tier 3; note GCC unmatched variants here. `resource-reference-release`
  (`release.cpp`,18,Tier1) separate. **No double counting.**
- **`wide-set-length`** has Tier-1 MSVC match **and** behavior tests; Tier-1
  counted once. **UTF-16** `WideString` SSO8; `capacity>=8`; no cap check/alloc;
  no behavioral extra.
- **FLAC PCM conversion** (`Decomp/native/FLAC-ANALYSIS-RATE.md`,
  `Decomp/recovered/flac-pcm/`, `behavior.log`, `reference-check.json`,
  `provenance.json`, `windows-compilation.json`, `reference.S`, `verify.cpp`,
  `test.cpp`): original FLAC→PCM conversion slice; **retains channel zero**;
  **exhaustive signed-16-bit value + block-length checks**; compiles with native
  MSVC2013; **"no matching-source credit"**; **full decoder and resampler source
  unrecovered**; original asset evidence; untested paths recorded.
- **Managed recoveries** (`Decomp/recovered/managed/` `analysis_volume`,
  `feature_matrix`, `rhythm`, `sbic_sections`, `volume_bars`; recovered from
  original CLR IL + metadata, behavior tests; **unmatched**; original token/
  IL preserved separately; `Decomp/matching.hpp` `baseline`). **Reviewed C++
  batches** (`Decomp/recovered/batches/source-*`, incl. wide-string char append
  `source-81`, shader-pair creation `source-86` + partial-failure cleanup;
  string ops, buffer allocation, resource cleanup, window-frame, shader mgmt;
  original reference + tests + review + remaining dependencies; **"unmatched
  source… no certified matching bytes; sampled behavior tests do not prove
  full-game equivalence or portable Windows dependency replacements."**)
- **Renderer/rhythm/etc.** (`Decomp/recovered/render_helpers`, `rhythm`, `sbic`,
  `volume`, `volume-bars`, `degara`, `feature-matrix`, `native`, `managed`,
  `flac-pcm`): readable original-evidence source + tests; unmatched.
- **`Decomp/recovered/msvc/comparison.json`** four `byte_equal` fragments
  (`ui-matrix-scale`, `shader-binding-cleanup`, `resource-reference-release`,
  `shader-base-ctor`): `certified_matching_credit=0`,
  `source_rebuild_verified=false`, `classification=source_built_fragment_candidate_pending_certification`,
  `whole_executable_compared=false`, note binary equality ≠ source; **historical;
  superseded by Tier-1 `msvc-render-helpers-v1`; not Tier 3; not added.**
  Cert receipts `classification=sampled_actual_native_msvc_fragment_behavior`
  (`msvc-cycle-cycle-*` `behavior.json`, `passed`, `output`, `limits`; **"Complete
  native compiler fragment and byte-checked reference tested at relocated
  addresses; Sampled tests independently reviewed for the specific routine; not
  all-input equivalence or a full game run; Original 32-bit ABI; external
  calls/relocations require a separate qualified recipe"**) support Tier 1, not
  an extra byte.
- **Original exact IL preserved** (`Decomp/matching.hpp` `baseline`; `make -C
  Decomp … baseline`, `original-il/0xTOKEN.cil`): **6,224 MethodDef rows;
  5,720 IL bodies exact incl. tiny/fat headers, instructions, alignment, exception
  sections; per-body SHA-256; 502 native MethodDef unresolved extent; 2 no body
  RVA; "exact original IL bytes; not reconstructed source";
  `source_rebuild_verified=false`; `matching_decompilation_established=false`.**
  Original evidence preservation, **not Tier 3 and not matching**.
- **Tier-3 test support / not credit:** `test_runtime.S`, `test_fs_*`
  (normal-path FS only), `Decomp/draft_assembly.cpp` drafter, `test-draft`,
  `reriff-match` helpers, `compare.cpp`, `test_matching.cpp`, ReRiff evidence
  leads, `native_blocks.hpp`. **No recovery bytes.**

## Original evidence & Unresolved

**Original evidence:** original supported `Game.exe`; CLR metadata + original IL;
native disassembly/Ghidra; recovered source; original/reference assembly
(`native/*.S`, `flac-pcm/reference.S`, `test_runtime.S`); execution logs;
differential behavior tests; native MSVC2013/GCC compatibility; `native-check`
rejections; receipts. **Unresolved:** original member names & semantics
(`wsShader` gaps, `unknown*`, `reserved`, `preserved`, `flag10`, `flags&…`,
`wsShader` slot-4 op, `SimplexResult` upper status bits, script VM dialect,
`wsShader` ownership/lifecycle, etc.); `elMatrix.scaleBy` scalar-SSE exceptional
behavior & `-O2` NaN; original full toolchain; portable Linux64; Windows
SEH/exceptions/concurrency/invalid pointers; FLAC full decoder/resampler;
rendering/integration; **systematic Tier-3 count not established; no matching
claim; no behavioral-completion %; no double counting; intentional ReRiff patches
separate; driving disabled until original force/contact integration recovered;
"numerical parity on sampled inputs does not establish matching decompilation";
"unmasked FP traps, DAZ-on, invalid pointers, concurrent mutation,
exceptions/nonlocal callback exits, full shader ownership/lifecycle, actual
rendering and Windows/native-game integration" untested.**

## Reproduction

```sh
# Tier-3 render helpers: GCC i386 freestanding, -O0, SSE2, no fast math; vs byte-checked original refs
distrobox enter development -- make -C "$PWD/Decomp/recovered" \
  OUT="$PWD/build/source-first-render" GAME="/path/to/preserved/Game.exe" \
  MATCHER="$PWD/build/decomp-container/reriff-match" check-reference test
# FLAC PCM slice
make -C Decomp/recovered/flac-pcm ...   # see Decomp/recovered/flac-pcm/Makefile, verify.cpp, reference-check.json
# Original evidence baseline (exact IL preserved; not reconstruction)
build/decomp/reriff-match baseline ORIGINAL.Game.exe analysis/matching-decomp
# Native-check unmatched GCC variants would REJECT wrong size (exit 2); no matching JSON; no credit.
```

**See also:** [Research notes](Research);
Tier 1 page [Research-tier1-compiler-built-matching-source](Research-tier1-compiler-built-matching-source);
Tier 2 page [Research-tier2-matching-assembly](Research-tier2-matching-assembly).
