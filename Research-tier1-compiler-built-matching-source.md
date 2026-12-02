> [Research notes](Research) · Research
>
> Repository paths refer to `Aftonstjarna/ReRiff` at `reriff/main`.

# Tier 1 — Compiler-built matching source (byte-identical functions)

> **Provenance:** This note documents **RiffRacer** recovery (`Aftonstjarna/RiffRacer`, branch `decomp`, `/var/home/afton/.dev/RiffRacer`). `Decomp/…`, `verification/…`, `analysis/…` paths are in the **RiffRacer** checkout unless explicitly marked ReRiff; `ReRiff` references are `Aftonstjarna/ReRiff` `reriff/main`. Published to ReRiff wiki Research per project policy; **submission records provenance only; grants no byte/source credit.** Original `Game.exe` evidence from preserved originals.


> Primary evidence (read/verified, not a web snippet): recovered C++ in this
> checkout `Decomp/recovered/msvc/…`; acceptance ledger
> `verification/source-coverage.json` (`classification: compiler_built_matching_source`,
> `source_rebuild_verified: true`); per-function certification receipts in
> `verification/source-certifications/`; strict comparator `rr::matching::compare`
> in `Decomp/matching.hpp`; matching assembly tier `verification/coverage.json`
> (separate, see Tier 2 page); original supported `Game.exe`.
> Original hash **SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`**,
> **8,635,392 bytes**, x86 PE32, mixed-mode C++/CLI, image base `0x400000`,
> `.text` RVA `0x1000`, `.text` raw size **5,421,056** (PE virtual size 5,420,831;
> ledger uses raw size; denominator includes padding, not proven instruction-only total).
> Original reference: `/var/home/afton/.dev/RiffRacerOriginals/351991/1687655/Game.exe`
> and unmodified depot `/var/home/afton/Applications/SteamDepotDownloader/depots/351991/1687655/`
> (Steam app 351990, depot 351991, build 1687655, manifest 8951408038967536554);
> `ReRiff packaging/vanilla-reference.json`. No `Game.pdb` found; VS2013 toolchain
> family evidence (linker 12.0; Rich components 225/229/222 build 40629; imports
> `MSVCP120.dll`/`MSVCR120.dll`/`mscoree.dll`; RSDS PDB path
> `I:\Foam352\DAT\Game\ROMWinMemPC12\Game.pdb`); exact original toolchain not required
> for matching these spans with the pinned compiler below.

> **Reference vault moved (2026-12-01):** the preserved originals now live at
> `/var/home/afton/.dev/RiffRacerOriginals`; the old
> `/var/home/afton/.dev/RiffRacerOriginals` path no longer exists.

## Tier definition

**Compiler-built matching source.** A recovered function whose complete original
machine-code span in `.text` is reproduced **byte-for-byte** by compiling
recovered source with a **pinned toolchain**, with **no masking, no patched
instruction bytes, no counting copied original bytes as source**, and with
reproducible source + toolchain + independent rebuild + sampled differential
behavior + source review. Span-level byte equality is the byte claim; it is **not**
a claim of original source text, universal behavioral equivalence, whole-EXE
matching rebuild, or recovery/port completion.

Strict comparator `rr::matching::compare` on equal spans returns `byte_equal=true`,
`different_bytes=0`, `masked_bytes=0`, `original_size==candidate_size`, equal
SHA-256, empty `difference_ranges`, `source_rebuild_verified=false`,
note *"Binary equality alone does not prove reconstruction from source."*;
`masked_bytes=0`; `whole_executable_compared=false`. **This tier adds source-
reconstruction evidence on top of byte equality; bare byte equality is not
sufficient.** Assembly transcription that reassembles identically is **Tier 2**,
not Tier 1. Behavior-only source is **Tier 3**.

## Byte progress (this tier only; not additive with Tier 2/3)

Denominators: whole file **8,635,392**; `.text` **5,421,056** (raw). Recomputed
independently here against the original at `file_offset`; per-span `code_sha256`
re-checked; source `source_sha256` re-checked; **no overlapping spans**; original
size + SHA-256 verified; totals match ledger `certified_bytes=5374`,
`certified_percent=0.06223226461520218`, `certified_text_bytes=5374`,
`certified_text_percent=0.09913197723838307`, `text_size=5421056`,
`original_size=8635392`, `whole_executable_compared=false`.
**Submission/inspection records no byte or source credit; only this ledger does.**

| Tier | Spans | Credited bytes | Whole-file fraction | Whole-file % | `.text` bytes | `.text` fraction | `.text` % |
|---|---:|---:|---:|---:|---:|---:|---:|
| **1. Compiler-built matching source** | **105 functions** | **5,374** | **5,374 / 8,635,392 = 0.0006223226461520218** | **0.06223226461520218%** | **5,374** (all `.text`) | **5,374 / 5,421,056 = 0.0009913197723838308** | **0.09913197723838307%** |

`README.md` rounds: 5,374 / 8,635,392 (0.06223%); 5,374 / 5,421,056 (0.09913%).
No matching whole-EXE rebuild; `whole_executable_compared=false`; no systematic
behavior-validated count; **no overall recovery/port-completion percentage**.

## Pinned toolchain / reproducible recipe

Native **MSVC 18.00.40629.0 (VS2013) `built by: REL`**, profile **`O2-frame`**,
flags **`/O2 /Oy- /GS- /GR- /EHsc /Zl /Gy /arch:SSE2 /fp:precise`**, original
32-bit x86 member-method calling conventions (`thiscall`/`__fastcall`/`__cdecl`/
`__vectorcall` as recovered); `__declspec(noinline)` matching aid (not original
semantics). Each ledger entry records `source_sha256`, `code_sha256`,
`native_object_sha256`, `isolated_object_sha256`, `rva`, `file_offset`, `size`,
`section=".text"`, `original_sha256`, `original_size`. Certified via native
Windows build + independent **original-free sandbox rebuild with pinned MSVC**
(`source-only`) + exact fragment comparison + actual compiled-fragment behavior
tests + controller source review. Receipts:
`verification/source-certifications/msvc-cycle-cycle-*` (100),
`verification/source-certifications/msvc-render-helpers-v1` (4 scopes, 345 bytes),
`verification/source-certifications/msvc-wide-length-v1` (1 scope, 37 bytes).
Render-helper four total **345**; plus UTF-16 `wide-set-length` **37**; the
**100 `msvc-cycle-*`** functions total **4,992**; 4,992 + 345 + 37 = **5,374**.
(Four `Decomp/recovered/msvc/comparison.json` `byte_equal` fragments are
`classification=source_built_fragment_candidate_pending_certification`,
`certified_matching_credit=0`, `source_rebuild_verified=false`,
`whole_executable_compared=false`, note "Binary equality alone does not prove
reconstruction from source."; those same four scopes are certified once via
`msvc-render-helpers-v1`, **not double-counted**; historical pending wording in
`comparison.json`/`validation.json`/`matrix.cpp` comment retained; "The source
ledger is the acceptance authority"; replaying publication adds zero bytes.)
`matching::compare` never sets `source_rebuild_verified=true`. **Copied instruction
bytes / embedded original blobs / unreviewed decompiler output earn no credit.**

## What is proven / not proven

**Proven for these 105 spans:** recovered source + pinned compiler reproduces the
exact original bytes; span length equal; no masked/patched bytes; non-overlapping;
original hash verified; `masked_bytes=0`; independent rebuild + behavior + review
per receipts. **Not proven:** original source text/names; original full toolchain
beyond pinned reproduction; whole-EXE matching rebuild; `whole_executable_compared`;
all-input equivalence; every original behavior; unmasked FP traps; DAZ-on; invalid
pointers; concurrency; exceptions/unwinding (only normal-path FS:[0] frame
register/restore test support in `Decomp/recovered/test_fs_*`, no Windows SEH
dispatch, no recovery credit); callback mutation corner cases beyond recorded
tests; full ownership/lifecycle; rendering; Windows/native-game integration;
Linux 64-bit portability (original 32-bit ABI, original fixed data addresses,
`vtable=0x9fe7e0`, `VA 0x009F996C`, `box-name` string, FS, original x86 layouts);
intentional ReRiff patches (track generation/sync-server; not byte matching);
driving remains disabled until original force/contact integration recovered.

## The 105 byte-identical functions

Ledger `verification/source-coverage.json`, sorted by original RVA. **Scope names
are project-assigned; original native symbol names unresolved** (no `Game.pdb`;
nothing invented); struct/field names are inferred with 32-bit offsets;
`volatile` in source only preserves matching store/scalar-read order, not a claim
about original volatile semantics; field meaning for `wsShader` gaps, `unknown*`,
`reserved`, `preserved`, etc. unresolved. **`ui-matrix-scale`** is the only
original CLR name: `elMatrix.scaleBy`, **MethodDef token `0x06001651`**, original
VA `0x458810..0x4588A2`. `wsShader`, `btBoxShape`, `btConvexInternalShape`,
`btConvexHullShape`, `btCompoundShape`, `btSphereShape`, `btMatrix3x3`-style
names mirror evidence but aren't independently proven original names. Sources
`Decomp/recovered/msvc/` (see per-entry `source`); no inline asm / instruction
arrays / binary patching / relocation masking / padding trimming. Exact original
bytes + `code_sha256` per span in ledger; reconstructed-byte totals **not**
"source recovery %". Calling conventions per source; invalid pointers/null
handling beyond what source checks not guaranteed.

| # | Scope (ledger name) | Original location | Size | Recovered source | What it does |
|---:|---|---|---:|---|---|
| 1 | `shared-noop-pop4` | RVA `0x141C0`, VA `0x4141C0`, `.text` | 3 | `cycle_shared_noop_pop4.cpp` | No-op member `void SharedNoop::ignore(void*) {}`; discards arg; returns nothing. |
| 2 | `shape-serialization-size24` | RVA `0x15C10`, VA `0x415C10`, `.text` | 6 | `cycle_shape_serialization_size24.cpp` | `int Shape::serializedSize() const` -> 24; state-independent. |
| 3 | `narrow-storage-pointer` | RVA `0x16160`, VA `0x416160`, `.text` | 12 | `cycle_narrow_storage_pointer.cpp` | capacity>=16 ? heap : inline; 16B inline; length@0x10,capacity@0x14. |
| 4 | `narrow-set-length` | RVA `0x16700`, VA `0x416700`, `.text` | 33 | `cycle_narrow_set_length.cpp` | length=n; (capacity>=16?heap:inline)[n]=0. |
| 5 | `resource-reference-release` | RVA `0x1CD10`, VA `0x41CD10`, `.text` | 18 | `release.cpp` | `p=resource; if(p && --p->count==0) p->dispose(1);` zero test after wrapping decrement; vtable slot0; slot not cleared. |
| 6 | `record12-default-initialize` | RVA `0x1DB10`, VA `0x41DB10`, `.text` | 35 | `cycle_record12_default_initialize.cpp` | __fastcall(records,count): per 12B record first=0,sentinel=~0u,last=0; null-checked. |
| 7 | `block64-zero-initialize` | RVA `0x1E770`, VA `0x41E770`, `.text` | 114 | `cycle_block64_zero_initialize.cpp` | Block64 ctor: 16 volatile uint32 zeroed in order. |
| 8 | `resource-table-acquire` | RVA `0x21DC0`, VA `0x421DC0`, `.text` | 27 | `cycle_resource_table_acquire.cpp` | acquire(index): result.resource=entries[index]; if(resource)++resource->references; return {resource}. |
| 9 | `pointer-slot-zero-construct` | RVA `0x223A0`, VA `0x4223A0`, `.text` | 9 | `cycle_pointer_slot_zero_construct.cpp` | `PointerSlot::construct()` -> value=0; return this. |
| 10 | `matrix3-identity-construct` | RVA `0x22650`, VA `0x422650`, `.text` | 169 | `cycle_matrix3_identity_construct.cpp` | Matrix3 ctor: zero all12 then e[0]=e[4]=e[8]=1; ordered volatile. |
| 11 | `matrix3-identity-initialize` | RVA `0x22700`, VA `0x422700`, `.text` | 84 | `cycle_matrix3_identity_initialize.cpp` | 12 floats identity e[0]=e[4]=e[8]=1 rest0. |
| 12 | `tree-iterator-increment` | RVA `0x22E20`, VA `0x422E20`, `.text` | 79 | `cycle_tree_iterator_increment.cpp` | RB increment; if nil noop; right->leftmost else parent while node==parent->right. |
| 13 | `tree-rotate-left` | RVA `0x23180`, VA `0x423180`, `.text` | 84 | `cycle_tree_rotate_left.cpp` | RB left rotate; head->parent root; nil-aware. |
| 14 | `tree-rotate-right` | RVA `0x231E0`, VA `0x4231E0`, `.text` | 88 | `cycle_tree_rotate_right.cpp` | RB right rotate; head->parent root; nil-aware. |
| 15 | `tree-rightmost` | RVA `0x23240`, VA `0x423240`, `.text` | 30 | `cycle_tree_rightmost.cpp` | descend right while !right->is_nil. |
| 16 | `tree-iterator-decrement` | RVA `0x235A0`, VA `0x4235A0`, `.text` | 94 | `cycle_tree_iterator_decrement.cpp` | RB decrement; sentinel->right; left->rightmost; parent while node==parent->left. |
| 17 | `utf16-terminated-length` | RVA `0x25BC0`, VA `0x425BC0`, `.text` | 33 | `cycle_utf16_terminated_length.cpp` | uint16 code units before 0 terminator; excludes terminator. |
| 18 | `byte-widen-terminated` | RVA `0x25C40`, VA `0x425C40`, `.text` | 59 | `cycle_byte_widen_terminated.cpp` | remaining=size_bytes>>1; while(*src){if(remaining<=1)break;--remaining;*dst++=*src++;}*dst=0; widen to uint16; volatile src. |
| 19 | `record56-float44-less` | RVA `0x26EE0`, VA `0x426EE0`, `.text` | 25 | `cycle_record56_float44_less.cpp` | __cdecl(left,right) -> right->value > left->value; float@44 in 56B record. |
| 20 | `matrix-column3-extract` | RVA `0x26FA0`, VA `0x426FA0`, `.text` | 43 | `cycle_matrix_column3_extract.cpp` | Vector3{x=e[c],y=e[c+4],z=e[c+8],w=0}; float[16]. |
| 21 | `matrix64-copy` | RVA `0x26FD0`, VA `0x426FD0`, `.text` | 50 | `cycle_matrix64_copy.cpp` | Matrix64::operator=; 64B float[16]; unaligned; returns *this. |
| 22 | `record48-zero-copy-construct` | RVA `0x27010`, VA `0x427010`, `.text` | 123 | `cycle_record48_zero_copy_construct.cpp` | Record48 copy-ctor: zero 12 words (volatile ordered) then *this=source; zero-before-copy even if alias. |
| 23 | `dispatcher-manifold-array-pointer` | RVA `0x27090`, VA `0x427090`, `.text` | 4 | `cycle_dispatcher_manifold_array_pointer.cpp` | returns manifolds @0x14. |
| 24 | `dispatcher-manifold-index` | RVA `0x270A0`, VA `0x4270A0`, `.text` | 16 | `cycle_dispatcher_manifold_index.cpp` | `manifold(index)` -> manifolds[index]; table @0x14. |
| 25 | `ray-callback-filter-test` | RVA `0x270E0`, VA `0x4270E0`, `.text` | 38 | `cycle_ray_callback_filter_test.cpp` | `needsCollision(proxy)` -> (proxy->group&mask)!=0 && (proxy->mask&group)!=0; proxy@4/6, callback reserved12 group@12 mask@14. |
| 26 | `convex-callback-filter-test` | RVA `0x27110`, VA `0x427110`, `.text` | 38 | `cycle_convex_callback_filter_test.cpp` | `accepts(other)` -> (mask&other->group)!=0 && (group&other->mask)!=0; uint16 group@4,mask@6. |
| 27 | `record40-copy-assign` | RVA `0x34320`, VA `0x434320`, `.text` | 70 | `cycle_record40_copy_assign.cpp` | `Record40::operator=`: 10 uint32 ordered copy; returns *this. |
| 28 | `record12-zero-initialize` | RVA `0x37ED0`, VA `0x437ED0`, `.text` | 35 | `cycle_record12_zero_initialize.cpp` | __fastcall(records,count): per 12B record 3x uint32=0; null-checked. |
| 29 | `vector3-dot-sse` | RVA `0x383E0`, VA `0x4383E0`, `.text` | 46 | `cycle_vector3_dot_sse.cpp` | __vectorcall; y*oy + x*ox + z*oz; Vector3Reference{ptr}. |
| 30 | `matrix-row-pointer` | RVA `0x38410`, VA `0x438410`, `.text` | 15 | `cycle_matrix_row_pointer.cpp` | &rows[index]; float[4][4]. |
| 31 | `matrix48-initialize-basis` | RVA `0x38420`, VA `0x438420`, `.text` | 84 | `cycle_matrix48_initialize_basis.cpp` | 48B; values[0]=values[5]=values[10]=1 rest0. |
| 32 | `matrix64-initialize-basis` | RVA `0x38480`, VA `0x438480`, `.text` | 112 | `cycle_matrix64_initialize_basis.cpp` | 64B; e[0]=e[5]=e[10]=1 rest0 incl[12..15]. |
| 33 | `object-field78-present` | RVA `0x38530`, VA `0x438530`, `.text` | 9 | `cycle_object_field78_present.cpp` | `Object::field78_present() const` -> field78 != 0; uint32 @0x78. |
| 34 | `convex-internal-shape-scaling-pointer` | RVA `0x38820`, VA `0x438820`, `.text` | 4 | `cycle_convex_internal_shape_scaling_pointer.cpp` | `ConvexInternalShape::scalingPointer()` -> &localScaling; @0xC. |
| 35 | `convex-internal-shape-set-margin` | RVA `0x38830`, VA `0x438830`, `.text` | 17 | `cycle_convex_internal_shape_set_margin.cpp` | `setMargin(float)` writes margin @0x2C. |
| 36 | `convex-internal-shape-margin` | RVA `0x38850`, VA `0x438850`, `.text` | 4 | `cycle_convex_internal_shape_margin.cpp` | `getMargin() const` -> margin float @0x2C. |
| 37 | `convex-internal-shape-serialized-size` | RVA `0x38860`, VA `0x438860`, `.text` | 6 | `cycle_convex_internal_shape_serialized_size.cpp` | `ConvexInternalShape::calculateSerializeBufferSize() const` -> 52. |
| 38 | `box-shape-count-six` | RVA `0x38D00`, VA `0x438D00`, `.text` | 6 | `cycle_box_shape_count_six.cpp` | `BoxShape::count() const` -> 6; no field reads. |
| 39 | `box-shape-vertex-count` | RVA `0x38D10`, VA `0x438D10`, `.text` | 6 | `cycle_box_shape_vertex_count.cpp` | `BoxShape::vertex_count() const` -> 8; vtable slot 0x50; no field reads. |
| 40 | `box-shape-edge-count` | RVA `0x38D20`, VA `0x438D20`, `.text` | 6 | `cycle_box_shape_edge_count.cpp` | `BoxShape::edgeCount() const` -> 12; vtable slot +0x54; no field reads. |
| 41 | `box-shape-name` | RVA `0x39080`, VA `0x439080`, `.text` | 6 | `cycle_box_shape_name.cpp` | `BoxShape::name() const` -> pointer to original static string at VA 0x009F996C. |
| 42 | `shape-scaled-margin` | RVA `0x391C0`, VA `0x4391C0`, `.text` | 7 | `cycle_shape_scaled_margin.cpp` | `Shape::scaledMargin() const` -> margin * scale; scale@0xC, margin@0x18. |
| 43 | `four-record20-initialize` | RVA `0x39220`, VA `0x439220`, `.text` | 103 | `cycle_four_record20_initialize.cpp` | 4x20B records: per record enabled=1;third=0;first=0;second=0; untouched@0/pad left; returns this. |
| 44 | `triangle-info-map-serialized-size` | RVA `0x393E0`, VA `0x4393E0`, `.text` | 6 | `cycle_triangle_info_map_serialized_size.cpp` | `TriangleInfoMap::calculateSerializeBufferSize() const` -> 72. |
| 45 | `owner-handle5c-acquire` | RVA `0x3F250`, VA `0x43F250`, `.text` | 28 | `cycle_owner_handle5c_acquire.cpp` | handle@0x5C; *output=handle; if(handle)++*(uint*)(handle+handle->offsets[1]+4); return output. |
| 46 | `narrow-end-pointer` | RVA `0x40A60`, VA `0x440A60`, `.text` | 41 | `cycle_narrow_end_pointer.cpp` | *result=(capacity>=16?heap:inline)+length; returns result. |
| 47 | `visual-colour-set` | RVA `0x42F50`, VA `0x442F50`, `.text` | 130 | `cycle_visual_colour_set.cpp` | colour@0x90; if any rgba differs copy4 + flags|=0x100 (volatile@0x1A0); else nothing. |
| 48 | `secondary-interface-offset-16c-get` | RVA `0x4F0C0`, VA `0x44F0C0`, `.text` | 7 | `cycle_secondary_interface_offset_16c_get.cpp` | secondary interface@complete-object+0x10; returns title @secondary+0x16C. |
| 49 | `secondary-interface-offset-26c-get` | RVA `0x4F0D0`, VA `0x44F0D0`, `.text` | 7 | `cycle_secondary_interface_offset_26c_get.cpp` | returns this+0x26C. |
| 50 | `wide-set-length` | RVA `0x4FAB0`, VA `0x44FAB0`, `.text` | 37 | `wide_length.cpp` | UTF-16 SSO8; capacity>=8 heap; length=value;[value]=0; no cap check/alloc; @VA 0x44FAB0. |
| 51 | `node-chain-terminal-vector` | RVA `0x57F70`, VA `0x457F70`, `.text` | 35 | `cycle_node_chain_terminal_vector.cpp` | walk next chain to last node; return node->vector; vector[4]@0x1B0,next@0x1C0. |
| 52 | `pointer-slot-range-zero-initialize` | RVA `0x58100`, VA `0x458100`, `.text` | 21 | `cycle_pointer_slot_range_zero_initialize.cpp` | __fastcall(first,count): per uint32 slot `if(first)*first=0;`; ++first. |
| 53 | `ui-matrix-scale` | RVA `0x58810`, VA `0x458810`, `.text` | 146 | `matrix.cpp` | CLR elMatrix.scaleBy MethodDef 0x06001651; Matrix::scale(x,y,z): f0-2*X,f3-5*Y,f6-8*Z; f9-11 unchanged; scalar SSE order. |
| 54 | `matrix3-copy-storage` | RVA `0x67E10`, VA `0x467E10`, `.text` | 61 | `cycle_matrix3_copy_storage.cpp` | copy 3x4=12 floats; float[3][4]. |
| 55 | `convex-hull-shape-serialized-size` | RVA `0x7CD30`, VA `0x47CD30`, `.text` | 6 | `cycle_convex_hull_shape_serialized_size.cpp` | `btConvexHullShape::calculateSerializeBufferSize() const` -> 68; doesn't inspect object. |
| 56 | `convex-hull-vertex-edge-count` | RVA `0x7D1C0`, VA `0x47D1C0`, `.text` | 4 | `cycle_convex_hull_vertex_edge_count.cpp` | returns vertex_edge_count @0x5C. |
| 57 | `convex-hull-edge-without-margin` | RVA `0x7D1D0`, VA `0x47D1D0`, `.text` | 171 | `cycle_convex_hull_edge_without_margin.cpp` | `edge(index,first,second)`: count@0x5C, points@0x64, scaling volatile@0xC. a=points[index%n]; first=(a*scaling,w=0); b=points[(index+1)%n]; second=(b*scaling,w=0). No margin. |
| 58 | `convex-hull-vertex-without-margin` | RVA `0x7D280`, VA `0x47D280`, `.text` | 84 | `cycle_convex_hull_vertex_without_margin.cpp` | `vertexWithoutMargin(index,output)`: vertex=points[index] stride16 @0x64; output=(scaling.x*x,y*scaling.y,z*scaling.z,w=0); original scalar read order. |
| 59 | `sphere-support-without-margin` | RVA `0x7D530`, VA `0x47D530`, `.text` | 37 | `cycle_sphere_support_without_margin.cpp` | `supportWithoutMargin(result,direction)` writes result=(0,0,0,0); returns result; direction ignored. |
| 60 | `sphere-batched-support-without-margin` | RVA `0x7D560`, VA `0x47D560`, `.text` | 54 | `cycle_sphere_batched_support_without_margin.cpp` | `batchedSupportWithoutMargin(directions,support,count)` zeroes count Vector4s. |
| 61 | `compound-shape-scaling-pointer` | RVA `0x7D8B0`, VA `0x47D8B0`, `.text` | 4 | `cycle_compound_shape_scaling_pointer.cpp` | `CompoundShape::scalingPointer()` -> &localScaling; shapeState[0x4C]. |
| 62 | `compound-shape-set-margin` | RVA `0x7D8C0`, VA `0x47D8C0`, `.text` | 17 | `cycle_compound_shape_set_margin.cpp` | `setMargin(float)` writes margin @0x48. |
| 63 | `compound-shape-margin` | RVA `0x7D8E0`, VA `0x47D8E0`, `.text` | 4 | `cycle_compound_shape_margin.cpp` | `getMargin() const` -> margin float @0x48. |
| 64 | `script-frame-current-line` | RVA `0x85CD0`, VA `0x485CD0`, `.text` | 67 | `cycle_script_frame_current_line.cpp` | type!=6||script->flag->-1; if frame==current frame->pc=pc; index=((pc-code->start)>>2)-1; <0->-1; lines[index] or 0. |
| 65 | `owner-slot58-acquire` | RVA `0x8FC70`, VA `0x48FC70`, `.text` | 28 | `cycle_owner_slot58_acquire.cpp` | slot@0x58; *output=obj; if(obj)++*(uint*)((uchar*)obj+obj->virtualBaseOffsets[1]+4); return output. |
| 66 | `nested-primary-record-count` | RVA `0x90E50`, VA `0x490E50`, `.text` | 14 | `cycle_nested_primary_record_count.cpp` | primary@0x20; if(primary)return primary->count@8; return 0. |
| 67 | `nested-record-count` | RVA `0x90E60`, VA `0x490E60`, `.text` | 14 | `cycle_nested_record_count.cpp` | nested@0x44; if(nested)return nested->count@0x14; return 0. |
| 68 | `nested-record-pair-copy` | RVA `0x90E70`, VA `0x490E70`, `.text` | 63 | `cycle_nested_record_pair_copy.cpp` | nested@0x44; if(nested){*second=nested->second;*first=nested->first;return true;}false. |
| 69 | `handle-record-flag10-present` | RVA `0x99E40`, VA `0x499E40`, `.text` | 18 | `cycle_handle_record_flag10_present.cpp` | `Handle::flag10_present() const` -> record && record->flag10 != 0; byte @0x10. |
| 70 | `record28-erase-range` | RVA `0xB2480`, VA `0x4B2480`, `.text` | 116 | `cycle_record28_erase_range.cpp` | `erase(first,last)` 28B records: if first==begin&&last==end end=begin; else shift tail down; end=dest; return first. |
| 71 | `record48-copy-retain` | RVA `0xB4310`, VA `0x4B4310`, `.text` | 110 | `cycle_record48_copy_retain.cpp` | copyRetain: copy 4 retained ptrs, each ++references; copy 8 uint32; returns this. |
| 72 | `script-table-choose-array-capacity` | RVA `0xF0370`, VA `0x4F0370`, `.text` | 104 | `cycle_script_table_choose_array_capacity.cpp` | histogram doubled caps; occupied sum; select when occupied>cap/2; *total=selectedCapacity; return selectedEntries. |
| 73 | `script-stack-relocate-pointers` | RVA `0xF4E60`, VA `0x4F4E60`, `.text` | 142 | `cycle_script_stack_relocate_pointers.cpp` | rebase top, open Upvalue->value, frames[0..current] top/base/function, base by (stack-oldStack). |
| 74 | `controller-indexed-float-get` | RVA `0xF8180`, VA `0x4F8180`, `.text` | 14 | `cycle_controller_indexed_float_get.cpp` | float@0x38+4*index; values[2]@0x38/0x3C; no bounds check. |
| 75 | `record68-copy-construct` | RVA `0x109EF0`, VA `0x509EF0`, `.text` | 98 | `cycle_record68_copy_construct.cpp` | Record68 copy-ctor: 13 uint32 + Tail{4} ordered copy. |
| 76 | `u32-vector-growth-capacity` | RVA `0x10DFE0`, VA `0x50DFE0`, `.text` | 56 | `cycle_u32_vector_growth_capacity.cpp` | uint32 vector; half=cap/2; if(0x3fffffff-half<cap)cap=0 else cap+=half; max(cap,requested). |
| 77 | `shader-boolean-callback` | RVA `0x110EC0`, VA `0x510EC0`, `.text` | 19 | `cycle_shader_boolean_callback.cpp` | enabled=(*value!=0); bool@0x14. |
| 78 | `resource-index-acquire` | RVA `0x111E90`, VA `0x511E90`, `.text` | 46 | `cycle_resource_index_acquire.cpp` | if(index>=(end-begin))return 0; ++references[index]; return begin[index]. |
| 79 | `nested-resource44-count` | RVA `0x112C80`, VA `0x512C80`, `.text` | 14 | `cycle_nested_resource44_count.cpp` | resource@0x44; if(resource)return resource->count@0x1C; return 0. |
| 80 | `shader-binding-cleanup` | RVA `0x12F5B0`, VA `0x52F5B0`, `.text` | 67 | `binding.cpp` | wsShader cleanup; 280 cols x 6 tables stride0x460 base+0xE1C; non-null -> vtable slot4(+0x10) ECX=this; no clear/dedupe. |
| 81 | `shader-slot-select` | RVA `0x1301B0`, VA `0x5301B0`, `.text` | 69 | `cycle_shader_slot_select.cpp` | slots@+0xE18[230]; if first_override@+0x2862 return[228]; if second_override@+0x2863 return[229]; else[index]. |
| 82 | `device-indexed-handle-select` | RVA `0x136320`, VA `0x536320`, `.text` | 25 | `cycle_device_indexed_handle_select.cpp` | usePrimary@3; if(usePrimary)primary[selectedIndex]@4 else alternate[selectedIndex]. |
| 83 | `record88-copy-construct` | RVA `0x142120`, VA `0x542120`, `.text` | 142 | `cycle_record88_copy_construct.cpp` | Record88 copy-ctor: 22 uint32 ordered copy. |
| 84 | `shader-base-ctor` | RVA `0x1421B0`, VA `0x5421B0`, `.text` | 114 | `shader.cpp` | wsShader base ctor; vtable=0x9fe7e0; clear 0xC..0x38,0x44,0x50,0x54; gaps untouched. |
| 85 | `record24-growth-capacity` | RVA `0x143310`, VA `0x543310`, `.text` | 73 | `cycle_record24_growth_capacity.cpp` | 24B records; half=cap/2; if(0x0aaaaaaa-half<cap)cap=0 else cap+=half; max(cap,required). |
| 86 | `resource-record24-construct` | RVA `0x1436C0`, VA `0x5436C0`, `.text` | 44 | `cycle_resource_record24_construct.cpp` | 24B ctor: fields[0]=fields[1]=fields[2]=0;fields[3]=~0u;fields[4]=fields[5]=0. |
| 87 | `simplex-result-reset` | RVA `0x146100`, VA `0x546100`, `.text` | 42 | `cycle_simplex_result_reset.cpp` | `SimplexResult::reset()`: valid=0; weights[4]=0; status&=0xfff0; preserved/reserved untouched. |
| 88 | `record-pointer-stack-recycle` | RVA `0x148B30`, VA `0x548B30`, `.text` | 40 | `cycle_record_pointer_stack_recycle.cpp` | --src->count; recycled[count]=src->entries[src->count]; ++count; pool recycled[4]@344 count@352. |
| 89 | `collision-face-list-unlink` | RVA `0x149780`, VA `0x549780`, `.text` | 41 | `cycle_collision_face_list_unlink.cpp` | __fastcall(list,face): unlink doubly-linked face (prev@0x30,next@0x34); head@0; --count@4. |
| 90 | `script-remove-active-locals` | RVA `0x157510`, VA `0x557510`, `.text` | 57 | `cycle_script_remove_active_locals.cpp` | while active>target: --active; locals[indices[active]].end=position. |
| 91 | `input-pointer-get` | RVA `0x15B470`, VA `0x55B470`, `.text` | 55 | `cycle_input_pointer_get.cpp` | x@0x23C,y@0x240; disabled@0x246; if(disabled)out=(0,0)else(x,y); returns out. |
| 92 | `flag-selected-product` | RVA `0x15D190`, VA `0x55D190`, `.text` | 36 | `cycle_flag_selected_product.cpp` | flags@0x6CEC; if(flags&0x4000)(baseFactor*multiplier)<<2 else baseFactor*ordinaryFactor*multiplier. |
| 93 | `buffer-pack-high-three-bytes` | RVA `0x15D1C0`, VA `0x55D1C0`, `.text` | 66 | `cycle_buffer_pack_high_three_bytes.cpp` | in-place: while((src-data)+4<=size){++src;copy3;dest+=3;}; drop every 4th byte; size=dest-data. |
| 94 | `record52-default-initialize` | RVA `0x168200`, VA `0x568200`, `.text` | 93 | `cycle_record52_default_initialize.cpp` | value=-1.0f; reserved[6]=0; index=-1; flags=0; scale[4]={1,1,1,1}; returns this. |
| 95 | `audio-unity-arrays-initialize` | RVA `0x18A120`, VA `0x58A120`, `.text` | 56 | `cycle_audio_unity_arrays_initialize.cpp` | state@0x2448=0; 32x set values[0]&values[32]=1.0f; all 64 floats=1.0f. |
| 96 | `audio-decoder-metadata-clear` | RVA `0x18B220`, VA `0x58B220`, `.text` | 148 | `cycle_audio_decoder_metadata_clear.cpp` | metadataPresent@0x6F70=0; clear 14 volatile uint32 in order 0,1,2,3,4,5,7,6,9,8,11,10,13,12. |
| 97 | `audio-stream-query-position` | RVA `0x18DC90`, VA `0x58DC90`, `.text` | 41 | `cycle_audio_stream_query_position.cpp` | position@0x6D44; flags@0x6D50; if(flags&8)position=buffered@0x6D8C+base@0x6D88; return position. |
| 98 | `audio-bitstream-read16` | RVA `0x18EAB0`, VA `0x58EAB0`, `.text` | 77 | `cycle_audio_bitstream_read16.cpp` | bitOffset@0x4D4C,cursor@0x4D50; 24-bit window<<bitOffset&0xffffff; +=16; cursor+=bits>>3; &=7; return >>8. |
| 99 | `audio-resample-phase-at-count` | RVA `0x1908D0`, VA `0x5908D0`, `.text` | 63 | `cycle_audio_resample_phase_at_count.cpp` | phase=0x4000; if(count>0){inc=step*rate;do{phase+=inc;phase-=(phase/0x8000)*0x8000;}while(--count);}; rate volatile. |
| 100 | `audio-index-compact-even` | RVA `0x1960B0`, VA `0x5960B0`, `.text` | 58 | `cycle_audio_index_compact_even.cpp` | if(count>=2){stride*=2;count>>=1;for(i<count)entries[i]=entries[2i];extent=count*stride;}. |
| 101 | `record12-capacity-growth` | RVA `0x1A95F0`, VA `0x5A95F0`, `.text` | 72 | `cycle_record12_capacity_growth.cpp` | cap=(capacity_end-begin); growth=cap/2; if(0x15555555-growth<cap)cap=0 else cap+=growth; max(cap,minimum). |
| 102 | `record6-capacity-growth` | RVA `0x1A9680`, VA `0x5A9680`, `.text` | 70 | `cycle_record6_capacity_growth.cpp` | 6B records; cap=cap/2+cap; if(0x2aaaaaaa-cap/2<cap)cap=0; max(cap,requested). |
| 103 | `stream-append-u16-be` | RVA `0x1CC7A0`, VA `0x5CC7A0`, `.text` | 36 | `cycle_stream_append_u16_be.cpp` | buffer@8,position@0x10; buffer[pos]=value>>8;++pos;buffer[pos]=uint8(value);++pos; big-endian. |
| 104 | `pe-section-lookup` | RVA `0x4F9A30`, VA `0x8F9A30`, `.text` | 67 | `cycle_pe_section_lookup.cpp` | header=image+*(u32*)(image+0x3C);count@+6;table=header+24+*(u16*)(header+20); per40B: start@+12; if address in [start,start+vsize@+8) return sec; else NULL. |
| 105 | `pe32-image-validate` | RVA `0x4F9B40`, VA `0x8F9B40`, `.text` | 49 | `cycle_pe32_image_validate.cpp` | MZ 0x5a4d; PE 0x4550 at image+*(u32*)(image+0x3C); optional magic nt+0x18==0x10b(PE32); returns 1/0. |

## Original evidence & unresolved

**Primary evidence (recovered here, not a web snippet):** original supported
`Game.exe` bytes; Ghidra native disassembly/decompilation + call refs
(`Decomp/GHIDRA.md`, `Decomp/ghidra-export.sh`, `analysis/ghidra`); recovered
original-ABI C++; pinned-MSVC native + isolated rebuild; `rr::matching::compare`
exact span comparison; per-function sampled differential behavior vs original;
`verification/source-certifications/…`; CLR metadata `elMatrix.scaleBy` token
`0x06001651`. Fields named `reserved`/`unknown*`/`preserved`/gaps = **Unresolved**
(contents/lifetime not proven); `wsShader` untouched gaps left; `box-name` string
contents not recovered; original native symbol names unresolved; `SharedNoop`/
`NarrowString`/`WideString`/record class names inferred; `ConvexCallback` vs
`RayCallback` separate but symmetric filter semantics; `record12` sentinel `~0u`
meaning unresolved; `SimplexResult` status upper-12-bit meaning unresolved;
script VM (`Value` type `6`, `Lua`-style) exact dialect not fully recovered;
`pe-*` full PE validation scope limited to what source checks; `audio-*` decoder
context/fields beyond shown offsets unresolved; `PointerSlot`/`Owner` reference
counting full lifecycle unresolved; **no Tier-1 source rebuilds whole EXE**;
**no matching total = overall recovery; no behavioral-completion %**;
**no exact original compiler claim beyond pinned `MSVC 18.00.40629.0` for these
fragments**; historical `source_rebuild_verified=false` / `certified_matching_credit=0`
entries retained but superseded by ledger; `Decomp/native/exe-entry.S` tier-2 not
tier-1. ReRiff findings = leads only, no extra byte credit.

## Reproduction (Distrobox `development`, repo root; original untouched)

```sh
# Byte-progress for tier 1 + tier 2 assembly ledger (rebuilds fragments, checks no overlap/masking):
distrobox enter development -- make -C "$PWD/Decomp" \
  OUT=../build/decomp-container GAME="/path/to/unmodified/Game.exe" coverage test-draft -j2

# Strict whole-span byte comparison (0 identical / 1 different / 2 invalid; never asserts source rebuild):
build/decomp/reriff-match compare ORIGINAL.Game.exe SOURCE_BUILT.Game.exe out.json
build/decomp/reriff-match native-check ...            # per-fragment, no relocation masking

# Tier-1 certified MSVC2013 source rebuild + inspection (pinned toolchain on PATH):
#   Decomp/recovered/msvc/build.cmd OUTPUT_DIRECTORY   (matrix/binding/release/shader/wide_length + cycle_*.cpp)
c++ -std=c++20 -I Decomp Decomp/recovered/msvc/compare.cpp -lcrypto -o build/msvc-compare
build/msvc-compare ORIGINAL_EXE OBJECT_DIRECTORY BIN_DIRECTORY   # inspection only; awards no certification
```

Independent verification done for this page (re-runnable): `python3` re-read
`Game.exe`; size 8,635,392; SHA-256 `2d1af8a0…87a58e2`; for each of 105 entries
`orig[file_offset:file_offset+size]` SHA-256 == `code_sha256`; source file SHA-256
== `source_sha256`; no overlapping `[file_offset,+size)`; `sum(size)=5374`;
percentages `100*5374/8635392`, `100*5374/5421056`; match ledger
`certified_bytes=5374`, `certified_percent=0.06223226461520218`,
`certified_text_percent=0.09913197723838307`. (Not a full `reriff-match coverage`
re-run of pinned MSVC in this note; the checked-in receipts are that evidence.)

**See also:** [Research notes](Research); Tier 2 page [Research-tier2-matching-assembly](Research-tier2-matching-assembly);
Tier 3 page [Research-tier3-behavior-validated-source](Research-tier3-behavior-validated-source).
