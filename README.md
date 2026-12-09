# FitBuddy

FitBuddy is a private, Android-first fitness tracker built with Expo and React Native. The current `0.0.0` app version is still the Expo starter baseline; fitness features have not been implemented.

## Product principles

- Store fitness data on the device; do not add accounts, cloud sync, or analytics.
- Send only sanitized technical errors to Sentry after its starter configuration has been corrected.
- Support English, Spanish, and Portuguese. Use the system language by default when supported, with a manual language choice in app settings and an English fallback.
- Use [Yuhonas' Free Exercise DB](https://github.com/yuhonas/free-exercise-db) for the planned offline built-in exercise catalog, still-image references, and exercise instructions. The repository declares the dataset Unlicense/public domain; its media are JPG poses, not animated GIFs.
- Keep source code and technical documentation in English. Store localized UI copy in locale resources.
- Keep FigCraft designs and prototypes in `designs/`.

The selected visual direction is **Impulso**. The [detailed FigCraft prototype](designs/FitBuddy-UX-Concepts-Reviewed-Image-Viewer-Components.figcraft) is in review; UI implementation will begin only after the design is approved.

## Exercise catalog source

The planned built-in catalog uses [Yuhonas' Free Exercise DB](https://github.com/yuhonas/free-exercise-db), an 800+ exercise dataset whose repository declares the Unlicense. The records reference still JPG poses (commonly `0.jpg` and `1.jpg`); the browsable website advances between them on user action, rather than supplying animated GIFs. FitBuddy will bundle approved assets for offline use and show them as separate reference poses. See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for provenance notes.

## Development

Install dependencies:

```bash
npm install
```

Start the Expo development server:

```bash
npx expo start
```

Run project checks:

```bash
npx expo lint
npx tsc --noEmit
```

The project uses Expo Router; screens live under `src/app/`. See the [Expo documentation](https://docs.expo.dev/) for development builds, platform simulators, and routing.

## Project planning

- [`ROADMAP.md`](ROADMAP.md) tracks scope, status, and release versions.
- [`openspec/changes/build-fitbuddy-private-fitness-tracker/`](openspec/changes/build-fitbuddy-private-fitness-tracker/) contains the MVP proposal, design decisions, specifications, and implementation tasks.
- [`designs/`](designs/) contains FigCraft design files and prototypes.
