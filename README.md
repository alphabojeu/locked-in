# LOCKDIN

LOCKDIN is an always-on-top focus and break timer for macOS and Windows. The
source bundle is [`LOCKDIN.zip`](LOCKDIN.zip).

## Public releases

The **Build and release LOCKDIN** workflow builds a universal macOS `.dmg` and
a Windows x64 `.exe`. A pushed version tag (for example `v1.0.0`) starts both
builds and publishes their signed installers as a GitHub Release. Running the
workflow manually builds the installers and stores them as workflow artifacts;
it does not publish a release.

Before tagging a public release, add these values under **Settings > Secrets
and variables > Actions**:

| Secret | Purpose |
|---|---|
| `MACOS_CSC_LINK` | Base64-encoded Developer ID Application `.p12` certificate |
| `MACOS_CSC_KEY_PASSWORD` | Password for the macOS certificate |
| `APPLE_ID` | Apple developer account email |
| `APPLE_APP_SPECIFIC_PASSWORD` | App-specific password for notarization |
| `APPLE_TEAM_ID` | Apple Developer Team ID |
| `WINDOWS_CSC_LINK` | Base64-encoded Windows code-signing `.p12` or `.pfx` certificate |
| `WINDOWS_CSC_KEY_PASSWORD` | Password for the Windows certificate |

Never commit signing certificates or passwords. The release workflow checks
that these secrets exist before building a tagged release.

Before the first public release, test the installers on clean machines, add a
source-code license if publishing the code, and publish privacy/support
information and a contact for reports.

After committing and pushing the release workflow and archive, and configuring
the signing secrets, create the first release with:

```sh
git tag v1.0.0
git push origin v1.0.0
```

That tag starts the signed macOS and Windows builds and publishes the GitHub
Release when both succeed.

## Build from source

Extract `LOCKDIN.zip`, enter its `locked-in` directory, then run `npm ci` and
`npm start`.
