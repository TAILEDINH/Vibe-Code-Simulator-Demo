# Vibe Code Simulator — Demo Edition

**Vibe Code Simulator** is a software-development and AI-powered business simulation desktop game. This repository contains the standalone **Demo Edition** workspace, designed as a focused vertical slice where players grow from a humble rented room, manage simulated AI resources, and build and launch **two** software products (**Website** and **Mobile Application**).

> **Source Provenance:** Isolated from original branch `demo/final-edition` (commit `641721a963f51a58a353ccffb5999230afa5b542`, including the latest Demo Edition fixes and balance updates).

## Main Gameplay Systems

- **Two-Product Demo Loop:** Develop, test, and launch up to **2** products across **Website** and **Mobile Application**, culminating in the Demo Completion & Steam Wishlist screen (other full-game categories remain locked with `UNAVAILABLE IN DEMO`).
- **Simulated AI Ecosystem:** Manage simulated AI providers, Subscription plans (with 5-hour and weekly token quotas), and Pay-As-You-Go API accounts (usage-based USD prepaid credit billing and monthly spending caps). *(AI Router remains locked in the Demo.)*
- **Multi-Stage Product Development & HITL Gates:** Progress through planning, research, UI/UX design, architecture, parallel coding waves, QA testing, and human-in-the-loop review gates with live token accounting.
- **2.5D Environments & Build Studio:** Switch between **Physical Space** (neighborhood & apartment) and **Virtual Studio** (isometric 2.5D office with grid-based room construction and furniture placement).
- **GameClock & Daily Life:** Variable simulation speeds (`0.25x`–`4x`), fast-forward (`+1h`, `+2h`, `+5h`), `08:00` Sleep recovery, part-time jobs, and weekly living expenses.
- **Practical Skill Academies & Business Reports:** Curated Academy microlearning tracks, Business Strategy Simulator, revenue/MRR tracking, and user reviews.

## Technology Stack

- **Frontend:** React 19, TypeScript 5.7, Vite 6, HTML5 2.5D Canvas
- **Desktop Runtime:** Tauri v2 + Rust (`src-tauri/`)
- **Testing:** Vitest 3 (TypeScript/simulation) + `cargo test` (Rust/Tauri storage & Steam fallback)

## Prerequisites

- **Node.js** (LTS 20+ recommended) & **npm**
- **Rust** (`rustup` + stable MSVC toolchain on Windows) & **Microsoft Edge WebView2** (for Tauri desktop builds)

## Quick Start

```bash
# 1. Install Node dependencies cleanly from package-lock.json
npm ci

# 2. Optional: copy environment template
cp .env.example .env

# 3. Run web dev preview
npm run dev

# 4. Run Tauri Demo Edition desktop dev window
npm run tauri:dev:demo
```

## Build, Test & Audit Commands

```bash
# Production frontend build (Demo Edition -> dist-demo/)
npm run build:demo

# Full Windows x64 Demo Edition desktop build + NSIS installer (Tauri v2)
npm run tauri:build:demo

# TypeScript check
npx tsc --noEmit

# Vitest suite (Demo & core unit/simulation tests)
npx vitest run src/core/demo/__tests__/demoApiClockSleep.test.ts src/core/demo/__tests__/demoEdition.test.ts src/core/demo/__tests__/demoBalanceSimulation.test.ts src/platform/__tests__/tauriAdapter.test.ts

# Rust / Tauri unit tests
npm run test:rust

# Fictional AI branding audit
npm run audit:branding
```

## Environment Variables

See [`.env.example`](.env.example) for optional variables (`VITE_APP_EDITION`, `VITE_STEAM_STORE_URL`, `VIBE_CODE_USER_DATA_DIR`, `VIBE_CODE_ELECTRON_MIGRATION_SOURCE`). No external AI API keys are required.

## Known Demo Limitations

- Product categories are limited to **Website** and **Mobile Application**; maximum **2** launched products and **1** concurrent active project.
- **AI Router**, select Academy tracks, and non-starter AI providers are locked in the Demo Edition.
- Tauri desktop packaging is configured primarily for **Windows x64** (`nsis`).

For cloud/clean-machine setup instructions, see [docs/GITHUB_CLOUD_SETUP.md](docs/GITHUB_CLOUD_SETUP.md).
