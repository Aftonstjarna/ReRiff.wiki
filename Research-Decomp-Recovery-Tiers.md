> [Home](Home) · [Engine Internals, Rendering, and Decomp Tiers](Research#engine-internals-rendering-and-decomp-tiers) · Decomp Recovery Tiers

# Decomp Recovery Tiers

Reference definitions, strict byte ledgers, pinned toolchain settings, and the complete 105-function Tier-1 inventory for the `RiffRacer` (`decomp` branch) recovery project—kept strictly distinct across Tier 1, Tier 2, and Tier 3 without double counting.

| At a Glance | Details |
| :--- | :--- |
| **Category** | [Engine Internals, Rendering, and Decomp Tiers](Research#engine-internals-rendering-and-decomp-tiers) |
| **Verified Against** | Supported `Game.exe` (Steam depot 351991, build 1687655, manifest 8951408038967536554, 8,635,392 bytes, x86 PE32 mixed-mode C++/CLI, base `0x400000`, `.text` RVA `0x1000` raw size `5,421,056` / virtual `5,420,831`, SHA-256 `2d1af8a01ec6b1e3477ff6dbe4a44895828e2ac71449344fec9d7d99e87a58e2`; RSDS PDB `I:\Foam352\DAT\Game\ROMWinMemPC12\Game.pdb`, VS2013 linker `12.0`, Rich `225/229/222` build `40629`) |
| **Key Addresses / Symbols** | `verification/source-coverage.json` (Tier 1), `verification/coverage.json` (Tier 2), `elMatrix.scaleBy` (`0x458810`), `wsShader` (`0x5421B0`, `0x52F5B0`), `Decomp/matching.hpp` (`rr::matching::compare`), `Decomp/coverage.hpp` (`coverageForSpans`) |
| **Status** | Tier 1: `105` functions (`5,374` bytes = `0.06223226461520218%`); Tier 2: `812` spans (`179,851` bytes = `2.082719580072335%`); Tier 3: `0` matching bytes (systematic count unestablished) |

**Contents:** [Recovery Tier Ledger Summary](#recovery-tier-ledger-summary) · [Tier 1 Compiler-Built Matching Source](#tier-1-compiler-built-matching-source) · [Complete 105 Tier-1 Byte-Identical Functions](#complete-105-tier-1-byte-identical-functions) · [Tier 2 Matching Assembly](#tier-2-matching-assembly) · [Tier 3 Behavior-Validated Source](#tier-3-behavior-validated-source) · [Reproduction Commands](#reproduction-commands) · [See also](#see-also)

---

## Recovery Tier Ledger Summary

In `RiffRacer` (`decomp` branch), byte progress is tracked separately per tier. **Tier 1 and Tier 2 overlap and must never be added together**; neither represents overall recovery or port-completion percentage, and `whole_executable_compared` is `false`.

| Tier | Spans | Credited Bytes | Whole-File Fraction / % (`8,635,392`) | `.text` Bytes (`5,421,056` raw) | `.text` Fraction / % | `source_rebuild_verified` |
| :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| **1. Compiler-built matching source** | `105` functions | **5,374** | `5,374 / 8,635,392` (`0.06223226461520218%`) | `5,374` (all `.text`) | `5,374 / 5,421,056` (`0.09913197723838307%`) | `true` (per receipts) |
| **2. Matching assembly** (legacy ledger) | `812` spans (`all_registered_blocks_match=true`, `masked_bytes=0`) | **179,851** | `179,851 / 8,635,392` (`2.082719580072335%`) | `179,823` `.text` + `28` `.rdata` (`crt-scope`) | `179,823 / 5,421,056` (`3.3171212398469967%`) | `false` |
| **3. Behavior-validated source** (unmatched) | n/a | **0** matching bytes | not byte-identical | n/a | n/a | `false` |

*(Root `README.md` rounds Tier 1 to `0.06223%` / `0.09913%` and Tier 2 to `2.08272%` / `3.31712%`.)*

---

## Tier 1 Compiler-Built Matching Source

A function qualifies for Tier 1 (`verification/source-coverage.json`, `classification: compiler_built_matching_source`) only when its complete `.text` machine-code span is reproduced **byte-for-byte** (`masked_bytes=0`, no copied instruction bytes, no inline assembly or binary patching) via an independent, original-free sandbox rebuild (`source-only`) plus sampled differential behavior tests and source review. Bare binary equality (`rr::matching::compare`, which sets `source_rebuild_verified=false`) is insufficient without source-reconstruction certification.

- **Pinned toolchain & flags:** Native **MSVC `18.00.40629.0` (VS2013) `built by: REL`**, profile `O2-frame`, flags `/O2 /Oy- /GS- /GR- /EHsc /Zl /Gy /arch:SSE2 /fp:precise`, 32-bit x86 calling conventions (`thiscall`/`__fastcall`/`__cdecl`/`__vectorcall`) and `__declspec(noinline)` matching aid.
- **Certification receipts (`verification/source-certifications/`):** `100` `msvc-cycle-cycle-*` functions (`4,992` bytes) + `msvc-render-helpers-v1` (`4` scopes, `345` bytes; supersedes earlier `Decomp/recovered/msvc/comparison.json` pending entries without double counting) + `msvc-wide-length-v1` (`1` scope, `37` bytes) = **`5,374` bytes**.
- **Scope and limits:** `ui-matrix-scale` (`elMatrix.scaleBy`, MethodDef `0x06001651`, VA `0x458810..0x4588A2`) is the only verified original CLR symbol name; all other C++ scope and struct names (`wsShader`, `btBoxShape`, etc.) are inferred from 32-bit offsets (`volatile` preserves load/store ordering rather than claiming original source `volatile` usage; `unknown*`/`reserved`/`preserved` gaps remain unresolved). Proven only for the 105 isolated spans—unmasked FP traps, DAZ-on, invalid pointers, concurrency, Windows SEH unwinding (only normal-path `fs:[0]` test stubs exist in `Decomp/recovered/test_fs_*`), Linux 64-bit portability (32-bit ABI, fixed addresses such as `vtable=0x9fe7e0` and `VA 0x009F996C`), and whole-EXE linking remain outside Tier 1.

---

## Complete 105 Tier-1 Byte-Identical Functions

Sorted by original RVA from `verification/source-coverage.json` (each entry's `code_sha256` and `source_sha256` match unmodified `Game.exe` at `file_offset` with zero overlap):

| # | Scope (Ledger Name) | Original Location (`.text`) | Size | Recovered Source (`Decomp/recovered/msvc/`) | Observed Behavior |
|---:|---|---|---:|---|---|
| 1 | `shared-noop-pop4` | RVA `0x141C0`, VA `0x4141C0` | 3 | `cycle_shared_noop_pop4.cpp` | No-op member `void SharedNoop::ignore(void*) {}`; discards arg |
| 2 | `shape-serialization-size24` | RVA `0x15C10`, VA `0x415C10` | 6 | `cycle_shape_serialization_size24.cpp` | `int Shape::serializedSize() const` -> `24` |
| 3 | `narrow-storage-pointer` | RVA `0x16160`, VA `0x416160` | 12 | `cycle_narrow_storage_pointer.cpp` | `capacity>=16 ? heap : inline`; 16B inline; `length@0x10`, `capacity@0x14` |
| 4 | `narrow-set-length` | RVA `0x16700`, VA `0x416700` | 33 | `cycle_narrow_set_length.cpp` | `length=n; (capacity>=16?heap:inline)[n]=0` |
| 5 | `resource-reference-release` | RVA `0x1CD10`, VA `0x41CD10` | 18 | `release.cpp` | `if(p && --p->count==0) p->dispose(1)` (vtable slot 0; slot not cleared) |
| 6 | `record12-default-initialize` | RVA `0x1DB10`, VA `0x41DB10` | 35 | `cycle_record12_default_initialize.cpp` | `__fastcall(records,count)`: per 12B `first=0, sentinel=~0u, last=0`; null-checked |
| 7 | `block64-zero-initialize` | RVA `0x1E770`, VA `0x41E770` | 114 | `cycle_block64_zero_initialize.cpp` | Block64 ctor: 16 `volatile uint32` zeroed in order |
| 8 | `resource-table-acquire` | RVA `0x21DC0`, VA `0x421DC0` | 27 | `cycle_resource_table_acquire.cpp` | `acquire(index)`: `res=entries[index]; if(res) ++res->references; return {res}` |
| 9 | `pointer-slot-zero-construct` | RVA `0x223A0`, VA `0x4223A0` | 9 | `cycle_pointer_slot_zero_construct.cpp` | `PointerSlot::construct()` -> `value=0; return this` |
| 10 | `matrix3-identity-construct` | RVA `0x22650`, VA `0x422650` | 169 | `cycle_matrix3_identity_construct.cpp` | Matrix3 ctor: zero all 12 then `e[0]=e[4]=e[8]=1` (ordered `volatile`) |
| 11 | `matrix3-identity-initialize` | RVA `0x22700`, VA `0x422700` | 84 | `cycle_matrix3_identity_initialize.cpp` | 12 floats identity `e[0]=e[4]=e[8]=1`, rest `0` |
| 12 | `tree-iterator-increment` | RVA `0x22E20`, VA `0x422E20` | 79 | `cycle_tree_iterator_increment.cpp` | RB increment; nil noop; right->leftmost else parent while `node==parent->right` |
| 13 | `tree-rotate-left` | RVA `0x23180`, VA `0x423180` | 84 | `cycle_tree_rotate_left.cpp` | RB left rotate; `head->parent` root; nil-aware |
| 14 | `tree-rotate-right` | RVA `0x231E0`, VA `0x4231E0` | 88 | `cycle_tree_rotate_right.cpp` | RB right rotate; `head->parent` root; nil-aware |
| 15 | `tree-rightmost` | RVA `0x23240`, VA `0x423240` | 30 | `cycle_tree_rightmost.cpp` | Descend right while `!right->is_nil` |
| 16 | `tree-iterator-decrement` | RVA `0x235A0`, VA `0x4235A0` | 94 | `cycle_tree_iterator_decrement.cpp` | RB decrement; `sentinel->right`; left->rightmost; parent while `node==parent->left` |
| 17 | `utf16-terminated-length` | RVA `0x25BC0`, VA `0x425BC0` | 33 | `cycle_utf16_terminated_length.cpp` | `uint16` code units before NUL terminator |
| 18 | `byte-widen-terminated` | RVA `0x25C40`, VA `0x425C40` | 59 | `cycle_byte_widen_terminated.cpp` | `remaining=size_bytes>>1`; widens `uint8` to `uint16` up to `remaining<=1`; NUL-terminated |
| 19 | `record56-float44-less` | RVA `0x26EE0`, VA `0x426EE0` | 25 | `cycle_record56_float44_less.cpp` | `__cdecl(left,right)` -> `right->value > left->value` (`float@44` in 56B record) |
| 20 | `matrix-column3-extract` | RVA `0x26FA0`, VA `0x426FA0` | 43 | `cycle_matrix_column3_extract.cpp` | `Vector3{x=e[c], y=e[c+4], z=e[c+8], w=0}`; `float[16]` |
| 21 | `matrix64-copy` | RVA `0x26FD0`, VA `0x426FD0` | 50 | `cycle_matrix64_copy.cpp` | `Matrix64::operator=`; 64B `float[16]`; unaligned; returns `*this` |
| 22 | `record48-zero-copy-construct` | RVA `0x27010`, VA `0x427010` | 123 | `cycle_record48_zero_copy_construct.cpp` | Record48 copy-ctor: zero 12 words (`volatile` ordered) then `*this=source` |
| 23 | `dispatcher-manifold-array-pointer` | RVA `0x27090`, VA `0x427090` | 4 | `cycle_dispatcher_manifold_array_pointer.cpp` | Returns `manifolds@0x14` |
| 24 | `dispatcher-manifold-index` | RVA `0x270A0`, VA `0x4270A0` | 16 | `cycle_dispatcher_manifold_index.cpp` | `manifold(index)` -> `manifolds[index]` (`@0x14`) |
| 25 | `ray-callback-filter-test` | RVA `0x270E0`, VA `0x4270E0` | 38 | `cycle_ray_callback_filter_test.cpp` | `needsCollision(proxy)` -> `(proxy->group&mask)!=0 && (proxy->mask&group)!=0` (`@4/6`, `@12/14`) |
| 26 | `convex-callback-filter-test` | RVA `0x27110`, VA `0x427110` | 38 | `cycle_convex_callback_filter_test.cpp` | `accepts(other)` -> `(mask&other->group)!=0 && (group&other->mask)!=0` (`uint16 @4/@6`) |
| 27 | `record40-copy-assign` | RVA `0x34320`, VA `0x434320` | 70 | `cycle_record40_copy_assign.cpp` | `Record40::operator=`: 10 `uint32` ordered copy; returns `*this` |
| 28 | `record12-zero-initialize` | RVA `0x37ED0`, VA `0x437ED0` | 35 | `cycle_record12_zero_initialize.cpp` | `__fastcall(records,count)`: per 12B record `3x uint32 = 0`; null-checked |
| 29 | `vector3-dot-sse` | RVA `0x383E0`, VA `0x4383E0` | 46 | `cycle_vector3_dot_sse.cpp` | `__vectorcall`; `y*oy + x*ox + z*oz` |
| 30 | `matrix-row-pointer` | RVA `0x38410`, VA `0x438410` | 15 | `cycle_matrix_row_pointer.cpp` | `&rows[index]`; `float[4][4]` |
| 31 | `matrix48-initialize-basis` | RVA `0x38420`, VA `0x438420` | 84 | `cycle_matrix48_initialize_basis.cpp` | 48B; `values[0]=values[5]=values[10]=1`, rest `0` |
| 32 | `matrix64-initialize-basis` | RVA `0x38480`, VA `0x438480` | 112 | `cycle_matrix64_initialize_basis.cpp` | 64B; `e[0]=e[5]=e[10]=1`, rest `0` incl. `[12..15]` |
| 33 | `object-field78-present` | RVA `0x38530`, VA `0x438530` | 9 | `cycle_object_field78_present.cpp` | `field78 != 0` (`uint32 @0x78`) |
| 34 | `convex-internal-shape-scaling-pointer` | RVA `0x38820`, VA `0x438820` | 4 | `cycle_convex_internal_shape_scaling_pointer.cpp` | `ConvexInternalShape::scalingPointer()` -> `&localScaling` (`@0xC`) |
| 35 | `convex-internal-shape-set-margin` | RVA `0x38830`, VA `0x438830` | 17 | `cycle_convex_internal_shape_set_margin.cpp` | `setMargin(float)` writes `@0x2C` |
| 36 | `convex-internal-shape-margin` | RVA `0x38850`, VA `0x438850` | 4 | `cycle_convex_internal_shape_margin.cpp` | `getMargin() const` -> float `@0x2C` |
| 37 | `convex-internal-shape-serialized-size` | RVA `0x38860`, VA `0x438860` | 6 | `cycle_convex_internal_shape_serialized_size.cpp` | `calculateSerializeBufferSize() const` -> `52` |
| 38 | `box-shape-count-six` | RVA `0x38D00`, VA `0x438D00` | 6 | `cycle_box_shape_count_six.cpp` | `BoxShape::count() const` -> `6` |
| 39 | `box-shape-vertex-count` | RVA `0x38D10`, VA `0x438D10` | 6 | `cycle_box_shape_vertex_count.cpp` | `BoxShape::vertex_count() const` -> `8` (vtable slot `0x50`) |
| 40 | `box-shape-edge-count` | RVA `0x38D20`, VA `0x438D20` | 6 | `cycle_box_shape_edge_count.cpp` | `BoxShape::edgeCount() const` -> `12` (vtable slot `+0x54`) |
| 41 | `box-shape-name` | RVA `0x39080`, VA `0x439080` | 6 | `cycle_box_shape_name.cpp` | `BoxShape::name() const` -> static string at VA `0x009F996C` |
| 42 | `shape-scaled-margin` | RVA `0x391C0`, VA `0x4391C0` | 7 | `cycle_shape_scaled_margin.cpp` | `margin * scale` (`scale@0xC`, `margin@0x18`) |
| 43 | `four-record20-initialize` | RVA `0x39220`, VA `0x439220` | 103 | `cycle_four_record20_initialize.cpp` | `4x20B` records: `enabled=1, third=0, first=0, second=0`; untouched `@0/pad`; returns `this` |
| 44 | `triangle-info-map-serialized-size` | RVA `0x393E0`, VA `0x4393E0` | 6 | `cycle_triangle_info_map_serialized_size.cpp` | `TriangleInfoMap::calculateSerializeBufferSize() const` -> `72` |
| 45 | `owner-handle5c-acquire` | RVA `0x3F250`, VA `0x43F250` | 28 | `cycle_owner_handle5c_acquire.cpp` | `handle@0x5C`: `*out=handle; if(handle) ++*(uint*)(handle+handle->offsets[1]+4); return out` |
| 46 | `narrow-end-pointer` | RVA `0x40A60`, VA `0x440A60` | 41 | `cycle_narrow_end_pointer.cpp` | `*result=(capacity>=16?heap:inline)+length; return result` |
| 47 | `visual-colour-set` | RVA `0x42F50`, VA `0x442F50` | 130 | `cycle_visual_colour_set.cpp` | Colour `@0x90`: if any RGBA differs, copy 4 + `flags |= 0x100` (`volatile @0x1A0`) |
| 48 | `secondary-interface-offset-16c-get` | RVA `0x4F0C0`, VA `0x44F0C0` | 7 | `cycle_secondary_interface_offset_16c_get.cpp` | Secondary interface `@+0x10`: returns title `@secondary+0x16C` |
| 49 | `secondary-interface-offset-26c-get` | RVA `0x4F0D0`, VA `0x44F0D0` | 7 | `cycle_secondary_interface_offset_26c_get.cpp` | Returns `this+0x26C` |
| 50 | `wide-set-length` | RVA `0x4FAB0`, VA `0x44FAB0` | 37 | `wide_length.cpp` | UTF-16 SSO8 (`capacity>=8` heap); `length=v; [v]=0` |
| 51 | `node-chain-terminal-vector` | RVA `0x57F70`, VA `0x457F70` | 35 | `cycle_node_chain_terminal_vector.cpp` | Walk `next@0x1C0` chain to end; return `node->vector` (`vector[4]@0x1B0`) |
| 52 | `pointer-slot-range-zero-initialize` | RVA `0x58100`, VA `0x458100` | 21 | `cycle_pointer_slot_range_zero_initialize.cpp` | `__fastcall(first,count)`: per `uint32` slot `if(first)*first=0; ++first` |
| 53 | `ui-matrix-scale` | RVA `0x58810`, VA `0x458810` | 146 | `matrix.cpp` | CLR `elMatrix.scaleBy` (`0x06001651`): `f0..2*X, f3..5*Y, f6..8*Z`, `f9..11` unchanged |
| 54 | `matrix3-copy-storage` | RVA `0x67E10`, VA `0x467E10` | 61 | `cycle_matrix3_copy_storage.cpp` | Copy `3x4 = 12` floats (`float[3][4]`) |
| 55 | `convex-hull-shape-serialized-size` | RVA `0x7CD30`, VA `0x47CD30` | 6 | `cycle_convex_hull_shape_serialized_size.cpp` | `btConvexHullShape::calculateSerializeBufferSize() const` -> `68` |
| 56 | `convex-hull-vertex-edge-count` | RVA `0x7D1C0`, VA `0x47D1C0` | 4 | `cycle_convex_hull_vertex_edge_count.cpp` | Returns `vertex_edge_count@0x5C` |
| 57 | `convex-hull-edge-without-margin` | RVA `0x7D1D0`, VA `0x47D1D0` | 171 | `cycle_convex_hull_edge_without_margin.cpp` | `edge(i,a,b)`: `count@0x5C, points@0x64, scaling@0xC`; `a=pts[i%n]*scale, b=pts[(i+1)%n]*scale`, `w=0` |
| 58 | `convex-hull-vertex-without-margin` | RVA `0x7D280`, VA `0x47D280` | 84 | `cycle_convex_hull_vertex_without_margin.cpp` | `vertexWithoutMargin(i,out)`: `pts[i]` stride 16 `@0x64` scaled by `scaling` (`w=0`) |
| 59 | `sphere-support-without-margin` | RVA `0x7D530`, VA `0x47D530` | 37 | `cycle_sphere_support_without_margin.cpp` | `supportWithoutMargin(res,dir)` writes `(0,0,0,0)` |
| 60 | `sphere-batched-support-without-margin` | RVA `0x7D560`, VA `0x47D560` | 54 | `cycle_sphere_batched_support_without_margin.cpp` | Zeroes `count` `Vector4`s |
| 61 | `compound-shape-scaling-pointer` | RVA `0x7D8B0`, VA `0x47D8B0` | 4 | `cycle_compound_shape_scaling_pointer.cpp` | `&localScaling` (`shapeState[0x4C]`) |
| 62 | `compound-shape-set-margin` | RVA `0x7D8C0`, VA `0x47D8C0` | 17 | `cycle_compound_shape_set_margin.cpp` | `setMargin(float)` writes `@0x48` |
| 63 | `compound-shape-margin` | RVA `0x7D8E0`, VA `0x47D8E0` | 4 | `cycle_compound_shape_margin.cpp` | `getMargin() const` -> float `@0x48` |
| 64 | `script-frame-current-line` | RVA `0x85CD0`, VA `0x485CD0` | 67 | `cycle_script_frame_current_line.cpp` | If `type!=6` or flag->`-1`; rebase `pc`; `index=((pc-start)>>2)-1`; returns `lines[index]` or `0` |
| 65 | `owner-slot58-acquire` | RVA `0x8FC70`, VA `0x48FC70` | 28 | `cycle_owner_slot58_acquire.cpp` | `slot@0x58`: `*out=obj; if(obj) ++*(uint*)((uchar*)obj+obj->virtualBaseOffsets[1]+4); return out` |
| 66 | `nested-primary-record-count` | RVA `0x90E50`, VA `0x490E50` | 14 | `cycle_nested_primary_record_count.cpp` | `primary@0x20 ? primary->count@8 : 0` |
| 67 | `nested-record-count` | RVA `0x90E60`, VA `0x490E60` | 14 | `cycle_nested_record_count.cpp` | `nested@0x44 ? nested->count@0x14 : 0` |
| 68 | `nested-record-pair-copy` | RVA `0x90E70`, VA `0x490E70` | 63 | `cycle_nested_record_pair_copy.cpp` | If `nested@0x44`, copies `second` and `first`, returns `true`, else `false` |
| 69 | `handle-record-flag10-present` | RVA `0x99E40`, VA `0x499E40` | 18 | `cycle_handle_record_flag10_present.cpp` | `record && record->flag10 != 0` (`byte @0x10`) |
| 70 | `record28-erase-range` | RVA `0xB2480`, VA `0x4B2480` | 116 | `cycle_record28_erase_range.cpp` | `erase(first,last)` 28B records; shifts tail or collapses `end=begin`; returns `first` |
| 71 | `record48-copy-retain` | RVA `0xB4310`, VA `0x4B4310` | 110 | `cycle_record48_copy_retain.cpp` | Copies 4 retained ptrs (`++references`) + 8 `uint32`; returns `this` |
| 72 | `script-table-choose-array-capacity` | RVA `0xF0370`, VA `0x4F0370` | 104 | `cycle_script_table_choose_array_capacity.cpp` | Histogram doubled caps; picks cap where `occupied > cap/2`; sets `*total` |
| 73 | `script-stack-relocate-pointers` | RVA `0xF4E60`, VA `0x4F4E60` | 142 | `cycle_script_stack_relocate_pointers.cpp` | Rebases `top`, open `Upvalue->value`, `frames[0..current]` `top/base/function`, `base` by `stack-oldStack` |
| 74 | `controller-indexed-float-get` | RVA `0xF8180`, VA `0x4F8180` | 14 | `cycle_controller_indexed_float_get.cpp` | `float@0x38 + 4*index` (`values[2]@0x38/0x3C`, no bounds check) |
| 75 | `record68-copy-construct` | RVA `0x109EF0`, VA `0x509EF0` | 98 | `cycle_record68_copy_construct.cpp` | Record68 copy-ctor: 13 `uint32` + `Tail{4}` ordered copy |
| 76 | `u32-vector-growth-capacity` | RVA `0x10DFE0`, VA `0x50DFE0` | 56 | `cycle_u32_vector_growth_capacity.cpp` | `uint32` vector `1.5x` growth (`cap += cap/2`, cap overflow `0x3FFFFFFF`) |
| 77 | `shader-boolean-callback` | RVA `0x110EC0`, VA `0x510EC0` | 19 | `cycle_shader_boolean_callback.cpp` | `enabled=(*value!=0)` (`bool@0x14`) |
| 78 | `resource-index-acquire` | RVA `0x111E90`, VA `0x511E90` | 46 | `cycle_resource_index_acquire.cpp` | Bounds-checked `++references[index]; return begin[index]` |
| 79 | `nested-resource44-count` | RVA `0x112C80`, VA `0x512C80` | 14 | `cycle_nested_resource44_count.cpp` | `resource@0x44 ? resource->count@0x1C : 0` |
| 80 | `shader-binding-cleanup` | RVA `0x12F5B0`, VA `0x52F5B0` | 67 | `binding.cpp` | `wsShader` cleanup: `280` cols x `6` tables stride `0x460` base `+0xE1C`; non-null -> vtable slot 4 (`+0x10`) |
| 81 | `shader-slot-select` | RVA `0x1301B0`, VA `0x5301B0` | 69 | `cycle_shader_slot_select.cpp` | `slots@+0xE18[230]`; `first_override@+0x2862 -> [228]`, `second@+0x2863 -> [229]`, else `[index]` |
| 82 | `device-indexed-handle-select` | RVA `0x136320`, VA `0x536320` | 25 | `cycle_device_indexed_handle_select.cpp` | `usePrimary@3 ? primary[selectedIndex]@4 : alternate[selectedIndex]` |
| 83 | `record88-copy-construct` | RVA `0x142120`, VA `0x542120` | 142 | `cycle_record88_copy_construct.cpp` | Record88 copy-ctor: 22 `uint32` ordered copy |
| 84 | `shader-base-ctor` | RVA `0x1421B0`, VA `0x5421B0` | 114 | `shader.cpp` | `wsShader` base ctor: `vtable=0x9fe7e0`; clears `0xC..0x38, 0x44, 0x50, 0x54` |
| 85 | `record24-growth-capacity` | RVA `0x143310`, VA `0x543310` | 73 | `cycle_record24_growth_capacity.cpp` | 24B records `1.5x` growth (`0x0AAAAAAA` overflow check) |
| 86 | `resource-record24-construct` | RVA `0x1436C0`, VA `0x5436C0` | 44 | `cycle_resource_record24_construct.cpp` | 24B ctor: `fields[0..2]=0, fields[3]=~0u, fields[4..5]=0` |
| 87 | `simplex-result-reset` | RVA `0x146100`, VA `0x546100` | 42 | `cycle_simplex_result_reset.cpp` | `SimplexResult::reset()`: `valid=0; weights[4]=0; status&=0xfff0` |
| 88 | `record-pointer-stack-recycle` | RVA `0x148B30`, VA `0x548B30` | 40 | `cycle_record_pointer_stack_recycle.cpp` | Pops `src` into `recycled[4]@344` (`count@352`) |
| 89 | `collision-face-list-unlink` | RVA `0x149780`, VA `0x549780` | 41 | `cycle_collision_face_list_unlink.cpp` | `__fastcall(list,face)`: unlinks doubly-linked face (`prev@0x30, next@0x34`); `--count@4` |
| 90 | `script-remove-active-locals` | RVA `0x157510`, VA `0x557510` | 57 | `cycle_script_remove_active_locals.cpp` | `while(active>target){ --active; locals[indices[active]].end=position; }` |
| 91 | `input-pointer-get` | RVA `0x15B470`, VA `0x55B470` | 55 | `cycle_input_pointer_get.cpp` | `x@0x23C, y@0x240, disabled@0x246`: returns `(0,0)` if disabled else `(x,y)` |
| 92 | `flag-selected-product` | RVA `0x15D190`, VA `0x55D190` | 36 | `cycle_flag_selected_product.cpp` | `flags@0x6CEC`: `(flags&0x4000) ? (base*mult)<<2 : base*ordinary*mult` |
| 93 | `buffer-pack-high-three-bytes` | RVA `0x15D1C0`, VA `0x55D1C0` | 66 | `cycle_buffer_pack_high_three_bytes.cpp` | In-place drops every 4th byte (first of 4); updates size |
| 94 | `record52-default-initialize` | RVA `0x168200`, VA `0x568200` | 93 | `cycle_record52_default_initialize.cpp` | `value=-1.0f, reserved[6]=0, index=-1, flags=0, scale[4]={1,1,1,1}` |
| 95 | `audio-unity-arrays-initialize` | RVA `0x18A120`, VA `0x58A120` | 56 | `cycle_audio_unity_arrays_initialize.cpp` | `state@0x2448=0`; fills 64 floats (`values[0]` & `[32]`) with `1.0f` |
| 96 | `audio-decoder-metadata-clear` | RVA `0x18B220`, VA `0x58B220` | 148 | `cycle_audio_decoder_metadata_clear.cpp` | `metadataPresent@0x6F70=0`; clears 14 `volatile uint32` in order `0,1,2,3,4,5,7,6,9,8,11,10,13,12` |
| 97 | `audio-stream-query-position` | RVA `0x18DC90`, VA `0x58DC90` | 41 | `cycle_audio_stream_query_position.cpp` | `position@0x6D44, flags@0x6D50`: if `flags&8`, `buffered@0x6D8C + base@0x6D88` |
| 98 | `audio-bitstream-read16` | RVA `0x18EAB0`, VA `0x58EAB0` | 77 | `cycle_audio_bitstream_read16.cpp` | `bitOffset@0x4D4C, cursor@0x4D50`: 24-bit BE shift/advance, returns 16 bits |
| 99 | `audio-resample-phase-at-count` | RVA `0x1908D0`, VA `0x5908D0` | 63 | `cycle_audio_resample_phase_at_count.cpp` | Advances `phase` from `0x4000` by `step*rate` mod `0x8000` for `count` steps |
| 100 | `audio-index-compact-even` | RVA `0x1960B0`, VA `0x5960B0` | 58 | `cycle_audio_index_compact_even.cpp` | If `count>=2`, `stride*=2, count>>=1`, compacts `entries[i]=entries[2*i]` |
| 101 | `record12-capacity-growth` | RVA `0x1A95F0`, VA `0x5A95F0` | 72 | `cycle_record12_capacity_growth.cpp` | 12B records `1.5x` growth (`0x15555555` overflow check) |
| 102 | `record6-capacity-growth` | RVA `0x1A9680`, VA `0x5A9680` | 70 | `cycle_record6_capacity_growth.cpp` | 6B records `1.5x` growth (`0x2AAAAAAA` overflow check) |
| 103 | `stream-append-u16-be` | RVA `0x1CC7A0`, VA `0x5CC7A0` | 36 | `cycle_stream_append_u16_be.cpp` | Appends `uint16` big-endian to `buffer@8` at `position@0x10` |
| 104 | `pe-section-lookup` | RVA `0x4F9A30`, VA `0x8F9A30` | 67 | `cycle_pe_section_lookup.cpp` | Walks PE section table for RVA in `[start, start+vsize)` |
| 105 | `pe32-image-validate` | RVA `0x4F9B40`, VA `0x8F9B40` | 49 | `cycle_pe32_image_validate.cpp` | Checks `MZ` (`0x5A4D`), `PE` (`0x4550`), optional magic `0x10B` (`PE32`) |

---

## Tier 2 Matching Assembly

Tier 2 (`verification/coverage.json`, `Decomp/native_blocks.hpp`, `Decomp/native/*.S`) covers assembly source that reassembles (`GNU as --32` + `objcopy`) byte-identically against original spans with zero masked bytes, no copied binary blobs, and no overlap. Because assembly transcription alone leaves `source_rebuild_verified=false`, Tier 2 is reference evidence rather than Tier-1 C++ recovery.

- **Composition (`812` spans = `811` `nativeBlocks()` + `1` `exe-entry`):**
  - `exe-entry` (`0x4FD6D0`, `6` bytes, `jmp [0x92D690]` -> `mscoree!_CorExeMain`, `make -C Decomp test-entry`).
  - Startup and frame recovery (`30,522` bytes = `30,382` code/padding + `140` data, including `crt-scope` `28` bytes in `.rdata` at file offset `7,983,552`, inside `.rdata` raw `@5422080` size `2,574,848`; see [Engine Startup, Frame, and Workers](Research-Engine-Startup-Frame-and-Workers)).
  - Five UTF-16 string helpers (`+338` mechanically transcribed reference bytes: move construction, storage transfer `0x44F890` which empties source after transferring ownership, destruction, terminated-pointer assignment, and `0x44FAB0` `wide-set-length`—note `0x44FAB0` also has separate Tier-1 MSVC certification `+37` bytes and is never added across tiers).
  - Reviewed native blocks covering buffer allocation, resource cleanup, window frames, shader management, collision, script VM, audio, workers, UI/sprites, archives, and PE helpers (`Decomp/draft_assembly.cpp` / `test-draft` output never earns credit without review).

---

## Tier 3 Behavior-Validated Source

Tier 3 covers readable, buildable C/C++/Rust recovered from original IL/Ghidra/disassembly evidence and validated against original behavior on sampled test cases (recording inputs, outputs, side effects, tolerances, and untested paths), compiling to different machine code (`source_rebuild_verified=false`, `0` matching bytes).

- **Unmatched render helpers (`Decomp/recovered/render_helpers.cpp/.hpp`):** GCC i386 `-O0` (`-mno-fast-math`, scalar SSE2) freestanding variants:
  - `elMatrix.scaleBy` (`0x06001651`, ref `146` bytes at `0x458810..0x4588A2`, GCC `148` bytes): `5,896` matrix cases (`225` edges + `512` random x `4` rounding x `2` FTZ, full `MXCSR` check; `-O2` commutes NaN multiply on `0x7fc12345` * `0xffc54321`, whereas `-O0` passes). Separate Tier-1 MSVC variant in `matrix.cpp`.
  - `wsShader` base ctor (`0x5421B0..0x542222`, ref `114` bytes, GCC `103` bytes): `1,024` random preexisting buffers. Separate Tier-1 MSVC variant in `shader.cpp`.
  - `wsShader` binding callbacks (`0x52F5B0..0x52F5F3`, ref `67` bytes, GCC `102` bytes): `5` scenarios (empty, sparse, full, aliased, mutating-future). Separate Tier-1 MSVC variant in `binding.cpp`.
  - *(Running `reriff-match native-check` on unmatched GCC variants rejects wrong byte lengths with exit code `2` and writes no comparison JSON.)*
- **FLAC PCM conversion (`Decomp/recovered/flac-pcm/`):** Channel-0 signed-16-bit-to-float conversion slice validated exhaustively across all 16-bit values and block lengths under MSVC2013 (`Decomp/native/FLAC-ANALYSIS-RATE.md`); full FLAC decoder and resampler source remain unrecovered.
- **Managed & C++ subsystem recoveries:** `Decomp/recovered/managed/` (`analysis_volume`, `feature_matrix`, `rhythm`, `sbic_sections`, `volume_bars`), `Decomp/recovered/batches/source-*` (e.g., `source-81` wide-string char append, `source-86` shader-pair creation with partial-failure cleanup), and `rhythm`/`sbic`/`volume`/`volume-bars`/`degara`/`feature-matrix`.
- **Original exact IL baseline (`Decomp/matching.hpp` `baseline`, `original-il/0xTOKEN.cil`):** Preserves `6,224` MethodDef rows: `5,720` exact IL bodies (tiny/fat headers, alignment, exception sections, per-body SHA-256), `502` native MethodDefs of unresolved extent, and `2` rows with no body RVA—classified as original evidence preservation rather than source reconstruction.

---

## Reproduction Commands

Run inside the `development` Distrobox from the `RiffRacer` checkout (`Game.exe` untouched):

```sh
# Tier 1 + Tier 2 byte-progress ledger (rebuilds fragments, verifies no overlap or masking)
distrobox enter development -- make -C "$PWD/Decomp" \
  OUT=../build/decomp-container GAME="/path/to/unmodified/Game.exe" coverage test-draft -j2

# Strict span comparison (exit 0 identical / 1 different / 2 invalid)
build/decomp/reriff-match compare ORIGINAL.Game.exe SOURCE_BUILT.Game.exe out.json
build/decomp/reriff-match native-check ...

# Tier 1 MSVC2013 source inspection (requires pinned MSVC on PATH)
#   Decomp/recovered/msvc/build.cmd OUTPUT_DIRECTORY
c++ -std=c++20 -I Decomp Decomp/recovered/msvc/compare.cpp -lcrypto -o build/msvc-compare
build/msvc-compare ORIGINAL_EXE OBJECT_DIRECTORY BIN_DIRECTORY

# Tier 3 GCC i386 render helpers and original IL baseline
distrobox enter development -- make -C "$PWD/Decomp/recovered" \
  OUT="$PWD/build/source-first-render" GAME="/path/to/preserved/Game.exe" \
  MATCHER="$PWD/build/decomp-container/reriff-match" check-reference test
build/decomp/reriff-match baseline ORIGINAL.Game.exe analysis/matching-decomp
```

---

## See also

- [Home](Home)
- [Research Index](Research)
- [Decomp Overview](Developer-Decomp)
- [Engine Startup, Frame, and Workers](Research-Engine-Startup-Frame-and-Workers)
- [BPM, Difficulty, and Track Generation](Research-BPM-Difficulty-and-Track-Generation)
- [Track Strips and Rendering](Research-Track-Strips-and-Rendering)
