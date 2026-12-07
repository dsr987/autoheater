# Public release publishing

The public repository receives release binaries from successful CI runs in the private source repositories. Source code and implementation details remain private.

## One-time setup

Create a fine-grained GitHub token for the account that can read both private source repositories:

- `dsr987/autoheater-android`: Actions (read-only)
- `dsr987/autoheater-esp32`: Actions (read-only)

GitHub grants Metadata (read-only) automatically. No Contents permission is required.

Add the token to this public repository as an Actions secret named `SOURCE_REPOS_TOKEN`. Do not commit the token or put it in workflow inputs.

The workflow uses the public repository's built-in `GITHUB_TOKEN` to create a prerelease and update `update-manifest.json`.

## Pull request validation

Changes to this workflow and its publishing instructions trigger an automatic actionlint check. Pull request validation does not access source-repository secrets and cannot publish releases.

## Publishing a candidate

1. Wait until the Android and firmware CI runs have completed successfully.
2. Open **Actions → Publish public Autoheater release → Run workflow**.
3. Enter the Android run ID, firmware run ID, and the firmware version built by that run.
4. Review the resulting prerelease and its assets before installing anything.

The workflow verifies that both source runs succeeded, downloads their single non-expired artifacts, checks the APK package ID and signature presence, validates the firmware checksum, and checks that the firmware image fits the configured OTA slot.

## Current limitations

- The Android build is currently a debug build with application ID `ru.autoheater.app.debug`; it installs separately from a production package and is published only as a prerelease.
- The APK signature is checked for presence. A future production signing setup must preserve the signing certificate of any already-installed package before changing the build type.
- The manifest is a publication contract for future updater work; the current Android app does not yet consume it.
- Publishing does not install the APK or flash the ESP32. Those steps require explicit device-side testing.

## Workflow checks

Release publishing is exposed only through `workflow_dispatch`. Static validation of the release workflow is handled by the separate `Validate release workflow` Actions workflow on pushes and pull requests.
