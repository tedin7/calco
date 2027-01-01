---
name: calco
description: Pure-Blood technical and legacy format toolkit (legacy_fmt) for parsing and converting DXF CAD drawings to SVG/JSON, STL and Wavefront OBJ meshes, dBASE III/IV/V DBF tables to CSV/JSON, and RTF documents to plain text/HTML with 64 MiB safety bounds. Use when converting CAD/3D/DBF/RTF files in Blood with caps: [] or via wasm_legacy_fmt.
---

# calco (`legacy_fmt`)

Zero-capability (`caps: []`), zero-`unsafe`, bounded format toolkit for Blood.

## Install

```sh
blood pkg add github:tedin7/calco@v0.1.0
```

Inspect live signatures with:

```sh
blood map --sig
```

## Core API (`namespace legacy_fmt`)

| Format | Functions |
| --- | --- |
| **DXF → SVG / JSON** | `legacy_fmt.dxf_to_svg(dxf_text)?`, `legacy_fmt.dxf_stats_json(dxf_text)?` |
| **STL / OBJ 3D Mesh** | `legacy_fmt.mesh_inspect_json(bytes)?`, `legacy_fmt.stl_to_obj(bytes)?`, `legacy_fmt.obj_to_stl(obj_text)?` |
| **dBASE DBF → CSV / JSON** | `legacy_fmt.dbf_to_csv(bytes, include_deleted)?`, `legacy_fmt.dbf_to_json(bytes, include_deleted)?` |
| **RTF → Text / HTML** | `legacy_fmt.rtf_to_text(rtf_text)?`, `legacy_fmt.rtf_to_html(rtf_text)?` |

Keyed variants for callers with `std.sys.Random`: `dxf.compute_stats_with_key`, `dxf.stats_json_with_key`, `mesh3d.write_obj_with_key`, `mesh3d.compute_metrics_with_key`.

## Safety Limits

- Input / output cap: `64 MiB` (`MAX_INPUT_BYTES`, `MAX_OUTPUT_BYTES`)
- DXF: `500,000` entities · `1,000,000` vertices/polyline
- Mesh3D: `1,000,000` triangles · `2,000,000` OBJ vertices
- DBF: `1,024` fields · `2,000,000` records
- RTF: max nesting depth `256`

## Verify Changes

```sh
blood check --all-errors
blood test --release
blood lint
```
