# FYNKO — Bilingual Multiplayer Party Game Hub (EN/AR)

A zero-download, bilingual (**English LTR / Arabic RTL**) multiplayer party game web hub featuring four real-time social games backed by **React**, **TypeScript**, and **Supabase** (PostgreSQL, Realtime synchronization, and Row-Level Security).

> **Live Demo:** [https://fynko.lovable.app](https://fynko.lovable.app)

![FYNKO Bilingual Game Hub Interface](docs/screenshots/fynko-hub.jpg)

---

## 1. Overview & Product Problem

Social and group party games on mobile or desktop typically suffer from two adoption bottlenecks:

1. **Onboarding Friction:** Requiring every player in a room to download a native app, create an account, or pass through heavy setup screens kills group momentum before round one starts.
2. **Bilingual Layout Mismatches:** Mixed English and Arabic groups rarely get first-class **LTR (English)** and **RTL (Arabic)** support inside the same live session—forcing players to choose between broken UI mirroring or excluding non-English speakers.

**Product Solution:** FYNKO is a browser-native multiplayer hub built as a non-commercial MIS and full-stack web product showcase. Players can jump straight in via **guest mode** (local device persistence) or **sign in** to persist profiles, skins, achievements, and leaderboards, toggle seamlessly between **English (`EN`)** and **Arabic (`ع`)** at any point, select difficulty tiers (`Easy`, `Medium`, `Hard`), and join shared rooms with a short room code.

---

## 2. System Architecture & Data Model

FYNKO separates interactive client state from authoritative relational game state using a **React / TypeScript** frontend paired with **Supabase PostgreSQL**, **Supabase Realtime**, and **Row-Level Security (RLS)**.

```mermaid
flowchart LR
    subgraph Clients["Bilingual Web Clients (React + TypeScript)"]
        C1["Player A (EN / LTR)"]
        C2["Player B (AR / RTL)"]
        C3["Guest or Authenticated Session"]
    end

    subgraph Supabase["Supabase Backend"]
        AUTH["Supabase Auth (Optional Sign-In)"]
        RLS["Row-Level Security (Role-Privacy Policies)"]
        DB[("PostgreSQL Relational Schema\nrooms · room_players · rounds · private_roles · profiles")]
        RT["Supabase Realtime (Room & Phase Sync)"]
    end

    C1 & C2 & C3 -->|Room Actions & Votes| RLS
    C3 -.->|Optional Progress Sync| AUTH
    AUTH --> RLS
    RLS --> DB
    DB -->|Change Broadcast| RT
    RT -->|Live State Updates| C1 & C2
```

### Key Architectural Pillars
- **Relational Room & Round State (`PostgreSQL`):** Models game lobbies (`rooms`), participants (`room_players`), turn/round progression (`rounds`), and progression metadata (`profiles`, `skins`, `achievements`, `leaderboard`) with normalized foreign-key relationships and strict state transitions.
- **Real-Time Room Synchronization (`Supabase Realtime`):** Synchronizes lobby membership, difficulty selection, active round prompts, phase transitions (e.g., Day/Night cycles), and vote tallies across connected clients using room-code channels.
- **Role-Visibility Access Control (`Row-Level Security`):** Enforces per-player data isolation at the database layer so hidden-role assignments (such as secret Mafia roles in *Mafia Night* or private actor prompts in *Act It Out*) are readable only by the authorized player rather than exposed in shared client payloads.
- **Bilingual i18n (`EN` LTR / `AR` RTL):** Dynamically switches localized copy and document direction (`dir="ltr"` ↔ `dir="rtl"`) per user session so English and Arabic players can play inside the same room without layout breakage.
- **Progressive Persistence:** Supports zero-friction guest sessions saved locally on the device alongside optional authenticated accounts for cross-device progression.

For the full entity-relationship diagram, RLS policy boundaries, and state-transition flow, see [docs/architecture.md](docs/architecture.md).

---

## 3. Core Modules (4 Game Engines)

| Game Module | Category | Mode & Scope | Core Mechanics |
| --- | --- | --- | --- |
| **Trivia Showdown** | `TRIVIA` | `GROUP` | Rapid-fire question rounds with configurable heat levels (`Easy`, `Medium`, `Hard`) designed for fast pass-and-play or rival head-to-head play. |
| **Word Duel** | `WORDS` | `GROUP` | Head-to-head lexical race where two players compete to construct valid words from a shared letter pool under time pressure. |
| **Act It Out** | `PARTY` | `GROUP` | Charades-style party loop delivering a secret prompt to the active performer while the rest of the room shouts guesses before the round timer expires. |
| **Mafia Night** | `SOCIAL DEDUCTION` | `GROUP` (4–21 players) | Multi-phase hidden-role deduction supporting 4–21 players, alternating between secret night actions and daytime town discussion/voting backed by role-visibility access controls. |

### Hub & Progression Modules
- **Room Join Bar:** Instant code-based room entry (`Join a room` → `Enter code`) for multiplayer sessions.
- **Difficulty Selector:** Global `Easy` / `Medium` / `Hard` heat-level toggle directly from the hub header.
- **Meta-Progression Shell:** Sidebar navigation for **Hub**, **Profile**, **Skins**, **Achievements**, and **Leaderboard** with explicit guest-session status messaging and one-click sign-in upgrade.

---

## 4. Live Demo & Local Setup

### Live Demo
Try the deployed web application directly in your browser (no installation required):
- **Live URL:** [https://fynko.lovable.app](https://fynko.lovable.app)

### Repository Structure
```text
fynko-bilingual-game-hub/
├── README.md
├── .env.example
├── .gitignore
└── docs/
    ├── architecture.md
    └── screenshots/
        └── fynko-hub.jpg
```

> **Note:** This repository is published as a sanitized architecture and product case study with environment templates, system diagrams, and UI documentation.

### Local Environment Configuration (Template)
When running the React/Vite + Supabase application locally from the source bundle:

```bash
# 1. Install dependencies
npm install

# 2. Configure Supabase credentials from the provided template
cp .env.example .env.local
# Populate VITE_SUPABASE_URL and VITE_SUPABASE_PUBLISHABLE_KEY in .env.local

# 3. Start the local development server
npm run dev
```

*Built as a non-commercial MIS & full-stack web product showcase demonstrating relational database modeling, real-time state sync, Row-Level Security role isolation, and bilingual EN/AR UX design.*
