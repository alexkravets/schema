# Changelog

Notable changes to `@kravc/schema`, starting from 3.0.0. Versions follow
[Semantic Versioning](https://semver.org).

## 3.0.2 - 2026-12-17

### Changed

- Update `z-schema` to 12.9.0.
- Update development dependencies, which resolves all reported security
  advisories. None of them affected the published package.
- Remove the `brace-expansion` and `undici` overrides, no longer needed.

## 3.0.1 - 2026-08-15

### Added

- Export the `StringFormat` type.

### Fixed

- Accept any string as a `format` in schema types, and suggest the formats
  JSON Schema defines.

## 3.0.0 - 2026-08-15

### Breaking

- Remove `loadSync` and `createSchemasMap`. Schemas are no longer loaded from
  YAML, define them in TypeScript instead.
- Ship the schema source types, which were previously unresolved for consumers.
  Mismatches that went unnoticed before may now fail to compile.

### Added

- Infer TypeScript types from schema definitions with `Infer` and
  `InferOutput`, resolving `$ref` through `SchemaRegistry`.
- Export the schema types, such as `PropertiesSchema` and `EnumSchema`.
- Accept numeric, boolean and nested array `items` in array property types.

### Fixed

- `Schema` constructor no longer mutates the source it is given.

### Removed

- `js-yaml` dependency.
