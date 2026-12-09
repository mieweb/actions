# Changelog

## Unreleased

### Changed

- iOS builds now default to Xcode 27.2 (iOS 27 SDK), which App Store Connect
  requires from April 2027 (ITMS-90725). `build-ios-from-meteor.yml` (`runner`),
  `build-mobile-from-meteor.yml` (`ios_runner`) and `build-ios-from-expo.yml`
  default to the `xcode-27` runner image, and `xcode_path` defaults to
  `/Applications/Xcode_27.2.app`. To keep Xcode 26, pass
  `runner`/`ios_runner: macos-latest` and
  `xcode_path: /Applications/Xcode_26.app`.
- `prepare-meteor-cordova-env`, `prepare-expo-env` — when `xcode_path` is
  missing, the fallback picks the newest stable Xcode with the same major
  version (compared by version number, not modification time), then the newest
  stable Xcode on the runner, and warns. It no longer assumes Xcode 26.

### Added

- `build-ios-from-expo.yml` — `runner` input (was hard-coded `macos-latest`).

### Fixed

- `sign-archive-upload-ios` — archiving on Xcode 27 no longer fails with
  "The iOS deployment target 'IPHONEOS_DEPLOYMENT_TARGET' is set to 12.0, but
  the range of supported deployment target versions is 15.0 to 27.2.x". Xcode
  27 rejects targets below iOS 15, and dependencies still declare older ones:
  pods (Firebase, GoogleSignIn, AppAuth, … at 9.0–13.0) and Cordova's
  CordovaLib subproject (11.0). Before `gym`, every target in the workspace and
  its subprojects below the app's lowest deployment target is raised to it.
- `sign-archive-upload-ios` — a TestFlight upload on Xcode 27.2 no longer fails
  the job after altool reports `UPLOAD SUCCEEDED with no errors`. altool also
  prints `ERROR: … Failed to create URL for 'CDUploaderStateInfoResumeFilePath'`
  during its cleanup, and fastlane 2.233.0 counted that line as an upload error.
  Fastlane is now 2.242.0, which ignores altool's `ERROR:` lines when the output
  says the upload succeeded (fastlane/fastlane#30196, in 2.240.0). A failed
  upload (`UPLOAD FAILED`) still fails the job. Fastlane 2.242.0's dependencies
  need Ruby 3.3 or newer; the `ruby_version` default stays `3.4`. (#26)

## v2.5.0

### Added

- `sign-archive-upload-ios` — `extension_identifiers` input (match mode): bundle
  IDs of app extensions embedded in the app. Match fetches a profile for each,
  and each target is signed with the profile for its own bundle ID instead of
  one `PROVISIONING_PROFILE_SPECIFIER` for every target, which fails for an
  extension. Without it, nothing changes.

## v2.4.0

### Added

- `prepare-meteor-cordova-env`, `prepare-android-env` — `setup_pnpm` installs
  pnpm (version from `packageManager`), and `install_command` replaces the
  hard-coded `meteor npm install` (still the default).
- `run-meteor-build` — `mobile_settings` (`--mobile-settings`) and
  `extra_args` inputs.
- `sign-archive-upload-ios` — `output_directory` input (default
  `${{ github.workspace }}/ios-ipa`) and `ipa_path` / `dsym_path` outputs.
- `build-ios-from-meteor.yml`, `build-android-from-meteor.yml` — `runner`,
  `setup_pnpm`, `install_command`, `mobile_settings` and `artifact_name`
  inputs, an `artifact` output, and a run summary. Android also adds
  `free_disk_space`.
- `build-ios-from-meteor.yml` — uploads the IPA + dSYM and gym logs as
  artifacts, even when signing or the TestFlight upload fails.
- `build-mobile-from-meteor.yml` — forwards the new inputs (`ios_runner`,
  `android_runner`, `ios_artifact_name`, `android_artifact_name`, …) and
  exposes `ios_artifact` / `android_artifact` outputs.

### Changed

- `build-android-from-meteor.yml` uploads the signed artifact right after
  signing, so it is kept when the target-SDK check or Play upload fails.

## v2.3.0

### Changed

- Android environment setup and reusable workflows now default to Android
  Platform 36 and Build Tools 36.0.0 while preserving caller overrides.
- The combined mobile workflow now exposes and forwards Android platform and
  build-tools inputs.
- Bundle builds now use Bundletool 1.18.2 to verify the signed AAB targets the
  requested Android API level before Google Play upload. APK builds skip this
  AAB-specific check.

## v2.1.0

### Added

- `sign-archive-upload-ios` — new iOS signing mode `cert-api`: imports a raw
  `.p12` distribution certificate from a secret and downloads the App Store
  provisioning profile via the App Store Connect API key (Fastlane `sigh`,
  read-only). No provisioning-profile secret required. The existing API key is
  reused, so no new secrets are needed beyond the cert.
- `.github/workflows/build-mobile-from-meteor.yml` — now declares all signing
  secrets explicitly (every secret optional), so callers with channel-specific
  secret names can map them per channel (e.g.
  `ANDROID_KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_DEV_BASE64 }}`).
  Callers with conventional names can still use `secrets: inherit`.

### Changed

- `build-ios-from-meteor.yml` now forwards `IOS_DIST_CERT_P12_BASE64`,
  `IOS_DIST_CERT_PASSWORD`, and `IOS_PROVISIONING_PROFILE_BASE64` to the iOS
  action, enabling `secrets` and `cert-api` modes through the reusable workflow.
- `import-signing.sh` treats the provisioning profile as optional (cert-only
  import for `cert-api` mode).

### Fixed

- `publish-android-to-play` — a partial staged rollout with
  `release_status: completed` is now automatically coerced to `inProgress`,
  which Google Play requires (previously rejected the upload).

## v2.0.0

### Breaking changes

The composite actions and reusable workflows were renamed to verb-first,
descriptive names. Update any `uses:` references from `@v1` to `@v2` and the new
paths:

| Old (`@v1`) | New (`@v2`) |
|---|---|
| `setup-meteor` | `prepare-meteor-cordova-env` |
| `setup-expo` | `prepare-expo-env` |
| `meteor-build` | `run-meteor-build` |
| `ios` | `sign-archive-upload-ios` |
| `.github/workflows/ios-meteor.yml` | `.github/workflows/build-ios-from-meteor.yml` |
| `.github/workflows/ios-expo.yml` | `.github/workflows/build-ios-from-expo.yml` |

### Added — Android support

- `prepare-android-env` — composite action: JDK, Node, Android SDK, Gradle, Meteor.
- `build-sign-android` — composite action: build + sign AAB/APK with dual
  signing (`direct-keystore` or `fastlane`), mirroring the iOS `match`/`secrets`
  split.
- `publish-android-to-play` — composite action: upload a signed AAB to a Google
  Play track via Fastlane `supply`, with staged-rollout support.
- `.github/workflows/build-android-from-meteor.yml` — reusable workflow:
  end-to-end Meteor/Cordova Android build, sign, and publish.
- `.github/workflows/build-mobile-from-meteor.yml` — reusable workflow:
  channel-agnostic orchestrator that builds iOS and Android in parallel.

## v1.0.0

- Initial release: iOS-only composite actions (`setup-meteor`, `setup-expo`,
  `meteor-build`, `ios`) and reusable workflows (`ios-meteor.yml`,
  `ios-expo.yml`).
