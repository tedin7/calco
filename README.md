<p align="center">
  <a href="https://tedin7.github.io/calco/">
    <img src="site/headline.png" alt="calco — CAD Blueprint &amp; Legacy Format Converter" width="838">
  </a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/calco/actions/workflows/ci.yml"><img src="https://github.com/tedin7/calco/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/calco/"><img src="https://bloodpkg.org/badge/tedin7/calco.svg" alt="BloodPkg"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/calco/"><strong>Live DXF Previewer</strong></a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="SECURITY.md">Security</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

Pure-Blood technical and legacy format toolkit for **DXF**, **STL**, **OBJ**, **DBF**, and **RTF**.

<p align="center">
  <a href="https://tedin7.github.io/calco/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="calco live demo preview">
    </picture>
  </a>
</p>

- **Zero capabilities** (`caps: []`) in the core `legacy_fmt` package.
- **Zero `unsafe`** and **zero FFI** in `src/`.
- All FFI / WebAssembly exports live strictly in the separate `wasm/` package (`wasm_legacy_fmt`).
- Keyed `std.SecureMap` (`std.crypto.SipKey`) for untrusted keys (DXF layer counts, OBJ vertex deduplication) with optional `*_with_key` APIs for callers holding `std.sys.Random`.
- MIT licensed.

> Independent community project, not part of Blood.

## Install

```sh
blood pkg add github:tedin7/calco@v0.1.0
```

Agent skill:

```sh
npx skills add tedin7/calco
```

## You need | You write

| You need | You write |
| --- | --- |
| ASCII DXF → SVG (Y-flip, padded viewBox) | `legacy_fmt.dxf_to_svg(dxf_text)?` |
| DXF layer counts & bounding box JSON | `legacy_fmt.dxf_stats_json(dxf_text)?` |
| STL metrics or lossless STL ↔ OBJ | `legacy_fmt.mesh_inspect_json(stl)?` / `stl_to_obj(stl)?` / `obj_to_stl(obj)?` |
| dBASE III/IV/V DBF → RFC 4180 CSV / JSON | `legacy_fmt.dbf_to_csv(dbf, false)?` / `dbf_to_json(dbf, true)?` |
| RTF → plain text or escaped HTML | `legacy_fmt.rtf_to_text(rtf)?` / `rtf_to_html(rtf)?` |

## Formats & Modules

| Module | Namespace | Capabilities |
| --- | --- | --- |
| `src/common.blood` | `legacy_fmt.common` | Shared `FormatError`, size limits, bounded LE readers (`u16`, `u32`, `f32`, `f64`), Windows-1252 → UTF-8 decoding, XML/HTML and JSON string escaping, fixed-decimal `format_f64` (no scientific notation), deterministic per-input `SipKey` derivation. |
| `src/dxf.blood` | `legacy_fmt.dxf` | ASCII DXF parser & round-trip writer (`$ACADVER`, `$INSUNITS`, `LINE`, `LWPOLYLINE` incl. closed flag & bulge, `POLYLINE`/`VERTEX`/`SEQEND`, `CIRCLE`, `ARC`, `TEXT`, `MTEXT` formatting strip), bounding box, per-layer counts, `stats_json`, and `to_svg` (padded `viewBox`, Y-flip, upright text, XML escaping). |
| `src/mesh3d.blood` | `legacy_fmt.mesh3d` | Binary STL (exact length checked **before** ASCII `"solid"` detection), ASCII STL, and Wavefront OBJ (`v`, `f` with `v`, `v/vt`, `v//vn`, `v/vt/vn`, negative indices, fan triangulation). Exact triangle count, unique vertex count, bounding box, surface area, signed volume (`metrics_json`), and lossless `STL ↔ OBJ` conversion. |
| `src/dbf.blood` | `legacy_fmt.dbf` | dBASE III/IV/V binary parser (32-byte header, field descriptors until `0x0D`, `C`/`N`/`F`/`D`/`L`/`M`, deleted flag `0x2A`/`0x20`, UTF-8 detection with Windows-1252 fallback), ISO date & boolean normalization, RFC 4180 CSV with UTF-8 BOM, and typed JSON export (`include_deleted` option). |
| `src/rtf.blood` | `legacy_fmt.rtf` | Bounded RTF parser skipping standard and `\*` ignorable destination groups (`fonttbl`, `colortbl`, `stylesheet`, `info`, `pict`, headers/footers, etc.), handling `\par`, `\pard`, `\line`, `\tab`, `\b`/`\i`/`\ul`/`\plain`, typographic symbols, `\'hh` (Windows-1252), and signed 16-bit `\uN` with `\ucN` fallback skip. Outputs plain text or escaped, tag-balanced HTML. |
| `src/legacy_fmt.blood` | `legacy_fmt` | Top-level facade over all format modules. |

## Safety Limits

- Maximum input / output size: `64 MiB` (`legacy_fmt.common.MAX_INPUT_BYTES`, `MAX_OUTPUT_BYTES`)
- DXF: `500,000` entities, `1,000,000` vertices per polyline
- Mesh3D: `1,000,000` triangles, `2,000,000` OBJ vertices
- DBF: `1,024` fields, `2,000,000` records, exact header/record bounds checks
- RTF: maximum group nesting depth `256`

## Blood Usage

```blood
let svg = legacy_fmt.dxf_to_svg(dxf_text)?
let stats = legacy_fmt.dxf_stats_json(dxf_text)?

let metrics = legacy_fmt.mesh_inspect_json(stl_bytes)?
let obj_text = legacy_fmt.stl_to_obj(stl_bytes)?
let bin_stl = legacy_fmt.obj_to_stl(obj_text)?

let csv = legacy_fmt.dbf_to_csv(dbf_bytes, false)?
let json = legacy_fmt.dbf_to_json(dbf_bytes, true)?

let plain = legacy_fmt.rtf_to_text(rtf_text)?
let html = legacy_fmt.rtf_to_html(rtf_text)?
```

For callers with `std.sys.Random`, keyed helpers are available directly on the submodules:

- `legacy_fmt.dxf.compute_stats_with_key(doc, key)`
- `legacy_fmt.dxf.stats_json_with_key(doc, key)`
- `legacy_fmt.mesh3d.write_obj_with_key(mesh, key)`
- `legacy_fmt.mesh3d.compute_metrics_with_key(mesh, key)`

## WebAssembly Build & Exports

Build the `wasm32-unknown-unknown` `cdylib`:

```sh
blood build wasm_legacy_fmt --target wasm32-unknown-unknown --emit cdylib -o dist/blood_legacy_fmt.wasm
```

Exported functions:

- `alloc(size: u32) -> ptr`
- `dealloc(ptr, size: u32)`
- `dxf_to_svg(in_ptr, in_len, out_ptr, out_len) -> i32`
- `dxf_stats_json(in_ptr, in_len, out_ptr, out_len) -> i32`
- `mesh_inspect_json(in_ptr, in_len, out_ptr, out_len) -> i32`
- `stl_to_obj(in_ptr, in_len, out_ptr, out_len) -> i32`
- `obj_to_stl(in_ptr, in_len, out_ptr, out_len) -> i32`
- `dbf_to_csv(in_ptr, in_len, include_deleted: u32, out_ptr, out_len) -> i32`
- `dbf_to_json(in_ptr, in_len, include_deleted: u32, out_ptr, out_len) -> i32`
- `rtf_to_text(in_ptr, in_len, out_ptr, out_len) -> i32`
- `rtf_to_html(in_ptr, in_len, out_ptr, out_len) -> i32`

Return values for conversion functions:

- `>= 0`: number of bytes written to the output buffer
- `-1`: invalid UTF-8 input
- `-2`: parse/encoding error or limit exceeded
- `-3`: output buffer too small
- `-4`: output length exceeds `i32` max

## Help build it

```text
Clone https://github.com/tedin7/calco and read JOIN.md, AGENTS.md, and docs/ROADMAP.md.
Pick an open issue on GitHub, keep src/ caps: [] and zero unsafe,
verify with blood check && blood test --release && blood lint, and open a PR.
```

## Tests & Checks

```sh
blood check --all-errors
blood test --dev
blood test --release
blood lint
```

## AI Assistance Disclosure

This repository was developed with AI coding assistance and verified with Blood's type checker, ownership checker, linter, unit tests, and WebAssembly build/smoke tests.

## License

MIT — see [LICENSE](LICENSE).
