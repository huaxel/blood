# FFI, C ABI and WebAssembly

`extern service`, `@export`/`@c_fn`, `std.os.Libc` need `ffi: Ffi { symbols: [...] }` (exact/trailing `*`; `Libc` alone: `Ffi {}`). List Obj-C selectors/classes, `"_Block_copy"` (`@objc_block`), `"@indirect"` (not matched by `*`). External FFI deps need `Dep { allow_ffi: true }` or root `Grant { via, source, allow_ffi: true }`; callbacks in `allow_callbacks`. With `allow_ffi`, `main`/tests `provide` a direct dep's service without `ffi`.

`Ffi.{common,macos,linux,windows}` `Link`s: `c_sources`, `include_dirs`, `c_flags`, `libs`, `lib_dirs`, `frameworks`, `ld_flags`. Prebuilt: `Ffi.archives: [Archive { target, url, sha256 }]` (canonical target: short name or Linux musl triple; `https://` `.tar.gz`/`.zip`, no userinfo/query/frag/`\`/space/ctrl; lowercase 64-hex SHA-256; non-empty fails link if target missing). Fetched lazily (or `blood pkg fetch`: host only, needs `package.lock`; downloads blocked by `--offline`/`--frozen`/`BLOOD_OFFLINE=1`) into `v1/pkgs/native/<sha256>/` (`BLOOD_PKG_CACHE` replaces `v1/pkgs`), verified, no symlinks/`..`, wires `include/`, `lib/`. Native `ld_flags`: `-pthread`, `-L<dir>` (no space; in-pkg `vendor/lib`/system), `-Wl,-rpath,<dir>` (system only: `/usr/lib`, `/usr/local/lib`, `/opt/homebrew/lib`); `windows`: `-Wl,/SUBSYSTEM:WINDOWS`, `-Wl,/DELAYLOAD:<name>.dll` (bare ASCII, <=64 B; links `delayimp`). macOS: `-Wl,-rpath,@loader_path/lib` loads sibling `lib/`; Linux `$ORIGIN` refused.

## Imports: `extern service`

`extern service S { fn op(p: T) -> R = "c_symbol" }`. `shareable extern service` for workers (thread-safe C only).

- `x: [T]`/`mut x: [T]`: `(ptr, size_t)`. `@ptr` on either or `Option<[T]>`: flat `T *` (`.None`=`NULL`).
- Flat `@repr(C)` structs/tagged enums: `s: S` `const S *`, `mut s: S` `S *`, `move s: S` by value (`NSRange`); `@repr(transparent)` by value unless `mut`; returns by value (`@export` too).
- Scalar out-params: `mut x: T` passes non-null `T *` (no `std.Unsafe`) for ints, floats, `bool`, and non-generic, non-linear, non-overaligned fieldless `@repr(uN|iN)`/`@repr(C, uN|iN)` enums (`@export` too). Imports lend a stack copy (written back on success); `@export` checks `NULL`, disjointness, enum tags on entry. `Option<T>` refused for scalars/fieldless enums: `Option<MutPtr<T>>` for nullable, `MutPtr<T>` for raw/aliased/C-retained non-null `T *`. Target-width ints (`CSize`): `mut` on imports only, not `MutPtr` pointees.
- Buffers free after last use even if C holds ptr; pin: `defer keep(v)` (`fn keep<T>(_v: T) {}`).
- `std.ffi.CStr`: NUL-terminated `const char *`; `c"..."` static; `from_str`/`from_bytes` need `std.mem.Arena`, fail `std.Malformed` on NUL.
- `fails { std.os.Errno }`: `< 0` fails with errno.
- `std.ffi.{Ptr, MutPtr}`: `from_raw`/`read`/`write`/arith need `std.Unsafe` (local `ffi`); `raw`/`null`/`is_null` don't. `CSize.from_u64`/`to_u64`.
- `@indirect fn op(fp: u64, p: T) -> R`: no `= "sym"` or varargs; calls `fp` (`0` traps; wasm32 also traps if `fp > std.u32.MAX`). Provide beside or inside `std.Unsafe`: `provide { std.Unsafe, S } { ... }` (local `ffi`: root pkg's `main` matching manifest `entry` when set, test, or needs-free non-`signal_safe` export).
- Handles (C ptrs/`@objc`/`@objc_super`; `@objc_class` no `Option`): `@repr(transparent) struct H { priv raw: u64 }` (`priv` required; `pkg/objc`, 1-`priv`-variant `u64` enum). `NULL`/`nil` traps `assertion_failed`; use `Option<H>`.
- `@objc_block("once"|"repeatable") fn mk(f: A -> R) -> objc.ObjcBlock<fn(A) -> R>` (`OnceBlock` for `"once"`, no `fails`): closure param, `fn(...)` type arg. Linear 64-bit Darwin heap block; release: `objc.block_release`/`once_block_release` (`BlockSys`, `DarwinBlockRuntime`); `"once"` traps on reuse. Captures copyable (`"once"` also moves owned; no borrows/`mut`/`linear`/pinned/atomics/align>16); may run off-thread.

## Exports: `@export`, `@c_fn`

`@export("f") pub fn f(s: [u8], mut e: [u8]) -> i32`: non-generic, no `fails`, `needs` only non-`@indirect` `extern service`s. Needs-free (non-fetched pkg) can `provide { L }` (outer `std.Unsafe` if needed). Only same-pkg `main`/tests/needs-free exports can call it; share via plain `fn`.

- `[T]`/`mut [T]`: `(ptr, size_t)`; `(NULL, 0)` empty, `(NULL, n>0)` traps; `mut` disjoint. No slice returns: `Ptr<u8>` + `mut u32`, or pack `u64`.
- Signal handlers: `@c_fn` with `signal_safe: true`.
- `NULL` `CStr`/`Ptr`/`MutPtr`/struct traps on entry (wasm32 too); nullable: `Option<Ptr<T>>` (`MutPtr`, `CStr`). Entry traps on `bool`>1 or bad enum tags in structs/arrays/slices (padding ignored; scalar `mut bool` normalizes), incl. `mut S`/`mut [S]`/`mut E` even if overwritten (zero-init, or return `S`). Native `staticlib`/`cdylib` (not `signal_safe`) return 0 on trap; check `blood_last_trap_code()` at once, same thread (0=ok).
- No mutable globals: pass caller `mut s: S` (flat `@repr(C)`)/`mut [u8]`, or store `std.Storable` in `std.hot` behind opaque `u64` (no `std.Unsafe`): `try_box_new` (thread-pinned)/`try_box_new_shared` (`std.Portable`, cross-thread exclusive) -> `Result<u64, T>`; `try_with_box`/`try_with_box_mut`, or `try_box_take`/`try_box_put` for services (`try_box_claim` splits `Busy`/`Invalid`); free: `try_box_drop` (`try_box_into_inner` for `linear` `T`).

## `abi.C`, `bind.Pack`

ABI: `@repr(C)` structs/unions, `@repr(C, uN|iN)` payload enums. Union fields share offset 0; writing inaccessible `priv` fields/variants needs `std.Unsafe`.

```blood
@repr(C) @derive(abi.C, Copy)
pub struct Quad {
    rect: simd<f32, 4>
    color: u32
}
```

- `abi.C.c_decl(Option<Quad>.None)` -> C11; `abi.c_header("TYPES_H", [d1, d2])` joins.
- `@derive(abi.C)` on non-generic `fn`/`extern service` -> `C_for_<name>() -> str` (`@export` name).
- `@derive(bind.Pack)`: `v.pack(mut out)`, `bind.reader(b)?`, `bind.Pack.unpack(b, mut r)?`, `bind.finished(b, r)?`.

## Builds (`blood build`)

- `PKG --emit cdylib --emit-header out.h -o lib.so`: shared lib, hidden rt.
- `PKG --emit staticlib --target ios-arm64 -o lib.a`: Apple arm64/slice, Linux x86-64/arm64, Android (`android-arm64`). Bundles `lib_dirs` `.a`.
- `app.tick --dev --emit dylib --state-type app.State -o t.dylib`: hot-reload (`--export-rt` host).
- Apple: `ios`/`tvos`/`visionos`/`watchos` + `-arm64`/`-sim-arm64`, `maccatalyst-arm64`. SDKs: `BLOOD_IOS_SDK`, `BLOOD_XROS_SIMULATOR_SDK`, etc.
- `--emit-header` roots `@export`s; declares `blood_thread_enter`/`leave`, `blood_last_trap_code`/`msg`, `blood_cdylib_last_trap`. Native `--rt-prefix NAME` (unique, non-`blood`) renames, hides `staticlib` internals.

## GPU kernels

`@kernel("k_saxpy") pub fn saxpy(x: u64, y: u64, a: f32, n: i32) { ... }` marks a top-level
device kernel for `--target amdgcn-amd-amdhsa --cpu gfx1151` (`@kernel` without an argument
uses the function name). Leading `u64` parameters are buffer bindings, passed as global
(`addrspace(1)`) pointer kernel arguments and reconstructed as the base addresses the body sees;
remaining parameters are scalar kernel arguments. The kernel returns `()`, takes no `fails` and
is held to bare-entry rules (no `@budget`, `provide`, arena, scope, `fork`/`all`/`race`, or
host `extern service`). Put `@overflow(wrap)` on the kernel and on every device helper it
calls: checked arithmetic in helpers emits overflow traps that bloat GPU code and raise
register pressure. Kernel packages must declare `ffi: Ffi {}` in `package.blood`; `@kernel` and
`@device` are rejected without it.

`std.gpu` provides `tid()`, `ntid()`, `bid_x()`/`bid_y()`/`bid_z()`, `sync()`, `launch_bounds(max_threads, min_blocks)`,
`ld_u32`/`ld_u32_at`/`ld_u32x4_at`/`ld_u32x4_at2`/`ld_u32x8_at`/`st_u32`/`st_u64`/`st_f32x4`/`ld_byte`/`ld_i32`/`st_i32`/`ld_f32`/`st_f32`/`ld_half_f32`/`st_half_f32`/`sdot4`, shared-memory
`smem_ld_*`/`smem_st_*` (1024 u32 words per workgroup), `smem16_ld_*`/`smem16_st_*` (4096 u32 words), and `smem32_ld_*`/`smem32_st_*` (8192 u32 words), including `u64`, `half`, `u32x4`, and `f32x4`/`f32x8` access, `fdiv_f32`/`sqrt_f32`/`rsqrt_f32`/`exp2_f32`,
`wave_sum_u32`/`wave_readlane_u32`/`wave_ballot_u32`/`wave_any`/`wave_all`/`wave_perm_u32`/`wave_permlanex16_u32`, `wmma_f16_f32`/`wmma_bf16_f32`/`wmma_i8_i32`, and `set_trap_flag(base, idx)`. A failed bounds or
integer-overflow check writes `1u32` to element `idx` of binding `base`; SPIR-V then returns
from the work-item, while AMDGCN executes a hardware trap after recording. Without
`set_trap_flag` the check traps without writing. A kernel body calls `std.gpu.*` with no `needs` or `extern`
declaration; `blood build app.main --target amdgcn-amd-amdhsa --cpu gfx1151 -o k.hsaco` links the
`amdgpu_kernel` entries into an HSA code object.

`std.gpu.wmma_f16_f32(a, b, c)`, `std.gpu.wmma_bf16_f32(a, b, c)`, and
`std.gpu.wmma_i8_i32(a, b, c)` are the gfx11 16x16x16 matrix multiply-accumulate steps:
`a`/`b` are `simd<f16, 16>` (or `simd<i16, 16>` bf16 bit patterns, or `simd<i32, 4>` packing
16 i8 lanes) fragments and `c` is the `simd<f32, 8>` (or `simd<i32, 8>`) accumulator. The
fragment layout matches the AMD WMMA instruction: lane `l` holds A row `l` (even lanes 0..14)
or `l - 16` (odd lanes 17..31), B column `l % 16` (both halves), and output element `i` is
`y[2*i + l/16, l%16]`. The i8 step is signed x signed with clamping. SPIR-V has no
cooperative-matrix lowering in LLVM 22, so a SPIR-V build that calls WMMA fails with
`gpu wmma: SPIR-V target has no cooperative-matrix lowering; build for amdgcn-amd-amdhsa`.

`--target spirv-unknown-vulkan` (aliases `spirv64-unknown-vulkan` and
`spirv1.6-unknown-vulkan1.3-compute`) emits a Vulkan compute SPIR-V module:
`blood build app.main --target spirv-unknown-vulkan -o k.spv`. The entry
point is the kernel symbol; buffer bindings map to descriptor set 0 binding `0..nb-1`, scalar
arguments pack as 32-bit words in the parameter storage buffer at binding `nb`, and
`std.gpu.launch_bounds` sets `LocalSize` (default 64,1,1). `--emit ir` writes one pruned
`spirv.ll` with no host runtime symbols. Slices lower to StorageBuffer pointers,
checked integer arithmetic, saturated `to_i32` casts, and NaN tests lower without host
helpers, and `@overflow(trap)`/bounds traps use `set_trap_flag`. Every float arithmetic result
is decorated `NoContraction` (matching Blood's host `-ffp-contract=off` semantics), and scalar
f32 `/` and `sqrt` lower to correctly rounded f64 helpers (`Float64` capability) so drivers
cannot substitute approximate division or inverse square root; drivers that flush subnormal
inputs to zero (e.g. lavapipe without denormal preservation) still differ on subnormal inputs.
Requires LLVM 22 `llc`, `llvm-link`, and `opt` with the SPIR-V backend, plus `spirv-val` (validated with `--target-env vulkan1.3`), on `PATH`.

On SPIR-V targets, `simd<T, N>` vectors lower to one element per GPU lane (group width `N`, a
power of two `<= 32`): element-wise ops become scalar ops on the thread's own lane,
`extractelement`/`shufflevector` become subgroup lane reads (`OpGroupNonUniformShuffle`),
`insertelement` becomes a lane select, `bitcast <N x i1> to i8` and
`llvm.vector.reduce.or/and` become a subgroup ballot, and vector loads/stores become per-lane
scalar accesses. Lane-local extract/insert chains (such as `std.simd` `to_array`/`from_array`
helpers) use the thread's own lane without a subgroup read, so `std.simd` reductions, `abs`,
`to_i32`, and `to_f32` work without a rewrite stage. Keep `simd<T, N>` operations in uniform
control flow across the group: lane reads and shuffles require all lanes of the group to be
active, so calling vector helpers such as `std.gpu.st_f32x4` inside a per-lane branch leaves
inactive lanes undefined. `k_rms8`, `k_absmax8`, `k_q8`, and `k_escape8` match CPU output
bit-for-bit on lavapipe.

Host builds embed compiled GPU kernels for packages reachable from the build entry when `--gpu-arch` (or `BLOOD_GPU_ARCH`) names their target: NVPTX `sm_*` architectures as cubins, AMDGCN `gfx*` architectures as HSACO (`--target amdgcn-amd-amdhsa --cpu <arch>`), or `spirv-vulkan` as SPIR-V (requires LLVM 22 `llc`/`llvm-link`/`opt` and `spirv-val` on `PATH`). Read them with `std.gpu.has_embedded_images()`, `std.gpu.embedded_images()`, and `std.gpu.embedded_image(pkg, arch)`; AMDGCN/SPIR-V images are built by re-invoking the compiler on each kernel package. Multiple comma-separated architectures embed one table with each entry; a package that uses WMMA is omitted from the `spirv-vulkan` entry with a warning because SPIR-V has no cooperative-matrix lowering.

## WebAssembly

`blood build app.main --target wasm32-wasip1 -o app.wasm` (or `wasm32-unknown-unknown --emit cdylib`, adds `--export-memory`). 1 thread (`Tasks.width() == 1`, `PoolTasks` inline). WASI: `std.sys.Stdio` only. SIMD128 on (`BLOOD_CPU=-mno-simd128` off). `ld_flags`: `--allow-undefined`, `--export-memory`, `-L<dir>` (`-pthread`/`-Wl,-rpath,<dir>` native-only); linker: `BLOOD_WASM_LD`.

- Imports: `extern service` + `ffi.symbols`; `common: Link { ld_flags: ["--allow-undefined"] }` (own pkg).
- Buffers: `[T]`/`mut [T]`, `Option<Ptr<T>>`/`MutPtr` + `CSize`. JS: `u32` `x >>> 0`, `u64` `BigInt`; refresh views on `memory.grow`.
- Scratch: `e.blood_alloc(n, 16) >>> 0` (0=fail; unzeroed on reuse), `e.blood_free(p, n)`; run `__wasm_call_ctors()` once if exported.
- Host `bool`: `0`/`1` (`@export`/`@c_fn`, by-val unpadded 1-leaf record: bit 0; import/cb/scalar `mut bool`: low byte != 0; struct/array/slice in memory: `0`/`1` or trap); narrow ints/tags cut to width.
- Traps: after a trap, framed exports, `main`, `blood_alloc`/`blood_free` reject re-entry. Discard instance on escaping trap/exception (no Wasm EH: outer host-import throw stays unlatched).

See also: `blood guide std`, `blood map --sig 'abi.*'`.
