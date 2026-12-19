# Dengjen for Android

Android `TextToSpeechService` and voice manager for the Dengjen engine, written in Kotlin. Build steps and layout: [`README.md`](README.md); releases: [`RELEASING.md`](RELEASING.md).

# Verification
- `scripts/fetch-aars.sh`, then `./gradlew lint testDebugUnitTest assembleDebug`.
- Never edit a test to make it pass.

# Kotlin Standards
- A loaded voice is shared by synthesis, preload and `onDestroy`: one lock in `LoadedVoice.kt` covers using, loading and closing it, and preload never replaces a voice synthesis already loaded.
- Malformed catalogue or download data raises the repository's own exception (`CatalogueException`), never an uncaught `JSONException`. Cache writes are best-effort and remove their temp file on failure.
- A failed engine start is shut down and cleared, so the next attempt retries.
- Scripts stop with a named error when a `dengjen.lock` key is missing or empty.

# Store Listings and Docs
- Listing text in `fastlane/metadata/android/` and `PRIVACY.md` matches the app's real behaviour, network use included; check the code before changing a claim. Update the English (`en-US`) and Kurmanji (`ku`) text together.
- `README.md`, `RELEASING.md` and `docs/fdroid/` stay in step with `app/build.gradle.kts` (SDK levels, build commands, screenshots).

# Git
- Conventional Commit titles ending in `(#issue)` or `NO_ISSUE`.
- Name branches `<type>/<issue>_<snake_case_description>` (`<issue>` is the bare number, e.g. `22`), or `<type>/NO_ISSUE_<snake_case_description>` when no issue exists.
- Keep pre-existing issues unrelated to the assigned issue out of the change; file an issue for them instead.
- Releases are `vMAJOR.MINOR.PATCH` tags on `main` after the steps in `RELEASING.md`.

# Org rules
These hold in every ZirekHQ repository. The reasons are in the [decision records](https://github.com/ZirekHQ/.github/blob/main/docs/decisions/README.md); the full list is [`ZirekHQ/.github/AGENTS.md`](https://github.com/ZirekHQ/.github/blob/main/AGENTS.md). If a rule here and a rule above disagree, open an issue in `ZirekHQ/.github` instead of choosing one.
- Nothing derived from eSpeak NG outside espeak-ng-oxide and the current Kurmanji data in eDeng's `edeng-kmr`: no code, data files, rules or recorded output.
- espeak-ng-oxide is a bridge for languages eDeng lacks: only dengjen's `espeak` feature reaches it, App Store builds leave it out, and it retires one language at a time.
- Text-to-phoneme rules, lexicons and normalization belong in eDeng. dengjen picks a language's phonemizer only in `dengjen-phonemizer`.
- eDeng is MPL-2.0 (`edeng-kmr` GPL until the clean pack). App Store builds use only permissive or MPL-2.0 dependencies.
- Every language data file names its real source and licence.
- A language moves to eDeng only with voices trained on its sound set.
- Each feature has one owning repository; check the [ownership table](https://github.com/ZirekHQ/.github/blob/main/docs/architecture.md#who-owns-what) before adding one.
