# iOS release: TestFlight and App Store

Formulus iOS (`org.opendataensemble.Formulus`, team `57WY3GA5K7`) is built and uploaded by
[`.github/workflows/formulus-ios.yml`](../../.github/workflows/formulus-ios.yml) using the lanes in
[`fastlane/Fastfile`](fastlane/Fastfile). Android counterpart: [ANDROID_RELEASE.md](../android/ANDROID_RELEASE.md).

| Trigger | What happens |
|---------|--------------|
| PR / push to `dev`, `main` | Unsigned Release build for the device SDK (no secrets) |
| Actions → **Formulus iOS** → Run workflow, lane `check` | Verifies the API key and shows the latest App Store Connect build number (Ubuntu, ~2 min, API key secrets only) |
| Actions → **Formulus iOS** → Run workflow, lane `testflight` | Signed build → TestFlight (internal testing) |

Signing uses **Xcode cloud signing**: CI archives without signing, then `xcodebuild -exportArchive -allowProvisioningUpdates` authenticates with the App Store Connect API key and Apple signs the IPA with the team's **cloud-managed Apple Distribution certificate**, the same one Xcode's *Distribute App* uses. No certificates, private keys or provisioning profiles are stored in GitHub, and nothing needs yearly renewal. The project file is not modified; local Xcode keeps automatic signing.

## One-time setup

You need an **Admin** (or the Account Holder) in App Store Connect, and a **repository admin** on `OpenDataEnsemble/ode`.

### 1. App Store Connect API key

App Store Connect → **Users and Access** → **Integrations** → **App Store Connect API** → **Team Keys** → **+**

- Name: `Formulus CI`; Access: **Admin**. Cloud-managed signing requires it; App Manager can upload but cannot sign.
- Download the `.p8` file. **It can only be downloaded once.**
- Note the **Key ID** (shown in the list) and the **Issuer ID** (shown above the list).

Because an Admin key can also manage certificates, profiles and app settings, keep it **only** in the GitHub environment below and in the team's password manager.

### 2. GitHub environment and secrets

Repository **Settings** → **Environments** → **New environment** `testflight`:

- **Deployment branches and tags** → *Selected branches and tags*: `dev`, `main`, and tag pattern `v*`.
- **Environment secrets** (not repository secrets, so other branches and workflows cannot read them):

| Secret | Value |
|--------|-------|
| `FORMULUS_IOS_ASC_KEY_ID` | Key ID from step 1 |
| `FORMULUS_IOS_ASC_ISSUER_ID` | Issuer ID from step 1 |
| `FORMULUS_IOS_ASC_KEY_P8` | Full text of the `.p8` file, including the `BEGIN`/`END` lines |

Then run the workflow with lane **check** to confirm the key works.

## Uploading to TestFlight

1. Make sure the build number is new (below).
2. Actions → **Formulus iOS** → **Run workflow** → pick the branch or tag → lane **testflight** → optional "What to Test" text.
3. The build appears in App Store Connect → TestFlight after Apple's processing (usually 5–30 minutes). The IPA, dSYMs and logs are kept as a workflow artifact for 14 days.

## Build numbers

`CURRENT_PROJECT_VERSION` (both configurations) equals the Android `versionCode` and advances in blocks of four (see [ANDROID_RELEASE.md](../android/ANDROID_RELEASE.md#four-code-block-policy)). App Store Connect rejects a build number it has already seen, so the lanes compare it with the latest uploaded build **before** building and stop with the next valid block if it is not higher.

Xcode's **Distribute App** dialog has a *Manage Version and Build Number* option that can raise the uploaded build number on its own. Leave it **off** for manual uploads, or App Store Connect will move ahead of the repository.

## Local dry run

From `formulus/ios`:

```bash
export FORMULUS_IOS_ASC_KEY_ID=… FORMULUS_IOS_ASC_ISSUER_ID=…
export FORMULUS_IOS_ASC_KEY_P8_PATH=~/secure/AuthKey_XXXX.p8

bundle exec fastlane ios check_build_number   # read-only App Store Connect call
bundle exec fastlane ios build_signed         # cloud-signed IPA in ios/build/fastlane, no upload
```

`build_signed` checks that the IPA is signed by an *Apple Distribution* certificate. Archive and export logs are in `ios/build/fastlane/logs/`.

## Key rotation

The API key does not expire. Revoke and replace it (step 1, then update the three secrets) if it leaks or when the person who created it leaves the team. Cloud-managed certificates are renewed by Apple.

## Manual fallback

Uploading from Xcode (Product → Archive → Distribute App) keeps working with automatic signing. Do not upload the same version from both Xcode and CI.
