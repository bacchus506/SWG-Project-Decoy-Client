# Release Process

## Version and channel

Use SemVer `X.Y.Z` for the client version and tag each distribution release `client-vX.Y.Z`. A version belongs to one channel and is reserved across both channels. Publish stable builds as regular GitHub Releases and beta builds as GitHub prereleases. Moving a beta payload to stable requires a new version, approval and signature for the stable manifest. Apply SemVer precedence when comparing versions. [Semantic Versioning 2.0.0](https://semver.org/)

Use private GitHub Release assets for packages, the manifest and its detached signature. Keep archives and staging files out of Git history. See the [asset names and limits](../releases/README.md).

## Prepare and approve

1. Identify the candidate development build by its revision or build ID. Record its provenance, scope of permitted distribution, intended channel and planned version. A designated release approver reviews the build and its distribution authorization before publishing.
2. Assemble the managed client in a clean staging directory outside the distribution checkout. Keep user data and local configuration outside the managed installation. Smoke-test the candidate on supported Windows configurations.
3. Read the complete staged tree to generate the file inventory. Record each file's managed path, byte count and SHA-256 digest. Compare against the prior approved release in the channel and each supported incremental source to determine removed paths.
4. Generate the full package from the complete staged tree. Generate each incremental package from the added and changed files for one exact approved source version in the same channel. Number the package assets in application order and calculate their byte counts and SHA-256 digests after packaging. Test a fresh full install and every advertised incremental path. Each result must match the target inventory.
5. Assemble the manifest with the package metadata and complete inventory. Validate it against the schema and the application rules, confirm that its channel and version match the planned release, and prepare release notes covering changes, compatibility, supported source versions and known issues. Obtain final approval for the reviewed manifest and exact package bytes.
6. Sign the exact approved manifest bytes using the release signing process. Verify the detached signature with the updater's trusted public key and record the approval, signing key identifier and artifact digests in the release record. See the [manifest signing requirements](Update-Security.md#manifest-signing).

## Publish

1. A release publisher creates a draft GitHub Release under the reserved tag, attaches the package assets, `manifest-v1.json` and `manifest-v1.json.sig`, and adds the release notes to the release body.
2. Retrieve the uploaded assets through authorized access. Confirm the expected asset set, verify the downloaded manifest signature and recheck each package size and digest. Publish the draft with the channel's GitHub prerelease setting.
3. Authorize the exact published release in the update service for the intended channel after verification. Confirm that an authorized client receives the intended manifest and assets and that unpublished or unapproved versions are denied. Record the publication and service approval.

## Withdraw or supersede

- To withdraw a release, revoke it in the update service, remove it from channel selection, deny direct requests for its manifest and assets, and invalidate cached authorization or delivery state for that release. Record the reason and affected clients. Restrict upstream access if needed and supported by the release's GitHub settings.
- To supersede an incorrect release, approve and publish a corrected build with a higher SemVer for the affected channel and direct that channel to the new release after verification. If the bad release is unsafe to install, withdraw it immediately. Keep published version identifiers and their associated bytes immutable. Offer a verified full package whenever the installed version is ineligible for an incremental update.
