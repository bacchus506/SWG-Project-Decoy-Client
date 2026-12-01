# Distribution Architecture

1. The Project Decoy launcher checks its selected channel through the authenticated update service over HTTPS.
2. The service checks the requester's entitlement and resolves the channel against its current approvals. It retrieves the corresponding published release and assets from this private repository using a server-side, read-only GitHub App installation token.
3. The service delivers the release manifest and detached signature through its own HTTPS endpoints.
4. The updater verifies the signature, validates the manifest and requests the package assets needed for the verified release.
5. The updater checks the size and SHA-256 of every downloaded asset before unpacking and verifies the complete managed file inventory before activating the staged installation.
6. The launcher starts the game only after the managed client has passed verification.

## Repository access

Limit the GitHub App installation to this distribution repository. Its minimum repository permissions are **Metadata: read** and **Contents: read**. Contents read also authorizes the GitHub Releases and release asset read endpoints. Use short-lived installation tokens and store the App's private key server-side. [GitHub App permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps#repository-permissions-for-metadata) · [Release API](https://docs.github.com/en/rest/releases/releases#get-a-release-by-tag-name) · [Release asset API](https://docs.github.com/en/rest/releases/assets#get-a-release-asset) · [Installation authentication](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation)

The service authorizes each manifest and asset request against the selected channel, release approval and an allowlist of asset names from the verified manifest. It retrieves assets by their GitHub IDs and streams them to authorized clients. Keep GitHub tokens, private keys and upstream asset redirect URLs within the service. The launcher and updater use only service credentials. The service must reject arbitrary GitHub paths, repository enumeration and proxy requests.

Development builds originate in `bacchus506/SWG-Development` and enter distribution through the [release approval process](Release-Process.md). The public `bacchus506/project-decoy` GitHub Pages site operates independently of the update service.
