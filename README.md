# Flutter CI/CD Guide — GitHub Actions

A ready-to-use **GitHub Actions** pipeline for Flutter apps, with a full walkthrough of how it works and how to set it up.

On every push or pull request it **analyzes**, **tests** and **builds** your app for Android and iOS. Depending on the branch, it also **publishes release APKs** to GitHub Releases, **sends builds to testers** through Firebase App Distribution, and **uploads signed App Bundles to Google Play**, with a manual approval step before anything reaches the Play Store.

**Author:** [Mir Md Mosarof Hossan Showrav](https://www.linkedin.com/in/the-showrav/) · Flutter Developer

> All names in this repository (`MyFlutterApp`, `com.example.myflutterapp`, `<your-username>`, and so on) are **placeholders**. Replace them with your own values. No real credentials, keys or project identifiers are included.

---

## Table of Contents

1. [Features](#1-features)
2. [Repository Structure](#2-repository-structure)
3. [Quick Start](#3-quick-start)
4. [How the Pipeline Works](#4-how-the-pipeline-works)
5. [Branch Strategy: What Runs Where](#5-branch-strategy-what-runs-where)
6. [Workflow File Explained (`ci-cd-pipeline.yml`)](#6-workflow-file-explained-ci-cd-pipelineyml)
7. [Android Signing Setup](#7-android-signing-setup)
8. [GitHub Secrets Reference](#8-github-secrets-reference)
9. [Production Environment (Approval Gate)](#9-production-environment-approval-gate)
10. [Versioning & Build Numbers](#10-versioning--build-numbers)
11. [Where to Find Build Outputs](#11-where-to-find-build-outputs)
12. [Day-to-Day Developer Workflow](#12-day-to-day-developer-workflow)
13. [Extending the Pipeline](#13-extending-the-pipeline)
14. [Troubleshooting](#14-troubleshooting)
15. [Security Best Practices](#15-security-best-practices)

---

## 1. Features

| Area | What you get |
| :--- | :--- |
| **Code quality** | `flutter analyze` on every push and PR |
| **Testing** | `flutter test --coverage` with an `lcov` summary and a downloadable coverage report |
| **Android** | Debug APK on every run; signed release APK and AAB on release branches |
| **iOS** | Compile check (`--no-codesign`) on every run, on a macOS runner |
| **Distribution** | GitHub Releases (APK), Firebase App Distribution (testers), Google Play (internal track) |
| **Safety** | Play Store uploads need a manual approval through a GitHub `production` environment |
| **Resilience** | Optional steps skip cleanly when their secrets are missing, so the pipeline works from day one |
| **Efficiency** | Flutter SDK and CocoaPods caching; older runs on the same branch are cancelled automatically |

---

## 2. Repository Structure

```text
flutter-cicd-guide/
├── .gitignore               # Ignores local notes, OS files and signing material
├── README.md                # This guide
└── workflows/
    └── ci-cd-pipeline.yml   # The GitHub Actions workflow (template)
```

> **Why `workflows/` and not `.github/workflows/`?**
> This repository is a guide, not a Flutter app. If the file were in `.github/workflows/`, GitHub would try to run it here and fail, because there is no `pubspec.yaml`. Copy it into **your app's** `.github/workflows/` folder instead.

### Where files go in your Flutter project

```text
your_flutter_app/
├── .github/
│   └── workflows/
│       └── ci-cd-pipeline.yml   ← copy the workflow here
├── android/
│   ├── app/
│   │   ├── build.gradle.kts     ← add the signing config (Section 7)
│   │   └── jks/                 ← created by CI at build time (never commit)
│   └── key.properties           ← created by CI at build time (never commit)
├── ios/
│   └── Podfile.lock             ← used as the CocoaPods cache key
├── lib/
├── test/                        ← your unit and widget tests
└── pubspec.yaml                 ← `version:` is read for release naming
```

---

## 3. Quick Start

1. **Copy the workflow** into your Flutter project:
   ```bash
   mkdir -p .github/workflows
   cp path/to/flutter-cicd-guide/workflows/ci-cd-pipeline.yml .github/workflows/
   ```
2. **Edit the `env:` block** at the top of the file:
   ```yaml
   env:
     APP_NAME: "MyFlutterApp"                      # No spaces; used in APK names and release titles
     FLUTTER_VERSION: "3.47.6"                     # Match the version you develop with
     JAVA_VERSION: "17"
     ANDROID_PACKAGE_NAME: "com.example.myflutterapp"  # Must match applicationId in build.gradle.kts
   ```
3. **Check that your branches match.** The workflow expects `main`, `development` and `lab`. Rename them in the `on:` block if yours differ.
4. **Commit and push.** Analyze, test, debug APK and the iOS build all work with **no secrets at all**.
5. **Add secrets later** (Section 8) to turn on signing, Firebase and the Play Store, one at a time.
6. **Create the `production` environment** (Section 9) before your first push to `main`.

---

## 4. How the Pipeline Works

```mermaid
flowchart TD
    T["Trigger<br/>push: main / development / lab<br/>pull_request: main / development<br/>workflow_dispatch (manual)"] --> A["1. analyze<br/>flutter pub get<br/>flutter analyze"]
    A --> B["2. test<br/>flutter test --coverage<br/>lcov summary + artifact"]

    B --> C["3a. build-android-debug<br/>Debug APK artifact<br/>(every run)"]
    B --> D["4. build-ios<br/>iOS --no-codesign --debug<br/>(every run)"]

    B -->|"push / manual run on<br/>main or development"| E["3b. build-android-release<br/>Signed release APK<br/>GitHub Release + Firebase"]

    B -->|"push to main"| F["3c. build-android-aab<br/>Signed release AAB artifact"]
    F -->|"needs approval:<br/>production environment"| G["3d. deploy-play-store<br/>Google Play internal track (draft)"]
```

**The order of jobs:**

- `analyze` → `test` run one after the other. If either fails, nothing is built.
- After `test` passes, the build jobs run **in parallel**, each on its own runner.
- `deploy-play-store` waits for `build-android-aab` **and** for a reviewer to approve it.

**Concurrency:** a new push to a branch cancels any run still in progress for that branch, so you don't spend runner minutes on old commits.

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

---

## 5. Branch Strategy: What Runs Where

| Branch | Purpose |
| :--- | :--- |
| `lab` | Experiments and feature work. Checks quality and compilation only. |
| `development` | Integration branch. Every push makes a **pre-release** APK and sends it to testers. |
| `main` | Production branch. Makes the **latest** release APK and an AAB for the Play Store, behind approval. |

| Event | analyze + test | Debug APK | iOS build | Release APK + GitHub Release + Firebase | AAB | Play Store |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Pull request → `main` / `development` | ✅ | ✅ | ✅ | — | — | — |
| Push to `lab` | ✅ | ✅ | ✅ | — | — | — |
| Push to `development` | ✅ | ✅ | ✅ | ✅ (pre-release) | — | — |
| Push to `main` | ✅ | ✅ | ✅ | ✅ (latest) | ✅ | ✅ after approval |
| Manual run (`workflow_dispatch`) on `main` / `development` | ✅ | ✅ | ✅ | ✅ | — | — |
| Manual run on any other branch | ✅ | ✅ | ✅ | — | — | — |

> The AAB and Play Store jobs only run on a real `push` to `main`, not on manual runs. This keeps store uploads tied to commits that were actually merged.

---

## 6. Workflow File Explained (`ci-cd-pipeline.yml`)

### 6.1 Triggers

```yaml
on:
  push:
    branches: [main, development, lab]
  pull_request:
    branches: [main, development]
  workflow_dispatch:
```

- **`push`**: runs when commits land on one of the listed branches.
- **`pull_request`**: runs for PRs that *target* `main` or `development`, so you can check changes before merging.
- **`workflow_dispatch`**: adds a **Run workflow** button under **Actions** so you can start a run by hand.

### 6.2 Global environment

```yaml
env:
  APP_NAME: "MyFlutterApp"
  FLUTTER_VERSION: "3.47.6"
  JAVA_VERSION: "17"
  ANDROID_PACKAGE_NAME: "com.example.myflutterapp"
```

Every job can read these values. Change them in one place, and every job picks up the new value.

### 6.3 Job: `analyze` (Analyze & Format)

| Step | What it does |
| :--- | :--- |
| `actions/checkout@v4` | Clones the repository onto the runner |
| `subosito/flutter-action@v2` | Installs the pinned Flutter version from the `stable` channel, with caching |
| `flutter pub get` | Installs Dart and Flutter dependencies |
| `flutter analyze --no-fatal-infos` | Runs static analysis. Errors and warnings fail the job; `info` hints do not. |

Runs on `ubuntu-latest`.

### 6.4 Job: `test` (Test & Coverage)

- **Needs:** `analyze`
- Runs `flutter test --coverage`, which writes `coverage/lcov.info`.
- Installs `lcov` and prints a line and function coverage summary in the job log.
- Uploads `coverage/lcov.info` as the **`coverage-report`** artifact, kept for **7 days**.

### 6.5 Job: `build-android-debug`

- **Needs:** `test` · **Runs:** every event
- Sets up Java 17 (Temurin) and Flutter, then runs `flutter build apk --debug`.
- Uploads `app-debug.apk` as **`debug-apk-<commit-sha>`**, kept for **7 days**.
- Useful for QA on pull requests: anyone can download the APK and install it on a device.

### 6.6 Job: `build-android-release`

- **Needs:** `test`
- **Runs:** `push` or `workflow_dispatch` on `main` or `development`
- **Permissions:** `contents: write` (needed to create GitHub Releases)

| Step | What it does |
| :--- | :--- |
| **Decode keystore** | If `KEYSTORE_BASE64` is set (100 characters or more), decodes it to `android/app/jks/key.jks`, checks the file's magic bytes (`feedfeed` = JKS, `3082` = PKCS12), and writes `android/key.properties`. If the secret is missing, it prints a notice and continues, and Gradle falls back to the debug signing config. |
| **Extract app version** | Reads `version:` from `pubspec.yaml` (for example `1.2.0+5` → `1.2.0`), takes the GitHub run number as the build number, and makes a tag such as `v1.2.0.42`. |
| **Build release APK** | `flutter build apk --release --build-name=<base> --build-number=<run>`, then copies the result to `<APP_NAME>-v1.2.0.42.apk` and `<APP_NAME>-release.apk`. |
| **Upload artifact** | Uploads both APKs as `release-apk-<tag>`, kept for **14 days**. |
| **Publish GitHub Release** | Uses `softprops/action-gh-release@v2` to create a release with the APKs attached and auto-generated release notes. On `development` it is marked **pre-release**; on `main` it is marked **latest**. |
| **Check Firebase credentials** | Turns on the next step only if both `FIREBASE_ANDROID_APP_ID` and `FIREBASE_TOKEN` exist. |
| **Firebase App Distribution** | Uploads `app-release.apk` to the `testers` group, with the branch, commit and commit message as release notes. |

### 6.7 Job: `build-android-aab`

- **Needs:** `test` · **Runs:** `push` to `main` only
- Decodes the keystore the same way as above.
- Computes `versionCode = GITHUB_RUN_NUMBER + 1000`. The offset keeps it above any build numbers you uploaded by hand before CI.
- Runs `flutter build appbundle --release --build-number=<versionCode>`.
- Uploads `app-release.aab` as **`release-aab-<commit-sha>`**, kept for **30 days**.
- Exposes `build_number` as a job output so the deploy job can use it.

### 6.8 Job: `deploy-play-store`

- **Needs:** `build-android-aab` · **Environment:** `production` (needs approval)
- Downloads the AAB artifact from the previous job.
- Skips with a notice if `PLAY_STORE_JSON_KEY` is not set.
- Uses `r0adkll/upload-google-play@v1` to upload to the **internal** track with status **draft**. Nothing is released to users until you promote it in Play Console.

### 6.9 Job: `build-ios`

- **Needs:** `test` · **Runs:** every event · **Runner:** `macos-latest`
- Caches `ios/Pods`, keyed on a hash of `ios/Podfile.lock`.
- Runs `flutter build ios --no-codesign --debug` to check that the iOS project compiles. It needs no Apple certificates.

> macOS runners use more of your GitHub Actions minutes than Linux runners (a 10× multiplier on private repositories). If you don't target iOS, delete this job.

---

## 7. Android Signing Setup

### 7.1 Create an upload keystore (one time)

```bash
keytool -genkey -v -keystore upload-keystore.jks \
  -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

Keep this file and its passwords somewhere safe, such as a password manager. **If you lose it, you can't update your app on the Play Store** (unless you use Play App Signing and ask Google to reset the upload key).

### 7.2 Convert it to Base64

```bash
# macOS (copies to the clipboard)
base64 -i upload-keystore.jks | tr -d '\n' | pbcopy

# Linux
base64 -w 0 upload-keystore.jks
```

Paste the output into the `KEYSTORE_BASE64` secret (Section 8).

### 7.3 Configure Gradle to use `key.properties`

The workflow writes `android/key.properties` at build time. Your `android/app/build.gradle.kts` must read it and fall back to debug signing when it is missing:

```kotlin
import java.io.FileInputStream
import java.util.Properties

val keystoreProperties = Properties()
val keystorePropertiesFile = rootProject.file("key.properties")
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(FileInputStream(keystorePropertiesFile))
}

android {
    // ...

    signingConfigs {
        create("release") {
            if (keystorePropertiesFile.exists()) {
                keyAlias = keystoreProperties["keyAlias"] as String
                keyPassword = keystoreProperties["keyPassword"] as String
                storeFile = file(keystoreProperties["storeFile"] as String)
                storePassword = keystoreProperties["storePassword"] as String
            }
        }
    }

    buildTypes {
        release {
            signingConfig = if (keystorePropertiesFile.exists()) {
                signingConfigs.getByName("release")
            } else {
                signingConfigs.getByName("debug")
            }
        }
    }
}
```

> `storeFile=jks/key.jks` is resolved relative to `android/app/`, which matches where the workflow writes the decoded keystore.

> ⚠️ APKs and AABs signed with the **debug** fallback install fine for testing, but **Google Play rejects them**. Set the keystore secrets before you rely on the Play Store job.

---

## 8. GitHub Secrets Reference

Add secrets in **Settings → Secrets and variables → Actions → New repository secret**.

Every secret is **optional**. The step that uses it is skipped (or falls back) when it is missing.

### 8.1 Android signing

| Secret | Value |
| :--- | :--- |
| `KEYSTORE_BASE64` | Base64 of your `.jks` file (Section 7.2) |
| `KEYSTORE_PASSWORD` | Keystore (store) password |
| `KEY_PASSWORD` | Key password |
| `KEY_ALIAS` | Key alias, for example `upload` |

### 8.2 Firebase App Distribution

| Secret | How to get it |
| :--- | :--- |
| `FIREBASE_ANDROID_APP_ID` | Firebase Console → Project settings → Your apps → Android app → **App ID** (looks like `1:000000000000:android:xxxxxxxxxxxxxxxx`) |
| `FIREBASE_TOKEN` | Run `firebase login:ci` locally and copy the token it prints |

Also create a tester group named **`testers`** under Firebase Console → App Distribution → Testers & Groups. You can use any name, as long as it matches `groups:` in the workflow.

> **Note:** Firebase CLI tokens are deprecated in favour of service accounts. The distribution action also accepts `serviceCredentialsFileContent: ${{ secrets.FIREBASE_SERVICE_ACCOUNT_JSON }}` in place of `token:`. Consider switching if `firebase login:ci` warns you.

### 8.3 Google Play

| Secret | How to get it |
| :--- | :--- |
| `PLAY_STORE_JSON_KEY` | The **full JSON contents** of a Google Cloud service account key |

To set up the service account:

1. Google Cloud Console → **IAM & Admin → Service Accounts** → create an account → **Keys → Add key → JSON**.
2. Enable the **Google Play Android Developer API** for that Cloud project.
3. Play Console → **Users and permissions** → invite the service account's email and give it release permissions for your app.
4. **Upload the first AAB by hand** in Play Console. The API can't create an app listing, so the first build has to come from you.
5. Make sure `ANDROID_PACKAGE_NAME` in the workflow matches your `applicationId`.

### 8.4 Built-in token

`GITHUB_TOKEN` is provided automatically by GitHub Actions; you don't need to create it. The `permissions: contents: write` line on the release job lets it create releases and tags.

---

## 9. Production Environment (Approval Gate)

The `deploy-play-store` job sets `environment: production`. If that environment has protection rules, the job **pauses until someone approves it**.

1. Go to your repository → **Settings → Environments → New environment**.
2. Name it **`production`** (exactly) and click **Configure environment**.
3. Tick **Required reviewers** and add yourself and/or teammates.
4. Optional: under **Deployment branches**, allow only `main`.
5. Click **Save protection rules**.

**What happens on a push to `main`:**

1. The AAB is built and uploaded as an artifact.
2. `deploy-play-store` shows **Waiting** in the Actions UI.
3. A reviewer opens the run → **Review deployments** → ticks `production` → **Approve and deploy**.
4. The AAB is uploaded to the Play internal track as a draft.

> If the `production` environment doesn't exist, GitHub creates it on the first run **with no protection rules**, and the deploy runs straight away. Create it ahead of time.

---

## 10. Versioning & Build Numbers

| Output | Version name | Build number / versionCode |
| :--- | :--- | :--- |
| Release APK (`main`, `development`) | From `pubspec.yaml` (`1.2.0`) | `GITHUB_RUN_NUMBER` |
| Release AAB (`main`) | From `pubspec.yaml` | `GITHUB_RUN_NUMBER + 1000` |
| GitHub Release tag | `v<version>.<run_number>`, for example `v1.2.0.42` | — |

- `GITHUB_RUN_NUMBER` goes up by one on every run of this workflow, so build numbers always increase, which the Play Store requires.
- Raise the **version name** by editing `version:` in `pubspec.yaml`. CI ignores the `+build` suffix you write there.
- If your Play Console already has a versionCode higher than `run_number + 1000`, raise the offset in the **Compute build number** step.

---

## 11. Where to Find Build Outputs

| Output | Location | Kept for |
| :--- | :--- | :--- |
| Coverage report | Actions → run → **Artifacts** → `coverage-report` | 7 days |
| Debug APK | Actions → run → **Artifacts** → `debug-apk-<sha>` | 7 days |
| Release APK | Actions → run → **Artifacts** → `release-apk-<tag>` | 14 days |
| Release APK (permanent) | Repository → **Releases** → `<APP_NAME> v1.2.0.42` → Assets | Until deleted |
| Release AAB | Actions → run → **Artifacts** → `release-aab-<sha>` | 30 days |
| Tester builds | Firebase App Distribution (testers get an email or an in-app prompt) | Per Firebase settings |
| Play Store build | Play Console → Testing → **Internal testing** → draft release | Until promoted or discarded |

---

## 12. Day-to-Day Developer Workflow

### Before every push

Run the same checks CI runs, so you find problems before the pipeline does:

```bash
flutter pub get
dart format .        # format code
flutter analyze      # static analysis
flutter test         # run all tests
```

### A typical feature cycle

```bash
# 1. Start from development
git checkout development && git pull
git checkout -b feature/login-screen

# 2. Work, commit, push
git add .
git commit -m "feat: add login screen"
git push -u origin feature/login-screen

# 3. Open a PR into development
#    → CI runs analyze, test, debug APK and the iOS build on the PR

# 4. Merge the PR
#    → CI builds a pre-release APK, publishes it to GitHub Releases and Firebase

# 5. When you're ready to release, open a PR from development → main and merge it
#    → CI builds the latest release APK and the AAB, then waits for approval before the Play Store upload
```

### Watching a run

Go to `https://github.com/<your-username>/<your-repo>/actions`, pick the run, and open any job to see live logs. A red ✗ shows the step that failed; expand it to see the error.

---

## 13. Extending the Pipeline

The template is deliberately small. Here are common additions you can paste into the matching job.

**Enforce formatting** (in `analyze`, before `flutter analyze`):

```yaml
      - name: Check formatting
        run: dart format --output=none --set-exit-if-changed .
```

**Check generated code** (`build_runner`, for Drift, Freezed, json_serializable and similar):

```yaml
      - name: Generate code
        run: dart run build_runner build --delete-conflicting-outputs

      - name: Ensure generated files are committed
        run: git diff --exit-code
```

**Upload coverage to Codecov** (in `test`):

```yaml
      - uses: codecov/codecov-action@v4
        with:
          files: coverage/lcov.info
          token: ${{ secrets.CODECOV_TOKEN }}
```

**iOS TestFlight deployment:** add a macOS job that sets up signing with [fastlane match](https://docs.fastlane.tools/actions/match/) (secrets such as `MATCH_GIT_URL`, `MATCH_PASSWORD`, `MATCH_SSH_PRIVATE_KEY`), builds an IPA with `flutter build ipa`, and uploads it using an App Store Connect API key (`APPLE_API_KEY_ID`, `APPLE_API_ISSUER_ID`, `APPLE_API_KEY_BASE64`). Gate it with `environment: production` the same way as the Play Store job.

---

## 14. Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `flutter analyze` fails | Lint errors or warnings in your code | Run `flutter analyze` locally and fix what it reports |
| `Run tests with coverage` fails | A failing test | Run `flutter test` locally; open the job log to see which test failed |
| `lcov: ... No such file coverage/lcov.info` | There is no `test/` folder, or it has no tests | Add at least one test, or remove the coverage steps |
| `Notice: KEYSTORE_BASE64 secret is not configured yet` | Signing secret is missing | Not an error. The build used debug signing. Add the secrets from Section 8.1 for real signing. |
| `ERROR: Unrecognized keystore format` | The Base64 is corrupted (line breaks, partial copy, wrong file) | Re-encode with `base64 -i file.jks \| tr -d '\n'` and paste the whole string |
| Gradle: `Keystore was tampered with, or password was incorrect` | Wrong `KEYSTORE_PASSWORD` | Update the secret |
| Gradle: `Cannot recover key` | Wrong `KEY_PASSWORD` or `KEY_ALIAS` | Check with `keytool -list -v -keystore file.jks` |
| Release step: `Resource not accessible by integration` | The token can't create releases | Keep `permissions: contents: write`, and check **Settings → Actions → General → Workflow permissions** |
| Release step: tag already exists | Re-running an old run reuses its tag | Delete the old release or tag, or start a new run |
| Firebase step skipped | Firebase secrets are missing | Add `FIREBASE_ANDROID_APP_ID` and `FIREBASE_TOKEN` |
| Play: `Package not found` | No first manual upload, or a package name mismatch | Upload one AAB by hand; check `ANDROID_PACKAGE_NAME` |
| Play: `The caller does not have permission` | The service account lacks access | Grant it release permissions in Play Console → Users and permissions |
| Play: `Version code has already been used` | versionCode isn't higher than the last upload | Raise the `+ 1000` offset |
| Play: `APK/AAB signed in debug mode` | Signing secrets are missing | Configure Section 8.1 |
| `deploy-play-store` stuck on **Waiting** | Waiting for approval | Approve under **Review deployments** (this is expected) |
| iOS build fails on `pod install` | CocoaPods or deployment target mismatch | Run `cd ios && pod install` locally, then commit `Podfile.lock` |

---

## 15. Security Best Practices

- **Never commit** keystores (`*.jks`), `key.properties`, `.p8` or `.p12` files, or service account JSON. The included `.gitignore` blocks the common ones.
- Keep all credentials in **GitHub Secrets**. GitHub masks them in logs, and the workflow never prints them.
- Secrets are **not passed to workflows triggered by pull requests from forks**, which stops outside contributors from reading them. Release jobs also don't run on PRs.
- Give the Play Console service account only the permissions it needs, for the one app it deploys.
- Use the `production` environment with **required reviewers** for anything that reaches users.
- Rotate tokens and keys when a team member leaves or a secret may have leaked.
- Pin third-party actions to a major version (as here) or, for stricter supply-chain security, to a full commit SHA.

---

## Third-Party Actions Used

| Action | Purpose |
| :--- | :--- |
| [`actions/checkout`](https://github.com/actions/checkout) | Clone the repository |
| [`actions/setup-java`](https://github.com/actions/setup-java) | Install a JDK for Gradle |
| [`actions/cache`](https://github.com/actions/cache) | Cache CocoaPods |
| [`actions/upload-artifact`](https://github.com/actions/upload-artifact) / [`download-artifact`](https://github.com/actions/download-artifact) | Pass build outputs between jobs and to users |
| [`subosito/flutter-action`](https://github.com/subosito/flutter-action) | Install Flutter |
| [`softprops/action-gh-release`](https://github.com/softprops/action-gh-release) | Create GitHub Releases |
| [`wzieba/Firebase-Distribution-Github-Action`](https://github.com/wzieba/Firebase-Distribution-Github-Action) | Firebase App Distribution upload |
| [`r0adkll/upload-google-play`](https://github.com/r0adkll/upload-google-play) | Google Play upload |

---

## Contributing

Issues and pull requests are welcome. If you add a useful job (for example TestFlight, web deploy or desktop builds), please document it in this README as well.

---

## Author

**Mir Md Mosarof Hossan Showrav**
Flutter Developer

- 📧 Email: [showravofficial@gmail.com](mailto:showravofficial@gmail.com)
- 💼 LinkedIn: [linkedin.com/in/the-showrav](https://www.linkedin.com/in/the-showrav/)

If this guide helped you, consider giving the repository a ⭐.

---

**Happy shipping! 🚀**
