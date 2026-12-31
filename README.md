# `email_address` — Pure Blood Zero-Alloc RFC 5321 / 5322 / 6531 Email Parser & Validator

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/email-address@v0.1.0 --name email_address` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
