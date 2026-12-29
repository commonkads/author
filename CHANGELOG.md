# Changelog

## Table of Contents

- [0.3.0 — 2026-12-29](#030--2026-12-29)
- [0.2.0 — 2026-11-27](#020--2026-11-27)
- [0.1.0 — 2026-11-26](#010--2026-11-26)

---

## [0.3.0] — 2026-12-29

- Updated `@commonkads/engine` to `^0.7.0` — engine now enforces declared `outputRoles` and routes `dynamicInputRoles` into prompts
- Includes the engine 0.5.0 knowledge-model migration and the 0.6.0 renames (`Method`, `Step`, `TaskConfig`) that were not released separately
- Fixed the `simple-domain` test fixture so the test runner's tests pass with the engine's `knowledge-model.yml` layout

---

## [0.2.0] — 2026-11-27

- Updated `@commonkads/engine` to `^0.4.0`
- Updated `IWritableStore` to extend `IStorageBackend` instead of `IFileStore` to match engine v0.4.0

[Full change log →](docs/specs/features/update-engine/07-changes.md)

---

## [0.1.0] — 2026-11-26

- Initial release: `validate` and `test` CLI subcommands for CommonKADS knowledge bases

[Full change log →](docs/specs/features/initial-version/07-changes.md)
