# Release Assets

Attach the approved full and incremental packages, signed manifest and detached signature to the private GitHub Release tagged `client-vX.Y.Z`. Place release notes in the release body. Access to these assets requires authorization.

| Asset | Name |
| --- | --- |
| Full package part | `swg-project-decoy-windows-<channel>-v<X.Y.Z>-full-part<NNN>.<format>` |
| Incremental package part | `swg-project-decoy-windows-<channel>-v<X.Y.Z>-from-v<A.B.C>-part<NNN>.<format>` |
| Manifest | `manifest-v1.json` |
| Detached signature | `manifest-v1.json.sig` |

Use the target version for `<X.Y.Z>` and the exact supported source version for `<A.B.C>`. Use `stable` or `beta` for `<channel>`. Number the assets in each package starting at `001`, including single-asset packages. Keep names lowercase and use the extension for the approved archive format. The archive and multipart packaging format will be selected with the updater technology.

Each package asset must be under 2 GiB. The full and incremental sets may each span multiple assets within GitHub's 1,000-assets-per-release limit, including the manifest and signature. [GitHub release limits](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases#storage-and-bandwidth-quotas)

See the [release process](../docs/Release-Process.md) for approval, publication and withdrawal.
