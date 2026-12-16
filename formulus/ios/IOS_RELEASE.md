# iOS release: TestFlight and App Store

Formulus iOS (`org.opendataensemble.Formulus`, team `57WY3GA5K7`) is built and uploaded by
[`.github/workflows/formulus-ios.yml`](../../.github/workflows/formulus-ios.yml) using the lanes in
[`fastlane/Fastfile`](fastlane/Fastfile). Android counterpart: [ANDROID_RELEASE.md](../android/ANDROID_RELEASE.md).

| Trigger | What happens |
|---------|--------------|
| PR / push to `dev`, `main` | Unsigned Release build for the device SDK (no secrets) |
| Actions → **Formulus iOS** → Run workflow, lane `check` | Verifies the API key and shows the latest App Store Connect build number (Ubuntu, ~2 min, API key secrets only) |
| Actions → **Formulus iOS** → Run workflow, lane `testflight` | Signed build → TestFlight (internal testing) |

Local Xcode keeps **automatic** signing. CI switches the app target to manual signing only for the duration of the build.

## One-time setup

You need an **Admin** (or the Account Holder) in App Store Connect / Apple Developer, and a **repository admin** on `OpenDataEnsemble/ode`.

### 1. App Store Connect API key

App Store Connect → **Users and Access** → **Integrations** → **App Store Connect API** → **Team Keys** → **+**

- Name: `Formulus CI`; Access: **App Manager** (enough for TestFlight uploads and review submission)
- Download the `.p8` file. **It can only be downloaded once.**
- Note the **Key ID** (shown in the list) and the **Issuer ID** (shown above the list).

### 2. Apple Distribution certificate (`.p12`)

Xcode's own uploads use a cloud-managed certificate that cannot be exported, so CI gets its own. Creating it does not revoke existing certificates; the team can hold a small number of distribution certificates, so check **Certificates** first.

1. Keychain Access → **Certificate Assistant** → **Request a Certificate From a Certificate Authority…** → email + name `Formulus CI`, **Saved to disk**.
2. [developer.apple.com/account/resources/certificates](https://developer.apple.com/account/resources/certificates/list) → **+** → **Apple Distribution** → upload the `.certSigningRequest` → download the `.cer`.
3. Double-click the `.cer` to add it to the login keychain. In **My Certificates**, right-click **Apple Distribution: …** (it must show the private key underneath) → **Export…** → `.p12` with a strong password.

### 3. App Store provisioning profile

[Profiles](https://developer.apple.com/account/resources/profiles/list) → **+** → Distribution → **App Store Connect** → App ID `org.opendataensemble.Formulus` → select the certificate from step 2 → name `Formulus App Store CI` → download the `.mobileprovision`.

### 4. GitHub environment and secrets

Repository **Settings** → **Environments** → **New environment** `testflight`:

- **Deployment branches and tags** → *Selected branches and tags*: `dev`, `main`, and tag pattern `v*`.
- **Environment secrets**:

| Secret | Value |
|--------|-------|
| `FORMULUS_IOS_ASC_KEY_ID` | Key ID from step 1 |
| `FORMULUS_IOS_ASC_ISSUER_ID` | Issuer ID from step 1 |
| `FORMULUS_IOS_ASC_KEY_P8` | Full text of the `.p8` file, including the `BEGIN`/`END` lines |
| `FORMULUS_IOS_DIST_CERT_P12_B64` | `base64 -i formulus-ci.p12 \| pbcopy` |
| `FORMULUS_IOS_DIST_CERT_PASSWORD` | The `.p12` export password |
| `FORMULUS_IOS_PROFILE_B64` | `base64 -i Formulus_App_Store_CI.mobileprovision \| pbcopy` |

Delete the local `.p8`/`.p12` copies once they are stored (or keep them only in the team's password manager).

## Uploading to TestFlight

1. Make sure the build number is new (below).
2. Actions → **Formulus iOS** → **Run workflow** → pick the branch or tag → lane **testflight** → optional "What to Test" text.
3. The build appears in App Store Connect → TestFlight after Apple's processing (usually 5–30 minutes). The IPA, dSYMs and logs are kept as a workflow artifact for 14 days.

## Build numbers

`CURRENT_PROJECT_VERSION` (both configurations) equals the Android `versionCode` and advances in blocks of four (see [ANDROID_RELEASE.md](../android/ANDROID_RELEASE.md#four-code-block-policy)). App Store Connect rejects a build number it has already seen, so the lanes compare it with the latest uploaded build **before** building and stop with the next valid block if it is not higher.

Xcode's **Distribute App** dialog has a *Manage Version and Build Number* option that can raise the uploaded build number on its own. Leave it **off** for manual uploads, or App Store Connect will move ahead of the repository.

## Local dry run

From `formulus/ios`, with the files from the setup steps:

```bash
export FORMULUS_IOS_ASC_KEY_ID=… FORMULUS_IOS_ASC_ISSUER_ID=…
export FORMULUS_IOS_ASC_KEY_P8_PATH=~/secure/AuthKey_XXXX.p8
export FORMULUS_IOS_DIST_CERT_P12_PATH=~/secure/formulus-ci.p12
export FORMULUS_IOS_DIST_CERT_PASSWORD=…
export FORMULUS_IOS_PROFILE_PATH=~/secure/Formulus_App_Store_CI.mobileprovision

bundle exec fastlane ios check_build_number   # read-only App Store Connect call
bundle exec fastlane ios build_signed         # signed IPA in ios/build/fastlane, no upload
```

The lanes use a temporary `formulus-signing` keychain that is deleted afterwards, and restore `project.pbxproj`.

## Rotation

The distribution certificate and the profile expire after **one year**. The lanes fail early with the expiry date. To rotate, repeat steps 2–4 and replace the three signing secrets. The API key does not expire, but revoke and replace it if it leaks.

## Manual fallback

Uploading from Xcode (Product → Archive → Distribute App) keeps working with automatic signing. Do not upload the same version from both Xcode and CI.
