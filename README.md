# `email_address` — Pure Blood Zero-Alloc RFC 5321 / 5322 / 6531 Email Parser & Validator

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/email-address/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/email-address/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/email-address@v0.1.0 --name email_address`
> **Docs & Benchmarks:** [blood-libs.github.io/email-address/](https://blood-libs.github.io/email-address/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.779 ms | 2.418 ms | **Blood 3.10× faster** |
| WASM32 `Oz` gz | 6.7 KiB | 17.4 KiB | -61% |
| Native ELF / RSS | 155.7 KiB / 1884 KiB | 310.9 KiB / 2184 KiB | -50% ELF |
| LLVM Tests | 74/74 passed (0.91s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **RFC 5321 / RFC 5322 / RFC 6531 email address validator
and parser** in pure **Blood `v0.0.26`** with full semantic parity against Rust
[`email_address 0.3.1`](https://crates.io/crates/email_address/0.3.1)
([`johnstonskj/rust-email_address`](https://github.com/johnstonskj/rust-email_address),
144.4M+ downloads, `MIT OR Apache-2.0`).

## Capabilities & Scope

- **Zero-Alloc Byte-Slice Parser (`parser.blood`, `@budget(max_heap_allocs: 0)`):**
  - `EmailParts` (`@derive(Copy, Eq, Hash, Show)`) stores exact byte offsets
    `(local_start, local_end, domain_start, domain_end, display_start, display_end, has_display)`
    directly over the caller's `[u8]` slice with zero heap allocations.
  - `parse_bytes`, `parse_bytes_with_options`, `parse_bytes_range_with_options`,
    `is_valid_bytes`, `is_valid_bytes_with_options`, `is_valid_local_part_bytes`,
    `is_valid_local_part_bytes_with_options`, `is_valid_domain_bytes`,
    `is_valid_domain_bytes_with_options`, plus `str` convenience wrappers (`is_valid`,
    `is_valid_with_options`, `is_valid_local_part`, `is_valid_domain`).
  - Single-pass pure-ASCII `dot-atom@ldh-domain` fast path over 256-byte static LUTs
    (`ATEXT_LUT`, `QTEXT_LUT`, `LDH_LUT`, `DTEXT_LUT`), falling back cleanly to the
    exact general path for quoted strings, display names, IPv4/IPv6 literals, RFC 6531
    UTF-8, and full upstream error precedence.
- **Strict IPv4 & IPv6 Domain Literals (`ip.blood`):**
  - Validates `[127.0.0.1]`, `[2001:db8::1]`, `[2001:dB8:0:0:0:0:0:1]`,
    `[::fffF:127.0.0.1]`, `[IPv6:2001:db8::1]`, and `[ipv6:::1]` with zero allocations
    and exact `core::net::{Ipv4Addr, Ipv6Addr}` parity (rejecting leading zeros in IPv4
    octets, zero-group `::` compression, duplicate `::`, non-hex digits, and `IPv6:` tags
    on IPv4 addresses).
- **Ergonomic Owned `EmailAddress` (`email.blood`):**
  - `EmailAddress.parse`, `EmailAddress.parse_with_options`, `EmailAddress.new_unchecked`,
    and O(1) zero-copy `view str` accessors (`local_part`, `domain`, `display_part`,
    `display_name`, `email`, `as_str`, `parts`).
  - `to_uri` (`mailto:...` with RFC 3986 percent-encoding of the exact 18 reserved ASCII
    characters), zero-allocation `format_uri_into(mut buf)`, `to_display(name)`, and
    `to_display_string()`.
  - RFC 5321 §2.4 `Eq`, `Ord`, `Hash`, and `Show` implementations: case-sensitive
    `local-part`, ASCII case-insensitive `domain`, zero heap allocations.
- **Full `Options` & 17-Variant `EmailError` Parity (`types.blood`):**
  - `Options` defaults: `minimum_sub_domains = 0`, `allow_domain_literal = true`,
    `allow_display_text = true`, `allow_long_local_parts = false`, with fluent builders
    (`with_minimum_sub_domains`, `with_no_minimum_sub_domains`, `with_required_tld`,
    `with_domain_literal`, `without_domain_literal`, `with_display_text`,
    `without_display_text`, `with_long_local_parts`, `without_long_local_parts`).
  - All 17 `EmailError` variants (`InvalidCharacter` .. `MissingEndBracket`) with stable
    `.code()` discriminants (`0..=16`) and `.to_str()` descriptions.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** `parse_bytes`,
  `parse_bytes_with_options`, `parse_bytes_range_with_options`, all `is_valid_*_bytes`
  validators, `format_uri_bytes_into`, and `EmailAddress` `Eq`/`Ord`/`Hash` all pass
  `@budget(max_heap_allocs: 0)` proofs in the Blood BIR VM.
- **Verified & fuzz-hardened:** 74 VM BIR tests across `email_address_tests.blood` and
  `budget_property_tests.blood` porting 100% of `email_address 0.3.1`'s `core_tests.rs`
  and `validator_tests.rs`, plus 5 `@budget(max_heap_allocs: 0)` proofs, 4 `std.Tape`
  property tests, and 2 zero-trap fuzz suites verifying fast-path/slow-path equivalence.

## Installation

Add `email_address` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "email_address", git: "https://github.com/Blood-Libs/email-address", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Byte Validation & Offset Parsing

```blood
let input: [u8] = "Jane Doe <jane.doe+alerts@sub.example.com>"
let parts: email_address.EmailParts = email_address.parse_bytes(input)?
assert parts.has_display
assert std.bytes.eq(parts.display_bytes(input), "Jane Doe")
assert std.bytes.eq(parts.local_bytes(input), "jane.doe+alerts")
assert std.bytes.eq(parts.domain_bytes(input), "sub.example.com")

let strict: email_address.Options = email_address.Options.default().with_required_tld()
assert !email_address.is_valid_bytes_with_options("simon@localhost", strict)
```

### Owned `EmailAddress`, Case-Insensitive Domain Equality & `mailto:` URI

```blood
let a: email_address.EmailAddress = email_address.EmailAddress.parse("alice+tag@Example.COM")?
let b: email_address.EmailAddress = email_address.EmailAddress.parse("alice+tag@example.com")?
assert a == b
assert a.local_part() == "alice+tag"
assert a.domain() == "Example.COM"
assert a.to_uri() == "mailto:alice%2Btag@Example.COM"
assert a.to_display("Alice") == "Alice <alice+tag@Example.COM>"

let buf: [u8; 64] = [0u8; 64]
let n: u64 = a.format_uri_into(mut buf)?
assert std.text.from_utf8_slice(buf[0u64..n])? == "mailto:alice%2Btag@Example.COM"
```

## Parity & Coverage vs Upstream `email_address 0.3.1`

| Capability | Upstream `email_address 0.3.1` | `email_address` `v0.1.0` |
|---|---|---|
| `dot-atom-text` & `quoted-string` local-part validation | Yes | Yes (LUT-accelerated, zero-alloc) |
| Local-part 64 B / label 63 B / domain 254 B limits | Yes | Yes (exact byte lengths + `allow_long_local_parts`) |
| DNS text domain LDH labels + `minimum_sub_domains` | Yes | Yes (exact error precedence) |
| IPv4 & IPv6 domain literals (`[127.0.0.1]`, `[IPv6:...]`) | Yes | Yes (strict RFC 4291 / `core::net` parity) |
| Display names (`"Name <addr>"`, Unicode trim, PR #53) | Yes | Yes (`display_part()` + `display_name() -> Option`) |
| RFC 6531 internationalized UTF-8 local parts & IDN labels | Yes | Yes (`std.text.is_alphanumeric` + strict UTF-8) |
| All 17 `Error` variants & `Options` fluent builders | Yes | Yes (`.code()` + `.to_str()`) |
| Case-sensitive local / case-insensitive domain `Eq`/`Ord`/`Hash` | Yes | Yes (zero-alloc) |
| `to_uri()` (`mailto:` percent-encoding) & `to_display()` | Yes | Yes (`+` zero-alloc `format_uri_into` & `to_display_string`) |
| Zero-allocation offset parser (`parse_bytes*` -> `EmailParts`) | No (allocates `String`) | Yes (`@budget(max_heap_allocs: 0)`) |
| `serde` / `sqlx` / `diesel` / `utoipa` / `zeroize` integrations | Optional features | Out of scope (pure core, zero external deps) |

## Known Limitations

- Matching upstream `email_address 0.3.1`, RFC 5322 comments `(comment)` and folding
  whitespace (`CRLF WSP`) inside headers are not parsed; `EmailError.InvalidComment`,
  `EmailError.UnbalancedQuotes`, and `EmailError.DomainInvalidSeparator` are preserved
  in the error enum for full upstream API parity.
- Optional Rust ecosystem feature adapters (`serde`, `sqlx`, `diesel`, `utoipa`,
  `zeroize`) are intentionally omitted to keep `email_address` dependency-free (`std` only).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `email_address` 0.3.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`13729145421249698461`), ABBA interleaving, and `5×` liveness gates. Full harness and all 280 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 276-email-address Benchmark Workload (RFC 5321/5322/6531 Email Validation & Component Parsing)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.779 ms/call | 2.418 ms/call | **Blood 3.10× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1884 KiB | 2184 KiB | -14% |
| **Native ELF binary** (stripped release) | 155.7 KiB | 310.9 KiB | -50% |
| **Release build time** (cold) | 2.0s | 2.2s | 1.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.956 ms/call | 3.794 ms/call | **Blood 3.97× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 14.9 KiB / **7.1 KiB** | 40.7 KiB / 17.5 KiB | -60% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 12.2 KiB / **6.7 KiB** | 36.4 KiB / 17.4 KiB | -61% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=74 executed=74 passed=74 failed=0 skipped=0 refused=0` (0.91s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.10× faster natively** (`0.779 ms` vs `2.418 ms`) and **Blood is 3.97× faster in WASM32** (-61% `Oz` gz), with `0 unsafe`, `caps: []`, -50% native ELF, and -14% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
