# Changelog

All notable changes to `calco` are documented in this file.

## [Unreleased]

- Added GitHub Pages CAD Blueprint site (`index.html`), looping demo video (`site/demo.mp4`), social/banner graphics, and agent skill (`skills/calco/SKILL.md`).
- Added `AGENTS.md`, `SECURITY.md`, and `CHANGELOG.md`.

## [0.1.0]

- Pure-Blood DXF, STL (binary & ASCII), Wavefront OBJ, dBASE III/IV/V DBF, and RTF toolkit (`legacy_fmt`).
- Top-level converters: `dxf_to_svg`, `dxf_stats_json`, `mesh_inspect_json`, `stl_to_obj`, `obj_to_stl`, `dbf_to_csv`, `dbf_to_json`, `rtf_to_text`, `rtf_to_html`.
- `64 MiB` input/output safety bounds, keyed `std.SecureMap`, and standalone `wasm_legacy_fmt` WebAssembly `cdylib`.
