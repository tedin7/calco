# Security Policy

`calco` (`legacy_fmt`) is a pure-Blood, zero-capability (`caps: []`), zero-`unsafe` technical and legacy format toolkit for DXF, STL, OBJ, DBF, and RTF.

## Scope & Guarantees

- **64 MiB hard cap:** Input and output sizes are bounded by `MAX_INPUT_BYTES` and `MAX_OUTPUT_BYTES` (`64 MiB`).
- **Parser bounds:** DXF (`500,000` entities, `1,000,000` polyline vertices), Mesh3D (`1,000,000` triangles, `2,000,000` OBJ vertices), DBF (`1,024` fields, `2,000,000` records), RTF (max nesting depth `256`).
- **Binary STL validation:** Exact byte length is verified before checking for the ASCII `"solid"` prefix.
- **HashDoS resistance:** Untrusted string keys use `std.SecureMap` (`std.crypto.SipKey`), with `*_with_key` helpers for callers holding `std.sys.Random`.
- **Safe escaping:** XML/HTML and JSON output strings are escaped.

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories at:
https://github.com/tedin7/calco/security/advisories/new
