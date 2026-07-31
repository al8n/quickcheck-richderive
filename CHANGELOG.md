# Changelog

## 0.4.0 — `syn` 3

Dependency-only release. Nothing in the derive, the `#[quickcheck]` attribute,
the accepted attribute keys, the features, or the generated code changes; no
consumer action is required.

### Changed

- **`syn` 2 → 3.** `syn` is a build-time dependency of this proc-macro and
  appears nowhere in its public API, so the bump is invisible in the emitted
  impls. Verified rather than assumed:
  - the expansion of every test target is byte-identical before and after,
    under both `std` and `alloc` (diffed via `-Zunpretty=expanded`);
  - all 16 `trybuild` `.stderr` fixtures are unchanged — `TRYBUILD=overwrite`
    rewrites nothing, so every rejection diagnostic keeps its exact text and
    span;
  - the MSRV stays at 1.85; `syn` 3.0 declares `rust-version = "1.71"`.
- Internal migration for that bump: `syn` 3 replaces
  `Signature::unsafety: Option<Token![unsafe]>` with the tri-state
  `Signature::safety: Safety` (`safe` / `unsafe` / neither, as Rust 2024
  `unsafe extern` blocks require). The `#[quickcheck]` attribute's `unsafe fn`
  rejection now matches `Safety::Unsafe`; the message and the span it points at
  are unchanged, and `Safety`'s `ToTokens` re-emits the user's qualifier
  verbatim.
- Consumers whose dependency graph already contains `syn` 3 — increasingly the
  common case, since most proc-macro crates have moved — now build one copy of
  `syn` instead of two.

## 0.3.0 — `#[quickcheck]` attribute macro

### Added

- **`#[quickcheck_richderive::quickcheck]`** — a proptest-style proc-macro-attribute
  for property tests, drop-in for `#[quickcheck_macros::quickcheck]` (same
  attribute name, so swapping the import is the only consumer-side change):
  - **Per-arg generator strategies** via `#[strategy(path)]` on the fn
    parameters (proptest-style shape): each parameter can opt out of its
    type's `Arbitrary::arbitrary` and use a user-supplied
    `fn(&mut Gen) -> ArgT` instead. The argument to `#[strategy(...)]` is a
    path expression (no quoting). Only valid on plain `ident: type`
    parameters — a destructured / pattern-bound parameter is rejected by
    the same diagnostic that rejects pattern-bound parameters generally.
    Shrinking is preserved by wrapping each strategy-bearing arg in a
    private newtype that delegates `shrink` to the underlying type's
    `Arbitrary::shrink`.
  - **Per-test runner config** — `cases`, `max_tests`, `gen_size`, and
    `min_tests_passed` at the call site (no need to hand-roll a
    `QuickCheck::new()…` chain).
  - **`crate = "..."` knob** — point the generated code at a re-exported or
    renamed `quickcheck` (mirrors the derive's `crate` attribute). The
    resolved path is used everywhere the macro names `quickcheck` symbols —
    `Arbitrary`, `Gen`, `QuickCheck`, `TestResult`, and the injected
    `quickcheck_assert!` macro bodies. Default `::quickcheck`.
  - **`quickcheck_assert!` / `quickcheck_assert_eq!` / `quickcheck_assert_ne!`** — assertion
    macros injected into scope of the user's body. On failure they
    `return TestResult::error(...)` with a formatted message that includes
    file/line + the stringified condition (or `left`/`right` debug-printed
    for the `eq` / `ne` forms) + an optional user-supplied `format!`-style
    suffix. Non-panicking failures preserve quickcheck's shrinker. The
    macros are intended for `TestResult`-returning tests; users who want
    plain `assert!` keep using it (panic-based failure still triggers
    shrinking, just with noisier output).
  - Bare form (`#[quickcheck_richderive::quickcheck]` with no args) is
    behaviour-identical to vanilla `#[quickcheck_macros::quickcheck]`.
  - Return type acceptance set matches `quickcheck::Testable`: `bool`, `()`,
    `TestResult`, and `Result<T: Testable, E: Debug>` all pass through
    unchanged.
  - **No `seed` key.** `quickcheck::Gen` has no public seed API; deterministic
    sequences require a custom generator backed by an RNG you control. See
    the README's `#[quickcheck]` attribute section for details.

## 0.2.0 — serde-style attribute surface

### Breaking

- **`with = "..."` semantics changed: it now expects a MODULE, not a single
  function.** The module must export both `arbitrary(g: &mut Gen) -> T` and
  `shrink(v: &T) -> Box<dyn Iterator<Item = T>>` — mirroring serde's
  `#[serde(with = "module")]`. The pair-mod form applies at all three positions
  (container, field, variant).
- The previous "single function for gen" form lives on under the new
  **`arbitrary = "fn"`** attribute (see below).
- New mutual-exclusion rules:
  - `with` + `arbitrary` on the same item → compile error.
  - `with` + `shrink` on the same item → compile error.
  - `default` + `arbitrary` on a field → compile error (in addition to the
    existing `default` + `with` mutex).

### Added

- **`arbitrary = "fn"`** — single-function override for the gen half only,
  available at container / field / variant levels. Signatures:
  - container/variant: `fn(g: &mut Gen) -> Self`
  - field: `fn(g: &mut Gen) -> FieldT`
- The three knobs `with` / `arbitrary` / `shrink` mirror serde's
  `with` / `deserialize_with` / `serialize_with` triad: `with` bundles both
  halves through a module, `arbitrary` and `shrink` are the per-direction
  overrides.

### Migration

Each previous `#[quickcheck(with = "fn")]` (single-fn) becomes
`#[quickcheck(arbitrary = "fn")]`. Reach for the new module form only when you
also want a custom `shrink`:

```rust
// Before (0.1.x):
#[quickcheck(with = "gen_geo")]

// After (0.2.x) — equivalent gen-half only:
#[quickcheck(arbitrary = "gen_geo")]

// After (0.2.x) — gen + shrink together via a module:
#[quickcheck(with = "geo_helpers")]
// where geo_helpers exports:
//   pub fn arbitrary(g: &mut Gen) -> GeoLocation { ... }
//   pub fn shrink(v: &GeoLocation) -> Box<dyn Iterator<Item = GeoLocation>> { ... }
```

## 0.1.0

- Initial release.
- `#[derive(quickcheck_richderive::Arbitrary)]` emitting a native
  `quickcheck::Arbitrary` impl (`arbitrary` + `shrink`) for structs and enums.
- Container attributes: `crate`, `bound` (repeatable), `with`, `shrink`, `box`.
- Field attributes: `with`, `shrink`, `default`.
- Variant attributes: `skip`, `with`, `shrink`.
- `std` (default) / `alloc` features select the generated `shrink` `Box` type
  (`::std::boxed::Box` / `::alloc::boxed::Box`); `box = "..."` overrides it.
  Generated code otherwise uses only `core` paths (`core::iter::Iterator`,
  `core::clone::Clone`, …), so the output is no-std-ready.
- Bound inference: per generated field type (`<FieldTy>: Arbitrary`, sound for
  projections / nested generics) plus `T: Clone + 'static` per type param for the
  `Arbitrary` supertrait; const-generic field types included. Internal idents are
  collision-free against user `const` params.
