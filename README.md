# nocterm_plus

The zuraffa fleet's fork of [`nocterm`](https://pub.dev/packages/nocterm) 0.9.0 —
a Flutter-like framework for building rich terminal user interfaces.

## Why a fork

`nocterm` 0.9.0 pins `equatable: ^2.0.3` although it never imports `equatable`.
That pin makes it unsolvable beside a package on `equatable: ^3.0.0`, which is the
state that blocked `zuraffa_commerce`'s release: its example resolves
`zuraffa_code_editor` (equatable 3) and `zuraffa_tui` → `nocterm` (equatable 2) in
one solve.

This fork is the same code with the constraint raised to `^3.0.0`.

## Upstream

- Source: nocterm 0.9.0, MIT, Copyright (c) 2025 Norbert Kozsir (see `LICENSE`).
- Differences from upstream are listed in `CHANGELOG.md`.
- Improvements belong upstream; this package tracks the named version, it does not
  diverge from it.
