# EcoBarangay installer distribution

This repository's release assets provide public, account-free downloads for the EcoBarangay website. The application's main source repository remains private.

The publisher copies only the three already-built installers from an installer-only temporary transfer endpoint. It verifies every file against the recorded byte size and SHA-256 before publishing a release. No source, app signing keys, OTP credentials, or user records are transferred.

After publication, clear `sourceBaseUrl` in `transfer.json` and stop the temporary transfer endpoint. Published GitHub release URLs remain available independently. For a new version, repeat the native build/installation checks, update the version, hashes, sizes and temporary source URL, then run the publisher. Existing release assets are immutable.

Mac and Windows installers are unsigned previews. The Android APK is release-signed. iPhone/iPad installation uses the website's Safari instructions instead of an IPA.
