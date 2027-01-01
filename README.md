# ICU4X 2.3 under mozjs_sys 153.8

This branch holds two Rust crates for use with `[patch.crates-io]`, so that `mozjs_sys =153.8.0-0`, as
published, can share a dependency graph with users of ICU4X 2.3 (servo/mozjs#831). It has no other part
of mozjs. The first commit is the crates as published on crates.io; the second is every change.

| Crate | Published crate it is | SHA-256 of the published `.crate` |
|---|---|---|
| `icu_capi` | `icu_capi` 2.3.2 | `f996177692e5283b74f3575ca93dae5e1f700be50fe3f609b4606d421d15fca4` |
| `mozjs_icu_collator` | `mozjs_icu_collator` 153.8.0 | `be53f9fc168e9d48106bd0d04b0b1bc0262c17f692219ac1b6d88001ee60c596` |

Changes:

- `icu_capi/Cargo.toml`: the version is `2.1.2+icu4x.2.3.2`. `mozjs_sys` requires `=2.1.2`, and a
  requirement does not look at what follows the `+`.
- `icu_capi/src/date.rs`: `Date::from_iso_in_calendar` and `Date::from_codes_in_calendar` go through
  the added `from_fields_wide`, which takes years outside -9999..=9999 as ICU4X 2.1 did. SpiderMonkey
  passes such years, and retries without end on the error that ICU4X 2.3 gives for them.
- `mozjs_icu_collator/Cargo.toml`: `icu_locale` and `icu_properties` are `~2.3.0`, not `~2.1.1`; the
  version has `+icu4x.2.3`. Its source is unchanged.
- Both manifests: no test targets, dev-dependencies or lint tables.

Both crates keep their licence, Unicode-3.0 (`LICENSE` in each).
