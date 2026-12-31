# NOTICE

`email_address` (`Blood-Libs/email-address`) is an independent, clean-room pure
Blood implementation of RFC 5321 / RFC 5322 / RFC 6531 email address validation,
zero-allocation offset parsing, and `EmailAddress` formatting and comparison.

## Upstream Reference Studied

- **Project:** `johnstonskj/rust-email_address` (crate `email_address` `0.3.1`,
  144.4M+ downloads on crates.io)
  - **Repository:** <https://github.com/johnstonskj/rust-email_address>
  - **Crates.io `email_address 0.3.1` VCS SHA (`.cargo_vcs_info.json`):** `57c19578b5d7aee86fc49e90b5a603f67e9e6820`
  - **Original Authors / Copyright:** Simon Johnston (`<johnstonskj@gmail.com>`) and `email_address` contributors (Copyright 2025 Simon Johnston)
  - **Original License:** Dual-licensed under `MIT OR Apache-2.0`

## Semantics Implemented

- **RFC Length Limits & Error Model (`types.blood`):**
  - `LOCAL_PART_MAX_LENGTH = 64` (RFC 5321 §4.5.3.1.1, overridable via
    `Options.allow_long_local_parts`), `DOMAIN_MAX_LENGTH = 254` (RFC 3696 Errata 1690),
    `SUB_DOMAIN_MAX_LENGTH = 63` (RFC 1034 §3.5).
  - All 17 `EmailError` variants matching upstream `errors.rs` discriminants and
    human-readable messages, plus `Options` (`minimum_sub_domains`, `allow_domain_literal`,
    `allow_display_text`, `allow_long_local_parts`) and zero-allocation `EmailParts`.
- **LUT-Accelerated Zero-Alloc Validator & Parser (`lut.blood`, `ip.blood`, `parser.blood`):**
  - 256-byte lookup tables (`ATEXT_LUT`, `QTEXT_LUT`, `LDH_LUT`, `DTEXT_LUT`) with a
    single-pass ASCII `dot-atom@ldh-domain` fast path and exact general slow path.
  - Quoted local parts with VCHAR quoted-pairs (`\"`, `\\`, `\x21..=\x7E`),
    display-name parsing (`"Name <addr@example.com>"`, Unicode whitespace trimming,
    quoted display-like local parts), strict IPv4 and IPv6 domain literals
    (`[127.0.0.1]`, `[2001:db8::1]`, `[IPv6:...]`, IPv4-embedded IPv6), and RFC 6531
    UTF-8 / IDN labels (`std.text.is_alphanumeric` label edge validation).
- **Owned `EmailAddress` Type (`email.blood`):**
  - `parse`, `parse_with_options`, `new_unchecked`, `local_part`, `domain`,
    `display_part`, `display_name`, `email`, `as_str`, `to_uri`, `format_uri_into`,
    `to_display`, `to_display_string`, and zero-allocation RFC 5321 §2.4 `Eq`, `Ord`,
    `Hash`, and `Show` (case-sensitive local-part, ASCII case-insensitive domain).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
MIT License (see `LICENSE`).
