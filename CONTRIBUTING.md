# Contributing to `calco`

Thank you for contributing! `calco` (`legacy_fmt` / `wasm_legacy_fmt`) is an independent MIT-licensed pure-Blood toolkit.

## Prerequisites

- Blood `0.0.28` (`blood --version`)

See [JOIN.md](JOIN.md) for install commands and the 1-line coding-agent prompt.

## Development Workflow

1. Fork and create a branch from `main`.
2. Preserve `caps: []` and zero external dependencies across both `legacy_fmt` and `wasm_legacy_fmt`.
3. Enforce explicit bounds checks (`MAX_INPUT_BYTES`, `MAX_OUTPUT_BYTES`, format-specific caps) before allocating or reading untrusted input.
4. Add unit tests in the relevant `src/*_tests.blood` file (valid inputs, edge cases, and malformed input rejection).
5. Run all checks:
   ```sh
   blood check --all-errors
   blood lint
   BLOOD_NO_VERDICT_CACHE=1 blood test
   ```
6. Open a pull request describing the format change, edge cases tested, and whether the WASM ABI is affected.

## Conventions

- **No silent corruption:** Return `FormatError` with byte offset on truncated or invalid inputs.
- **HashDoS defense:** Use keyed `std.SecureMap` (`SipKey`) for untrusted keys (e.g., layer names or vertex keys).
- **WASM parity:** Keep `wasm/wasm_legacy_fmt.blood` return codes (`-1`..`-4`) documented in `README.md` if adding exports.

## AI Assistance

AI-assisted contributions are welcome provided the author reviews the diff, verifies all checks pass locally, and notes any caveats clearly in the PR.
