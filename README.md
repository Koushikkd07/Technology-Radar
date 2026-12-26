<div align="center">
  <img src="assets/icon.png" alt="Signal app icon" width="112" />
  <h1>Signal — AI Technology Radar</h1>
  <p>Discover the AI technologies that matter to your career.</p>
  <p>
    <img alt="Version 1.4.0" src="https://img.shields.io/badge/version-1.4.0-8B5CF6" />
    <img alt="React Native" src="https://img.shields.io/badge/React_Native-0.83-61DAFB?logo=react&logoColor=black" />
    <img alt="Expo SDK 55" src="https://img.shields.io/badge/Expo-SDK_55-000020?logo=expo" />
    <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" />
    <img alt="Gemini" src="https://img.shields.io/badge/AI-Gemini-8E75B2?logo=googlegemini&logoColor=white" />
    <img alt="Android" src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white" />
  </p>
  <p>
    <a href="artifacts/Signal-1.4.0.apk?raw=true"><img alt="Download Signal APK" src="https://img.shields.io/badge/Download%20APK-v1.4.0-3DDC84?style=for-the-badge&logo=android&logoColor=white" /></a>
  </p>
  <p>Android 7.0+ · ARM64 / ARMv7</p>
</div>

## Overview

Signal is a mobile-first AI technology intelligence platform designed for developers, AI engineers, researchers, and technology professionals. It collects updates from across the AI ecosystem, prioritizes them according to your career goals, and provides actionable learning recommendations within a personalized daily reading budget.

The standalone Android app runs with local device storage and connects directly to public data sources and Gemini. An optional backend provides shared feed caching and persistent device sessions.

## App screenshots

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="assets/screenshots/today.png" alt="Gemini research and daily updates" width="190" /><br /><strong>AI Research</strong></td>
      <td align="center"><img src="assets/screenshots/radar.png" alt="Interactive technology radar" width="190" /><br /><strong>Technology Radar</strong></td>
      <td align="center"><img src="assets/screenshots/explore.png" alt="Explore technology updates in light mode" width="190" /><br /><strong>Explore</strong></td>
      <td align="center"><img src="assets/screenshots/profile.png" alt="Gemini configuration and research preferences" width="190" /><br /><strong>AI Preferences</strong></td>
    </tr>
  </table>
  <p><sub>Signal v1.2.0 mobile-sized previews with demonstration data.</sub></p>
</div>

## Features

| Feature | Description |
| --- | --- |
| Technology discovery | Recent AI research papers, trending repositories, tools, framework releases, and technology news |
| Latest updates | Chronological feed, newly discovered item count, last check time, and per-category source status |
| Gemini research assistant | Daily summaries, source-linked AI relevance scores, emerging trends, and practical learning suggestions |
| Personalized technology radar | Adopt, Explore, Assess, and Monitor recommendations based on interests and career goals |
| Daily and weekly briefs | Curated updates, reading budgets, and weekly technology momentum |
| Watchlist | Follow technologies, topics, and repositories |
| Learning roadmaps | Guided learning paths, progress tracking, and reading streaks |
| Personal library | Bookmarks, reading history, sharing, and offline access |
| Notifications | Live technology update alerts, test notifications, daily reminders, and alerts when AI research is ready |
| Appearance | Colorful dark and light themes with responsive navigation |
| Local-first storage | On-device persistence, automatic feed cache retention, and encrypted Gemini key storage on Android |

## How it works

1. **Discover** — fetch recent updates from public technology sources.
2. **Personalize** — classify topics and rank signals by career fit, freshness, interests, watchlist matches, and reading activity.
3. **Analyze** — Gemini evaluates a bounded set of recent source summaries, produces a prioritized research brief, and recommends learning steps.
4. **Deliver** — display source-linked insights in the app and optionally send a local notification when the daily AI brief is ready.

| Source | Content |
| --- | --- |
| [Hugging Face Daily Papers](https://huggingface.co/papers) | Recent AI research and paper summaries |
| [GitHub](https://github.com/) | Active AI repositories, developer tools, and official framework releases |
| [Hugging Face Hub](https://huggingface.co/) | Trending and recently updated model repositories and AI applications, available independently of GitHub |
| [Hacker News](https://news.ycombinator.com/) | Recent AI and technology discussions, including interest-based searches |

Signal checks its regular feeds when opened, on return to the app, and every 15 minutes while active when the previous check is stale. Failed categories are retried after five minutes. The Latest updates section reports how many new items were discovered and when the sources were last checked. Source status reports successful categories and connection failures. The feed uses real source data, so repeated checks may legitimately return the same results.

With live alerts enabled, Signal requests background checks every 15 minutes and groups newly discovered items and meaningful changes into a local notification. Framework releases are included in ordinary feed refreshes. A retained update history prevents repeat notifications for the same content and ignores changes to popularity counters such as stars and votes.

With daily AI research enabled, Signal attempts one automatic Gemini brief per local calendar day. Android schedules background checks according to battery, connectivity, and operating system constraints. Use **Research again** in the AI radar card to regenerate a brief from the current sources.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Mobile and web | React Native, Expo SDK 55, React, TypeScript |
| AI | Gemini 3.5 Flash-Lite, Gemini Interactions API |
| Native services | Expo Notifications, Background Task, SecureStore, FileSystem, Haptics |
| Optional backend | Node.js HTTP API, TypeScript |
| Database | SQLite for local development, Neon PostgreSQL for cloud mode |
| Cache | Redis in cloud mode, SQLite in local backend mode |
| Android build | Gradle, Java 17, Android SDK 36, local APK signing |

## Architecture

```mermaid
flowchart TD
    Sources["Hugging Face · GitHub · Hacker News"]
    App["React Native / Expo"]
    Agent["Daily research agent"]
    Monitor["Live feed monitor"]
    Gemini["Gemini API"]
    Storage["Device storage"]
    Secure["SecureStore"]
    Notifications["Local notifications"]
    API["Optional Node.js API"]
    SQLite["SQLite · local mode"]
    Neon["Neon PostgreSQL · cloud mode"]
    Redis["Redis · cloud cache"]
    Sources --> App
    Sources --> Agent
    App --> Agent
    Sources --> Monitor
    App --> Monitor
    Monitor --> Storage
    Monitor --> Notifications
    Agent --> Gemini
    Gemini --> Agent
    Agent --> Storage
    Agent --> Notifications
    App <--> Storage
    App --> Secure
    App <--> API
    Sources --> API
    API <--> SQLite
    API <--> Neon
    API <--> Redis
```

## Getting started

### Prerequisites

- Node.js 24 and npm
- Android device or emulator for native development
- Expo Go for compatible development features, or an installed native build for scheduled background work and notifications
- Optional Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)

### Install dependencies

Clone or download this repository, open its directory, and run:

```bash
npm ci
npm start
```

This starts the local backend on port **8787** and the Expo development server. Keep your development machine and physical device on the same network.

For a browser preview:

```bash
npm run web
```

For Android development:

```bash
npm run android
```

To use the app with device storage alone, set `EXPO_PUBLIC_LOCAL_ONLY=true` in your local environment and run `npm run mobile`. On Windows, use `npm.cmd` if PowerShell blocks `npm.ps1`.

## Gemini configuration

1. Create a personal `GEMINI_API_KEY` at [Google AI Studio](https://aistudio.google.com/apikey).
2. Complete app onboarding and open **Profile → Gemini AI research**.
3. Enter the key and select **Save API key**.
4. Open **Today → Run AI research** to generate your first brief.
5. Enable **Daily research** and **AI alerts** for automatic research and notifications.

The personal Android app stores the key in encrypted SecureStore. The browser preview keeps it in memory for the current session. Gemini receives career preferences and public source summaries, and its returned references are checked against the actual feed items. Only the latest AI brief is retained locally.

Gemini usage is subject to the API key's quota and pricing plan. Ordinary technology discovery and rule-based recommendations remain available without a key. See [Gemini model details and pricing](https://aistudio.google.com/docs/models/gemini-3.5-flash-lite).

## Live update notifications

1. Open **Profile → Live update notifications**, or use the enable-alerts button on Today.
2. Select **Enable update alerts** and allow Android notifications if prompted. Existing installations with notification permission can register background checks automatically.
3. Select **Send test notification** to verify delivery immediately.
4. If the notification is blocked, open **Phone notification settings** and allow Signal's **Live technology updates** channel.

New papers, repository revisions, AI tools, stable framework releases, and technology news trigger grouped alerts when discovered during a source check. No Gemini key or hosted backend is required. Tapping an update alert opens Today and merges the latest background snapshot into your local radar.

Background checks use Android WorkManager. Fifteen minutes is the requested minimum interval, and the operating system may postpone execution according to battery, connectivity, and device restrictions. Force-stopping the application stops background work until it is opened again. [Expo Background Task documentation](https://docs.expo.dev/versions/latest/sdk/background-task/).

## Android APK

The standalone release is built for Android 7.0 or newer and supports ARM64 and ARMv7 devices.

### Download and install

[**Download Signal v1.4.0 APK**](artifacts/Signal-1.4.0.apk?raw=true)

1. Open the download link on your Android phone.
2. Open the downloaded APK and allow installation from your browser or file manager if Android prompts you.
3. Install Signal and complete onboarding to personalize your radar.
4. Optionally connect your Gemini API key in Profile to enable AI research.

### Build locally

The build script uses Ubuntu or WSL with Java 17, unzip, and the Android SDK. It downloads the required toolchain, builds a release APK, signs it, and verifies its signature.

```bash
bash scripts/build-android.sh
```

On Windows, open an Ubuntu WSL terminal in the repository directory and run the same command. For the first build, review the Android SDK licenses and supply `--accept-licenses` when ready to accept them.

To rebuild using the existing workspace and signing key:

```bash
bash scripts/build-android.sh --update
```

The output is saved to `artifacts/Signal-1.4.0.apk`. Transfer the APK to your Android device and open it to install. Keep the same signing key for subsequent upgrades so existing app data is preserved.

The signed v1.4.0 APK is included in the repository for direct download through this README.

## Optional backend and cloud storage

The default development backend uses SQLite. For cloud deployment, Signal supports Neon PostgreSQL for durable device sessions and feed snapshots, with Redis for shared feed caching and distributed refresh coordination.

Copy `.env.example` to `.env.server` and configure the environment for your chosen storage mode.

| Variable | Purpose |
| --- | --- |
| `RADAR_STORAGE` | `local` for SQLite or `cloud` for Neon and Redis |
| `DATABASE_URL` | Neon pooled PostgreSQL connection URL |
| `DATABASE_URL_UNPOOLED` | Optional direct connection URL for migrations |
| `REDIS_URL` | Redis connection URL, including TLS where supported |
| `RADAR_REDIS_PREFIX` | Redis namespace |
| `RADAR_PORT` | Backend port, defaults to 8787 |
| `RADAR_HOST` | Backend bind address |
| `RADAR_DB_PATH` | Optional local SQLite database path |
| `EXPO_PUBLIC_API_URL` | App-facing URL for a separately hosted backend |
| `EXPO_PUBLIC_LOCAL_ONLY` | Set to `true` for standalone device storage |

Start the backend independently:

```bash
npm run backend
```

For cloud migration, stop any running backend, configure both connection URLs, and run:

```bash
npm run migrate:cloud
npm start
```

The health endpoint at `http://localhost:8787/health` reports source and storage status. See the [database configuration guide](database.md) for detailed Neon and Redis setup.

### REST API

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/health` | Service health and source status |
| GET | `/api/feeds` | Cached technology feed |
| POST | `/api/feeds/refresh` | Request a throttled feed refresh |
| POST | `/api/session` | Create a private device session |
| GET | `/api/me` | Retrieve personal state |
| PUT | `/api/me` | Synchronize personal state |
| GET | `/api/radar?day=YYYY-M-D` | Personalized radar, brief, and learning recommendations |

Personal-state and radar routes require an opaque bearer session token. Session tokens are hashed in persistent storage.

## Project structure

```text
.
├── App.tsx                 # Mobile interface and app state
├── index.ts                # App entry point
├── app.json                # Expo and native configuration
├── assets/                 # App branding assets
├── src/
│   ├── model.ts            # Domain models and relevance ranking
│   ├── feeds.ts            # Public feed discovery and normalization
│   ├── feed-monitor.ts     # Background feed snapshots and notification delivery
│   ├── update-alerts.ts    # New and changed item detection, alert deduplication
│   ├── insights.ts         # Radar, trends and reading activity
│   ├── gemini.ts           # Gemini requests and response validation
│   ├── ai-agent.ts         # Daily AI research workflow and key storage
│   ├── ai-background.ts    # Native background task registration
│   ├── device.ts           # Notifications, haptics and sharing
│   ├── storage.ts          # Device and web persistence
│   └── backend.ts          # Optional API integration
├── server/                 # HTTP API, storage adapters and tests
├── scripts/                # Development and Android build scripts
├── database.md             # Database setup guide
└── .env.example            # Example backend configuration
```

## Testing and development

```bash
npm run typecheck
npm run test:backend
npm run build:web
```

The test suite covers feed caching, device session isolation, SQLite persistence, cloud configuration, Redis cache behavior with a test double, relevance, reading activity, cache retention, and Gemini response validation.

Version 1.4.0 passed TypeScript checking, 20 automated tests, signed Android APK verification, and a mobile-sized browser smoke test including background snapshot recovery. A simulated Android notification integration check verified permissions, channel creation, test and update alert scheduling, duplicate prevention, opt-out, background registration and snapshot persistence. Live Gemini calls, actual Android background execution timing, and notification delivery require verification on a physical device.

## Privacy and security

- Keep API keys, database URLs, Redis credentials, and signing material outside committed files.
- Configure personal Gemini keys at runtime through Profile. A shared production service should protect Gemini credentials on a backend.
- Device storage retains bookmarks, preferences, reading history, and the latest AI report. Unbookmarked feed entries expire after seven days, with an estimated 20 MB feed cache limit.
- Use HTTPS for public backend deployments. Device sessions currently provide independent device state and recovery.

## Roadmap

- Account-based cross-device synchronization
- Richer semantic relevance and personalized feedback
- Expanded technology sources and release tracking
- Hosted scheduling and push notifications for production deployments
- Native accessibility testing and app store distribution

## Contributing

Contributions are welcome. Open an issue to discuss new features or bugs, create a focused branch, and submit a pull request with a description of the change and its verification results. Run the type checks and automated tests before submitting.

---

<p align="center">Built for curious technology professionals who want to keep learning.</p>
