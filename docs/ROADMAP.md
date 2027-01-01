# Roadmap — `calco`

## What it does today (`v0.1.0`)

`calco` (package `legacy_fmt` + `wasm_legacy_fmt`) is a pure-Blood (`caps: []`), zero-dependency technical and legacy format toolkit tested under Blood `0.0.28` (`28` unit tests passing):

- **Shared safety primitives (`src/common.blood`):** `64 MiB` input/output caps, bounded little-endian readers (`u16`/`u32`/`f32`/`f64`), Windows-1252 → UTF-8 decoder, XML/HTML & JSON escaping, fixed-decimal `format_f64`, and deterministic per-input `SipKey` derivation.
- **DXF (`src/dxf.blood`):** ASCII DXF parser & round-trip writer (`$ACADVER`, `$INSUNITS`, `LINE`, `LWPOLYLINE` with closed flag & bulge, `POLYLINE`/`VERTEX`/`SEQEND`, `CIRCLE`, `ARC`, `TEXT`, `MTEXT` formatting strip), bounding box, per-layer counts, `stats_json`, and `to_svg`. Limit: `500k` entities, `1M` vertices/polyline.
- **3D Mesh (`src/mesh3d.blood`):** Binary STL (length-checked before ASCII `"solid"` detection), ASCII STL, and Wavefront OBJ (`v`, `f` with `v`, `v/vt`, `v//vn`, `v/vt/vn`, negative indices, fan triangulation), metrics (triangle count, unique vertices, bbox, surface area, signed volume), and lossless `STL ↔ OBJ`. Limit: `1M` triangles, `2M` OBJ vertices.
- **dBASE DBF (`src/dbf.blood`):** dBASE III/IV/V binary parser (`C`/`N`/`F`/`D`/`L`/`M`, deleted flag `0x2A`/`0x20`, UTF-8 detection with Windows-1252 fallback), ISO date & bool normalization, RFC 4180 CSV with UTF-8 BOM, typed JSON (`include_deleted`). Limit: `1,024` fields, `2M` records.
- **RTF (`src/rtf.blood`):** Bounded RTF parser (max depth `256`), destination skipping (`fonttbl`, `colortbl`, `stylesheet`, `info`, `pict`, etc.), `\par`/`\pard`/`\line`/`\tab`/`\b`/`\i`/`\ul`/`\plain`, `\'hh` (Windows-1252), `\uN` with `\ucN` skip, plain text and escaped tag-balanced HTML export.
- **WebAssembly target (`wasm/wasm_legacy_fmt.blood`):** `wasm32-unknown-unknown` `cdylib` exports for all 9 conversions plus `alloc`/`dealloc`.

## How we're expanding it

### Near-term

- **DXF entity coverage (`ELLIPSE`, `SPLINE`, `POINT`, `INSERT`):** Expand ASCII DXF parsing and SVG rendering for common CAD drafting primitives while keeping `stats_json` and bounding boxes accurate.
- **RTF table & list fidelity:** Improve `rtf_to_html` and `rtf_to_text` handling for `\trowd` / `\cell` / `\row` tables and common RTF color/symbol escapes.
- **DBF codepage & memo clarity:** Surface clearer diagnostics for missing external `.dbt`/`.fpt` memo files and optionally recognize language driver IDs in header byte 29 beyond Windows-1252/UTF-8 fallback.

### Medium-term

- **PLY / glTF / OFF mesh inspection & export:** Add lightweight parsers/writers for Stanford PLY (binary LE / ASCII) or OFF reusing `src/mesh3d.blood`'s `Mesh` and `MeshMetrics`.
- **WASM smoke-test CI job:** Build `wasm_legacy_fmt` for `wasm32-unknown-unknown` and run boundary/error-code tests (`-1`..`-4`) in CI alongside native `blood test`.
- **Adversarial boundary test suite:** Expand `src/*_tests.blood` with truncated headers, NaN/Inf STL coordinates, deeply nested RTF groups near `MAX_NESTING_DEPTH`, and malformed DBF field lengths.

### Longer-term

- **Streaming/chunked conversion options:** Allow inspecting headers/metadata (DXF stats, DBF schema, STL triangle count) without materializing full SVG/JSON/CSV outputs for very large files.
- **Layer filtering & SVG styling options for DXF:** Add opt-in layer inclusion/exclusion and stroke-width/unit scaling options for `dxf.to_svg`.
