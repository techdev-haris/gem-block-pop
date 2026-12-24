<p align="center"><img src="docs/images/cover.png" alt="Gem Block Pop" width="100%" /></p>

# Gem Block Pop

![Android](https://img.shields.io/badge/Android-245B79?style=flat-square) ![React](https://img.shields.io/badge/React-594495?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-106554?style=flat-square) ![Capacitor 6](https://img.shields.io/badge/Capacitor%206-934327?style=flat-square)

Drag pieces onto a 10 × 10 board. Fill a row or column to clear it, then decide whether to spend a power-up or save room for the next tray.

**[Download the Android APK](https://github.com/techdev-haris/gem-block-pop/releases/latest)** · [Game page](https://techdev-haris.github.io/gem-block-pop/) · [Privacy policy](https://techdev-haris.github.io/gem-block-pop/privacy-policy.html) · [Roman Urdu guide](GUIDE_ROMAN_URDU.md)

## Choose a mode

| Home | Classic | Adventure Saga |
| :---: | :---: | :---: |
| ![Home screen with game modes](docs/images/home.jpg) | ![A Classic game in progress](docs/images/classic.jpg) | ![Level map with gem and ice goals](docs/images/adventure.jpg) |

*These screenshots show the web build at phone size, cropped to the game area. The Android game contains ads.*

**Classic** saves the board on your device. Choose Continue to pick up where you left off. Clearing site or app storage removes local progress.

**Adventure Saga** starts with a 250-point target and five rubies. Across [50 levels](src/data/levels.ts), you'll collect gems and break through ice. The four chapters run from Crystal Meadows to Grandmaster Trials.

Use **Hit** on one tile, **Bomb** on a 3 × 3 area, **Turn** to rotate pieces or **Tray** to get a new set. Spend coins on [themes](src/data/themes.ts) and check Trophies for progress.

## Install on Android

Open the latest release above, expand **Assets** and choose the `.apk` file. The `.aab` file is for Google Play distribution. For the exact source behind a release, open its tag. The version on `main` can differ from the latest APK.

## Run the web build

Use Node.js 20 or newer with npm and Git. In a new folder:

```sh
git clone https://github.com/techdev-haris/gem-block-pop.git
cd gem-block-pop
npm ci
npm run dev -- --host 127.0.0.1
```

Open the URL Vite prints, normally `http://127.0.0.1:5173`. Run `npm run build` to type-check the project and write `dist/`.

## Android development

With Android Studio, the Android SDK and JDK 17 installed, run:

```sh
npm run cap:sync
npx cap open android
```

The [Android workflow](.github/workflows/build-android.yml) packages APK and AAB files and can publish releases. Check the version and signing configuration before triggering it. Keep signing material outside Git. The version on `main` uses Unity Ads. Use test placements when developing your own build.

[Game logic](src/components/GameScreen.tsx) · [Store assets](play-store-assets) · [Authorized sellers](docs/app-ads.txt) · [Contributing](CONTRIBUTING.md)
