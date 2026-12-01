# Manifest Format

The [manifest v1 schema](../manifests/schemas/manifest-v1.schema.json) uses JSON Schema Draft 2020-12. Each manifest describes the complete managed Windows installation for one approved release. Every package strategy must produce the same inventory.

## Fields

| Field | Meaning |
| --- | --- |
| `product` | Fixed product identifier `swg-project-decoy`. |
| `schemaVersion` | Integer `1` for this manifest format. |
| `channel` | `stable` or `beta`. |
| `clientVersion` | Client release version in normal SemVer `X.Y.Z` form. |
| `publishedAt` | Publisher-set release timestamp in RFC 3339 UTC with a `Z` suffix. |
| `minimumUpdaterVersion` | Minimum compatible updater version in normal SemVer `X.Y.Z` form. |
| `packages.full` | Ordered, nonempty array of assets that together provide a complete installation. |
| `packages.incremental` | Array of optional update sets. Each set has an exact `fromVersion` and an ordered, nonempty `assets` array. |
| `files` | Full inventory of managed regular files at the target version. |
| `removedFiles` | Array of retired managed paths. Use an empty array when no managed files were removed. |

Each package asset has a `name`, `sizeBytes` and `sha256`. The name is a flat asset name under the corresponding release tag. Each installed file has a relative `path`, `sizeBytes` and `sha256`. Sizes are integer byte counts and SHA-256 digests are 64 lowercase hexadecimal characters.

## Inventory and removal rules

- Paths are relative to the managed installation root and use forward slashes. The manifest accounts for every managed file, including files unchanged by an incremental update. User data belongs outside that root.
- Set `removedFiles` to the union of managed paths present in the prior approved release of the same channel or in an advertised incremental source, and absent from the target inventory. A fresh installation has no baseline to remove files from.
- For an incremental update, compare the verified source inventory with the target. Remove only managed paths present in that source inventory, absent from the target and declared in `removedFiles`. Reject a delta if these requirements disagree. A full install stages a new managed tree and works without an incremental source.

## Validation and signature

Require a valid RFC 3339 calendar date and time. Enable format assertions and check any date and time rules the chosen validator leaves to the application. [JSON Schema format behavior](https://json-schema.org/draft/2020-12/json-schema-validation#name-implementation-requirements)

Verify agreement with the release tag and channel, unique canonical Windows paths, absence of file-versus-directory collisions, names matching the release's naming convention, unique asset names, and unique approved `fromVersion` values lower than the target version. Validate paths against Windows filesystem rules at extraction and removal time. These checks require release context or filesystem semantics beyond JSON Schema.

Publish `manifest-v1.json` as UTF-8 JSON without a byte order mark and attach `manifest-v1.json.sig` as a separate asset. The updater must verify the detached signature over the exact manifest bytes with a trusted public key before using any fields. See [Update Security](Update-Security.md).
