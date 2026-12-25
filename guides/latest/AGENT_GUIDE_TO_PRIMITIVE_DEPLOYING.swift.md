# Deploying Primitive apps to production

Deploy the web template to its hosting environment, or distribute the native app through TestFlight and the App Store.

## Protect the app

Before real users reach the app, raise its protection level in `app.toml`:

```toml
# primitive/prod/app.toml
[app]
protection = "protected"
```

```bash
primitive config push --only app
```

A CLI login can still read the app, but its writes, such as a `config push` or a deploy, then need a step-up pinned to the app (`primitive login --step-up --scope write --app <app-id>`); a CI session pinned to the app writes without one. Only the app's console owner changes the level. See [Admin access](AGENT_GUIDE_TO_PRIMITIVE_CONFIGURATION.md#admin-access-scopes-step-ups-and-ci-sessions) for the full access rules.


## iOS (TestFlight and the App Store)

Simulator builds run unsigned. A team ID + Apple Developer account ($99/year) is required only for physical devices, TestFlight, and the App Store.

### 1. Signing and Team ID

The Team ID is the single setting required for device, TestFlight, and App Store builds. Set it in `project.yml`, **never in the Xcode UI** — the xcodeproj is xcodegen output and UI edits are wiped on the next `xcodegen generate`.

1. Team ID: [developer.apple.com/account](https://developer.apple.com/account) → Membership Details (10 chars, e.g. `2J4V27W63D`).
2. Edit `project.yml`:

   ```yaml
   settings:
     base:
       DEVELOPMENT_TEAM: "2J4V27W63D"
       CODE_SIGN_STYLE: Automatic
   ```

3. Regenerate the xcodeproj:

   ```bash
   bash scripts/regenerate-project.sh
   ```

   The script generates model and server API types, regenerates the Xcode project, and synchronizes package revisions. Build scripts and Fastlane run it automatically. Install `xcodegen` with `brew install xcodegen`.

   Review and commit changes to generated sources, including changes from release builds.

After that, device installs and archives both work.

### 2. Run on a physical iPhone / iPad

```bash
./run-ios.sh --device
```

Connect a paired device over USB and set `DEVELOPMENT_TEAM`. Check pairing with `xcrun devicectl list devices`. The script builds, installs, and launches the app.

### 3. Set up Fastlane

The iOS template **ships Fastlane** — a root `Gemfile`, `fastlane/Appfile`, `fastlane/Fastfile`, and `fastlane/.env.example` are already in the project, giving you one-command TestFlight / App Store builds and version bumping. Install the gem:

```bash
bundle install
```

`fastlane/Appfile` is generic: it reads the app identifier and Team ID from `project.yml` at runtime, so there's nothing to edit there — set the Team ID as `DEVELOPMENT_TEAM` in `project.yml`.

### 4. App Store Connect API Key

The `ios beta` / `ios release` lanes authenticate with an App Store Connect API key.

1. [App Store Connect → Users and Access → Integrations → API Keys](https://appstoreconnect.apple.com/access/integrations/api) → create a key with role **App Manager**.
2. Download the `.p8` (one-time download) to `fastlane/api_key.p8`. **Gitignore it** — it's a private key; leaking it lets anyone upload builds as your team.
3. Note the **Key ID** and **Issuer ID**.
4. Copy the shipped template and fill in the three values:

   ```bash
   cp fastlane/.env.example fastlane/.env
   ```

   ```bash
   # fastlane/.env
   ASC_KEY_ID=ABC123XYZ
   ASC_ISSUER_ID=00000000-0000-0000-0000-000000000000
   ASC_KEY_PATH=./fastlane/api_key.p8
   ```

Gitignore `fastlane/api_key.p8` and `fastlane/.env`. If a lane runs without these, the shipped Fastfile prints the exact setup steps and stops.

### 5. The shipped lanes

You don't author the Fastfile — the template ships it, parameterized off `project.yml` so it's generic across apps. List the lanes with `bundle exec fastlane lanes`:

| Lane | What it does |
|------|--------------|
| `fastlane ios beta` | Archive, export, and upload an iOS build to TestFlight |
| `fastlane ios release` | Archive, export, and submit an iOS build to App Store review (sets `skip_metadata` / `skip_screenshots`) |
| `fastlane mac beta` | Upload a macOS build to TestFlight |
| `fastlane mac dmg` | Build a notarized DMG for direct distribution |
| `fastlane bump type:patch` | Bump the marketing + build version in `project.yml` and regenerate the xcodeproj (`major` / `minor` / `patch`) |
| `fastlane status` | Print the app version, bundle ID, Team ID, signing certificates, and whether the API key is configured |

The iOS lanes use the API key for signing and upload. The macOS beta lane requires an Xcode account for automatic signing. All build lanes use the app’s `Package.resolved` revisions.

Every lane regenerates the Xcode project before it builds, resolving the Primitive environment the same way `pnpm build --env` does — `PRIMITIVE_ENV`, then `primitive env use`'s machine-local selection, then the committed default. Set `PRIMITIVE_ENV` on the lane itself to build against a [test app or production](AGENT_GUIDE_TO_PRIMITIVE_CONFIGURATION.md#test-and-production-apps) without changing the machine's selection — steps 8 and 9 below do this for a TestFlight build and an App Store submission.

### 6. One bundle ID per app

The test app and production need their own bundle id each — one App Store Connect app per id — so testers run a dedicated build and the App Store submission is a different app from day one. The template ships one target with one bundle id in `project.yml`. Give the test app its own id with a second build configuration:

```yaml
configs:
  Debug: debug
  Release: release
  Release-Test: release

targets:
  PrimitiveAppTemplate:
    settings:
      configs:
        Release-Test:
          PRODUCT_BUNDLE_IDENTIFIER: com.primitivelabs.PrimitiveAppTemplate.test
```

Regenerate the project (`bash scripts/regenerate-project.sh`) after editing.

**Gotcha:** the shipped `ios beta` and `ios release` lanes both build the target's default `Release` configuration and read its bundle id out of `project.yml`'s first match (`project_yml_value` in the Fastfile), so as shipped they only know the production id. Edit the `beta` lane in `fastlane/Fastfile` to pass `configuration: "Release-Test"` to `build_app`, and the test id (rather than `project_yml_value("PRODUCT_BUNDLE_IDENTIFIER")`) to `app_store_export_options`'s provisioning-profile lookup; leave `release` building `Release` and the production id as shipped.

### 7. Register the apps on App Store Connect (one-time)

Done once per bundle id, before its first upload.

1. [App Store Connect → Apps → +](https://appstoreconnect.apple.com/apps) → New App.
2. Pick **iOS**; set name, primary language, bundle ID (must match `PRODUCT_BUNDLE_IDENTIFIER` in `project.yml` — register a missing ID at [developer.apple.com/account/resources/identifiers](https://developer.apple.com/account/resources/identifiers/list)), SKU (any unique string).
3. Choose **Full Access**.
4. Repeat for the other bundle id.

### 8. Ship a TestFlight build

```bash
bundle exec fastlane bump type:patch                    # bumps version + build, regenerates xcodeproj
PRIMITIVE_ENV=prod-test bundle exec fastlane ios beta   # archives the test bundle id against the test app, exports, uploads
```

Wait for App Store Connect to process the build, then assign testers. External testing may require Beta App Review.

### 9. Submit to the App Store

```bash
bundle exec fastlane bump type:minor
PRIMITIVE_ENV=prod bundle exec fastlane ios release      # archives the production bundle id against production
```

The release lane uploads and submits the app for review. Complete metadata and screenshots in App Store Connect first; the lane skips their upload.

### Gotchas for CI

Both `./run-ios.sh` and `bundle exec fastlane ios beta` run in GitHub Actions on a macOS runner. Base64-encode `api_key.p8` into a secret and decode it before the lane runs.

The API key alone suffices only on a machine that keeps its keychain. On a fresh runner the lane creates a **new** Apple Distribution certificate each run, and Apple caps them per team, so repeatable CI needs the team's existing signing certificate and private key installed on the runner (export the identity to a `.p12`, keep it as a secret, import it into a temporary keychain before the lane) rather than one minted per run.
