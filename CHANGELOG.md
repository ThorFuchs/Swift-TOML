# Changelog

This project follows [Semantic Versioning](https://semver.org). From 1.0.0 on, only a
major release changes the public API.

## Unreleased

- Qualify Swift-JSON 2.0.1 next to 2.0.0 (`Tools/qualify-json.sh` and the CI matrix).
  No source or dependency range change.

## 1.0.0

First stable release. The public API, error codes and format semantics are those of 0.1.2.

- Require Swift-JSON 2.0.0..<3.0.0 and qualify 2.0.0. Swift-JSON 1.x is no longer
  admitted; the code builds against Swift-JSON 2.0 without source changes.
- The public API is stable: from now on only a major release changes it. Depend on the
  package with `from: "1.0.0"` instead of `.upToNextMinor(from:)`.
- Apple floors (macOS 15, iOS 18), Linux (x86_64, arm64) and WebAssembly
  (`wasm32-unknown-wasip1`) support are unchanged.

## 0.1.2

- Lower the Apple deployment floors from macOS 27 and iOS 27 to macOS 15 and iOS 18,
  matching Swift-JSON. The code uses no newer API; CI builds and tests at these floors.
- Admit Swift-JSON 1.9.0..<2.0.0; qualify 1.9.0, 1.10.0, 1.11.0 and 1.12.1, so the
  package resolves together with consumers on Swift-JSON 1.11 and 1.12.
- Linux (x86_64, arm64) and WebAssembly (`wasm32-unknown-wasip1`) support is unchanged.

## 0.1.1

- Admit Swift-JSON 1.9.0..<1.11.0; qualify 1.9.0 and 1.10.0.
- Preserve the public API, format semantics and deployment floors.

## 0.1.0

First public release.

- `TOMLParser` parses TOML 1.0 into exact Swift-JSON 1.9.0 values:
  - `parse` for a document as `[UInt8]` or `String`; the root is always an object;
  - `parseFrontmatter` for Hugo-style `+++` Markdown frontmatter.
- Integers and floats are exact `JSONNumber` values; dates and times are strings with
  their exact source text; tables keep source key order.
- `TOMLFrontmatter.split` separates frontmatter from the body, with file-relative line
  numbers.
- `TOMLLimits` bounds input bytes, depth and node count. Cancellation is supported.
- `TOMLError` reports 15 stable codes with a 1-based line and column.
- All 679 TOML 1.0 cases of toml-test v2.2.0 are run: 0 known failures, and 3
  documented rejections of `inf`/`nan`, which JSON cannot represent.
- Tested on macOS, Linux x86_64 and arm64, and WebAssembly (WASI).
