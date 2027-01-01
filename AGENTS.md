This is a Blood package (`package.blood` + `.blood` files in `src/`).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood map --sig` for exported APIs.
Run `blood check --all-errors`, `blood test --release`, and `blood lint` after edits.
Keep `src/` pure (`caps: []`, zero `unsafe`, zero FFI); all WebAssembly exports belong in `wasm/`.
