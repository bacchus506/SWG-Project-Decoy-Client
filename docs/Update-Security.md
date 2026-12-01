# Update Security

## Manifest signing

Sign the final UTF-8 manifest bytes after approval, including their actual whitespace and line endings. Keep the release signing key in a restricted signing environment separate from the update service and the GitHub App credentials. Deliver the detached signature alongside the exact bytes that were signed. Changes to the manifest invalidate its signature.

The updater must verify the signature using a public key provisioned through a trusted updater distribution or key rotation mechanism. A key supplied by the manifest or update response cannot establish trust by itself. Reject missing or invalid signatures, unknown or revoked keys and unsupported signature formats. HTTPS protects the transport and signature verification independently authenticates the manifest.

The signing algorithm, detached signature encoding, key storage, trust-root provisioning, rotation and revocation procedures depend on the eventual updater technology. Assess compatibility before selecting or implementing them.

## Update verification

1. Obtain current authorization for the release from the authenticated service. Verify the detached signature before using the manifest and then enforce the schema, product, selected channel, version and minimum updater requirements. Reject ambiguous JSON objects with duplicate member names.
2. Reject withdrawn or stale release authorizations. Reject automatic downgrades within a channel by comparing SemVer against the installed version and the highest accepted version for that channel. An earlier signed manifest can still carry a valid signature, so use current service approval in addition to signature verification.
3. Use an incremental update only when the installed version matches `fromVersion` and the managed files match its trusted inventory. Use the verified full package when the source version or source files fail that check.
4. Verify each asset's byte count and SHA-256 before opening it. Stage updates within a controlled managed root. Reject unsafe Windows paths, including reserved device names, alternate data streams and case-insensitive collisions. Reject archive entries that escape the managed root or use links, junctions or other reparse points. [Windows file naming rules](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file)
5. Verify the staged set of managed files against the complete manifest inventory, including each path, size and SHA-256. Activate the verified tree as a unit and recover safely from interruption. Permit launch only with a verified, policy-eligible client installation.

## Service authorization

Authenticate the requester and check release entitlement on every request, including cached responses and resumed downloads. Keep request authorization, approved release selection and withdrawal enforcement in the service. Never expose the GitHub App credential, installation token or upstream signed download URLs in client output or logs. Use least-privilege release publishing access independently of the service's read-only GitHub App access.

Before implementation, decide the client authentication and entitlement model, service authorization freshness and whether offline launch is supported.
