# GitHub & AI Cloud Setup Guide — Vibe Code Simulator (Demo Edition)

This guide explains how to clone, configure, test, and build the **Vibe Code Simulator — Demo Edition** repository in a fresh local or AI Cloud development environment.

## 1. Clone & Install Dependencies

```bash
git clone <YOUR_GITHUB_REPO_URL>
cd Vibe-Code-Simulator-Demo-GitHub
npm ci
```

> Always use `npm ci` so the exact dependency versions locked in `package-lock.json` are installed.

## 2. Environment Configuration

Copy `.env.example` to `.env` if you need custom overrides:

```bash
cp .env.example .env
```

- `VITE_APP_EDITION=demo` — Enables Demo Edition mode (`npm run build:demo` and `npm run tauri:build:demo` already inject this automatically via `scripts/run-demo-cmd.mjs`).
- `VITE_STEAM_STORE_URL` — Optional Steam Store / Wishlist URL opened at Demo completion. Leave blank if not yet published.
- `VIBE_CODE_USER_DATA_DIR` — Optional directory override for save data when running isolated desktop audits.

No real third-party AI API keys, passwords, or Steam publisher credentials are stored in this repository. If you integrate Steamworks (`steam_api64.dll` / `steam_appid.txt`) for distribution, supply those binaries/credentials separately outside Git.

## 3. Running Locally

- **Web / Vite Dev Server:**
  ```bash
  npm run dev
  ```
- **Tauri Demo Desktop App (Dev):**
  ```bash
  npm run tauri:dev:demo
  ```

## 4. Building the Windows Demo Edition

Ensure Rust (MSVC target on Windows) and Cargo are installed and on `PATH`:

```bash
# Build Demo frontend only -> dist-demo/
npm run build:demo

# Build Windows x64 Tauri executable + NSIS installer -> src-tauri/target/release/
npm run tauri:build:demo
```

## 5. Running Tests & Audits

```bash
# TypeScript typecheck
npx tsc --noEmit

# Demo & core Vitest suites
npx vitest run src/core/demo/__tests__/demoApiClockSleep.test.ts src/core/demo/__tests__/demoEdition.test.ts src/core/demo/__tests__/demoBalanceSimulation.test.ts src/platform/__tests__/tauriAdapter.test.ts

# Rust Tauri backend tests
npm run test:rust

# Fictional branding audit
npm run audit:branding
```
