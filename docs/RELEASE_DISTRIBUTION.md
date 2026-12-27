# EasyPlay Tizen release and distribution

This is the standalone Samsung TV Player in `mjyoke1111/EasyPlay-Tizen`, not the release feed for the general EasyPlay app.

## Release

[Release Tizen BYO Package](../.github/workflows/release.yml) checks the EasyPlay Tizen widget's package ID (`EasyPlayTV`), version, TV profile and input, public privileges, installed files, and bring-your-own-sources separation, then publishes `EasyPlay-Tizen.wgt`. Use the normal release process for a matching `vMAJOR.MINOR.PATCH` tag. Keep exactly one asset on the Tizen release. The main app repository can mirror the TV widget as part of its release process; don't run both routes for the same release. Do not use the release action to preview an existing tag.

For an existing release, run **Preview exact distribution assets** in Actions with its complete stable tag (`vMAJOR.MINOR.PATCH`). The preview uses the built-in, read-scoped GitHub token. It verifies the release metadata and selected published bytes, rejects drafts/prereleases and digest mismatches, and performs no store writes. It does not create, replace, or move a release. Check each storefront separately: a check or a submission receipt does not establish a live listing.

The preview checks the one-asset contract, the widget version and package identity. It is not a Samsung TV hardware test and does not certify another package or catalog.

## Distribution

- The existing Apps2Samsung community catalog reads the dedicated GitHub release. Confirm its displayed version after release, then check playback and TV input on supported hardware.
- The same WGT can be downloaded directly from [GitHub Releases](https://github.com/mjyoke1111/EasyPlay-Tizen/releases) for installation through Tizen Studio. Use the release digest to verify the file.
- This repository does not publish Android APKs, webOS packages or other platform builds. No additional Samsung seller portal or store secret is required for this GitHub-fed catalog route. If the main app's mirror uses a credential, keep that credential only in the calling repository and limited to the authorized Tizen destination.
