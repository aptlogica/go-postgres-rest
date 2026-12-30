# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `SchemaRepo` interface and `DatabaseService.SchemaService` for schema management (see `docs/schema-management.md`):
  - `ExecuteInTransaction` to run several statements in one transaction, with commit or forced rollback (dry run); `ValidateSQL` / `ApplySQL` on the service.
  - Unique constraints, including multi-column keys: `AddUniqueConstraint`, `DropConstraint`, `ListUniqueConstraints`.
  - Primary keys on existing tables: `GetPrimaryKey`, `SetPrimaryKey` (one transaction; keeps chosen columns unique; refuses while foreign keys depend on the key).
  - Data pre-checks: `FindDuplicateRows`, `FindEmptyRows`.
  - Trigger functions: `CreateTriggerFunction` (with replace and comment), `DropFunction`, `SetFunctionComment`, `ListTriggerFunctions`.
  - Triggers: `CreateTrigger` (with replace), `DropTrigger`, `ListTriggers` (with name-prefix exclusion).
  - `SetColumnDefault` to set or drop a column default.
- Filters (see `docs/filter-requirements-gap.md`):
  - `ComplexFilter.Not` (`"not": true`) negates a group as `NOT COALESCE((…), false)`, so "none of" filters also match rows where the values are empty or NULL.
  - `QueryFilter.Cast` (`"cast"`) with `text` (e.g. `ilike` / `is_null` on uuid columns) or `safe_numeric` (numbers stored as text compare as numbers, surrounding spaces are trimmed so `" 30 "` is 30; values that are not numbers become NULL). Applies to comparison, `like`/`ilike`, `in`/`not_in` and `is_null`/`is_not_null`; other values are ignored.
  - `jsonb_contains` on a regular column: `"col" @> $n::jsonb`. A string value is passed as JSON text; other values are JSON-encoded.
- Typed database errors: `models.DBError` with SQLSTATE code, kind (`primary_key`, `unique`, `not_null`, `foreign_key`, `check`, `dependency`, `syntax`), constraint, table, column and detail. Returned from DML, bulk, raw SQL and schema operations; unwraps to the original error.

### Security
- `ComplexFilter.Logic` is no longer copied into the SQL. Only `AND` / `OR` (any case) are accepted; anything else is treated as `AND`.
- A top-level `complex_filter` is now wrapped in parentheses before being joined with `filters`, range and full-text conditions. Before, a top-level `OR` could bypass the other conditions (`a OR b AND tenant_id = 7`).

### Fixed
- `CreateCollection` now quotes column, primary-key and foreign-key column names, so mixed-case and reserved names work and match how `Insert`, `ModifyColumn` and other operations already quote them. Lowercase names are unaffected; a `Check` expression must quote any mixed-case column it references.
- Initial open-source hygiene files added.
