## 0.9.0+zuraffa.1

The zuraffa fleet's fork of `nocterm` 0.9.0 (MIT, Norbert Kozsir).

### Changed

- Package renamed `nocterm` → `nocterm_plus`; every internal
  `package:nocterm/` import points at `package:nocterm_plus/`.
- `equatable` raised to `^3.0.0`. The package never imported `equatable`, so the
  constraint was vestigial — raising it is what lets one solve carry
  `zuraffa_code_editor` (equatable 3) and `zuraffa_tui` (this package) together.

### Unchanged

`lib/` is otherwise byte-identical to nocterm 0.9.0.
