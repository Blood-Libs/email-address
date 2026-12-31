# Changelog

All notable changes to `email_address` (`Blood-Libs/email-address`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & Options (`types.blood`):** `LOCAL_PART_MAX_LENGTH` (64),
  `DOMAIN_MAX_LENGTH` (254), `SUB_DOMAIN_MAX_LENGTH` (63), all 17 `EmailError` variants
  with `.code()` (`0..=16`) and `.to_str()` messages matching `email_address 0.3.1`,
  `FormatError`, `Options` with identical defaults and fluent builders, and zero-alloc
  `EmailParts` (`@derive(Copy, Eq, Hash, Show)`) slice offset representation.
- **256-Byte LUT Classifiers & Strict IP Literal Validators (`lut.blood`, `ip.blood`):**
  `ATEXT_LUT`, `QTEXT_LUT`, `LDH_LUT`, `DTEXT_LUT`, hex/URI tables, and strict zero-alloc
  RFC 4291 IPv4/IPv6/`IPv6:` domain-literal validators matching Rust `core::net`.
- **Zero-Alloc Byte Parser & URI Formatter (`parser.blood`):** single-pass ASCII
  `dot-atom@ldh-domain` fast path plus exact general path (`parse_bytes`,
  `parse_bytes_with_options`, `parse_bytes_range_with_options`, `is_valid_bytes*`,
  `is_valid_local_part_bytes*`, `is_valid_domain_bytes*`, `format_uri_bytes_into`,
  `uri_encoded_len`), all proven under `@budget(max_heap_allocs: 0)`.
- **Owned `EmailAddress` (`email.blood`):** `parse`, `parse_with_options`,
  `new_unchecked`, `local_part`, `domain`, `display_part`, `display_name`, `email`,
  `as_str`, `parts`, `to_uri`, `format_uri_into`, `to_display`, `to_display_string`,
  and zero-alloc RFC 5321 §2.4 `Eq`, `Ord`, `Hash`, and `Show`.
- **Verification Suite:** 74 VM BIR tests across `email_address_tests.blood` and
  `budget_property_tests.blood` covering 100% of `email_address 0.3.1`'s `core_tests.rs`
  and `validator_tests.rs`, 5 `@budget(max_heap_allocs: 0)` proofs, 4 `std.Tape`
  property tests, and 2 zero-trap fuzz suites.
