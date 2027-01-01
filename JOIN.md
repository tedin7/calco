# Join `tedin7/calco`

Welcome — `calco` (package `legacy_fmt`, plus `wasm_legacy_fmt`) is a pure-Blood (`caps: []`), zero-dependency technical and legacy format toolkit for DXF, binary/ASCII STL, Wavefront OBJ, dBASE DBF, and RTF with WebAssembly compilation support.

## 1-Line Coding-Agent Prompt

Copy and paste this into Claude Code, Codex, Antigravity, OpenCode, or another coding agent:

```text
Clone https://github.com/tedin7/calco, read JOIN.md, docs/ROADMAP.md, and llms.txt, pick an open `good first issue` or `help wanted` issue (or ask me which one), preserve `caps: []` and explicit safety limits, verify with `blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test`, and prepare a PR.
```

## Local Setup (Blood 0.0.28)

```sh
curl -fsSL https://github.com/anomalyco/blood/releases/download/v0.0.28/blood-0.0.28-linux-x86_64.tar.gz -o /tmp/blood.tar.gz
echo "6722f48ec0407017595c0539682077132385607710f1657e3766884a6483365b  /tmp/blood.tar.gz" | sha256sum -c -
mkdir -p "$HOME/.blood" && tar -xzf /tmp/blood.tar.gz -C "$HOME/.blood" --strip-components=1
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

Use `blood guide` for syntax/ownership rules and `blood guide std` for standard library signatures.

## Verify Before Opening a PR

```sh
git clone https://github.com/tedin7/calco
cd calco
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Code Map

| File | Responsibility |
| --- | --- |
| `src/common.blood` | `FormatError`, size limits (`MAX_INPUT_BYTES`, `MAX_OUTPUT_BYTES`), bounded LE readers, Windows-1252 → UTF-8, XML/JSON escaping, fixed-decimal `format_f64`, `SipKey` derivation |
| `src/dxf.blood` | ASCII DXF parser/writer, bbox, per-layer counts, `stats_json`, `to_svg` |
| `src/mesh3d.blood` | Binary/ASCII STL & Wavefront OBJ parser/writer, metrics, lossless `STL ↔ OBJ` |
| `src/dbf.blood` | dBASE III/IV/V binary parser, RFC 4180 CSV + BOM, typed JSON export |
| `src/rtf.blood` | Bounded RTF parser, plain text and escaped tag-balanced HTML output |
| `src/legacy_fmt.blood` | Top-level facade over all format modules |
| `wasm/wasm_legacy_fmt.blood` | `wasm32-unknown-unknown` `cdylib` ABI exports |
| `src/*_tests.blood` | Unit tests across common/dxf/mesh3d/dbf/rtf (28 tests) |

## PR Rules

- Keep `legacy_fmt` and `wasm_legacy_fmt` at `caps: []` with zero external dependencies.
- Check all untrusted counts, offsets, and nesting depths against explicit constants before allocating or reading.
- Use keyed `std.SecureMap` (`SipKey`) for untrusted dictionary keys (exposing `*_with_key` variants where helpful).
- Add regression tests in the matching `src/*_tests.blood` file.
