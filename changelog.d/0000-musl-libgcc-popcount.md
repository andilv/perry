**fix(build): musl links get `-lgcc` — mimalloc-as-allocator surfaced `__popcountdi2`.**

The sync's `f2e113e9b1` makes the `perry` compiler binary use mimalloc as its global allocator, pulling mimalloc's C objects directly into the `perry` link. Those objects call `__popcountdi2`, and rustc's musl link line supplies only `-lunwind -lc` under `-nodefaultlibs` — no libgcc, unlike the gnu link where rustc's default set carries it. The result on every musl leg:

```
/usr/bin/ld: .../liblibmimalloc_sys-*.rlib(93acce08ba6f4ffe-static.o): in function `mi_bchunk_popcountNC':
undefined reference to `__popcountdi2'
```

This is the exact contract upstream's `build-std` note in `.cargo/config.toml` describes: with `build-std-features = []` (no `compiler-builtins-c`), "`__popcountdi2` comes from the platform's compiler runtime at link time (libgcc on Linux x86-64)" — the gnu link got it from rustc's implicit set; musl never asked for it, and nothing referenced it until the allocator change. mimalloc-sys itself is unchanged (0.1.49); only the referent moved.

Fix: `-C link-arg=-lgcc` in both musl target tables (x86_64 and aarch64), restoring the compiler-runtime part of the default gcc link that `-nodefaultlibs` suppresses. libgcc.a is static — `--gc-sections` extracts only `popcountdi2.o`; the legs build natively on same-arch runners, so the host libgcc matches the target. Upstream's own `scripts/build_linux_musl.sh` sets its rustflags by env (overriding these tables) and will need the same flag in its Alpine image when its musl legs next run.

Verified: reproduces the 5 × `undefined reference to '__popcountdi2'` failure locally; after the fix the full musl leg links `static-pie` with 0 INTERP and compiles + runs a TS program.
