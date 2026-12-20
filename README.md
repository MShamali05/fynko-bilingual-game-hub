# FYNKO — Bilingual Multiplayer Party Game Hub (EN/AR)

A server-authoritative, zero-download bilingual (**English LTR / Arabic RTL**) multiplayer party game web hub built with **React 19**, **TanStack Start**, **TanStack Router (Vite 7)**, **Tailwind CSS v4**, and **PostgreSQL on Lovable Cloud + Supabase Realtime**.

> **Live Demo:** [https://fynko.lovable.app](https://fynko.lovable.app)

![FYNKO Bilingual Game Hub Interface](docs/screenshots/fynko-hub.jpg)

---

## 1. Overview & Product Problem

Browser-based social party games routinely break down under real-world group conditions:

1. **Onboarding & Disconnect Friction:** Forcing every participant to install an app or register an account stalls group play, while mobile tab backgrounding drops WebSocket connections and leaves ghost players behind.
2. **Client-Side State Leaks & Clock Tampering:** Broadcasting full game state to clients breaks hidden-role games (players can inspect WebSocket frames in DevTools), and trusting client clocks allows timer manipulation.
3. **Bilingual Layout Breakage:** Mixed English and Arabic rooms need true **LTR / RTL** mirroring without scrambling alphanumeric room codes or numeric scores.

**Engineering Solution:** FYNKO is a completed non-commercial MIS & full-stack web product showcase supporting both **Local Pass-and-Play** (in-memory React state) and **Join-by-Code** multiplayer (`src/routes/room.$code.tsx`). It pairs **Postgres Change Data Capture (CDC)** over WebSockets with a **4-second reconciliation polling fallback**, guest-first cryptographic UUID seat persistence (`fynko.playerKey`), server-authoritative deadline timing, and zero-knowledge **Row-Level Security (RLS)** role partitioning via Edge RPC functions (`createServerFn` on `workerd`).

---

## 2. System Architecture & Data Model

### Runtime Topology & Resilient Sync Loop

```mermaid
flowchart LR
    subgraph Client["React 19 SPA (TanStack Start + Router · Vite 7 · Tailwind CSS v4)"]
        UI["Bilingual UI (LanguageProvider: EN LTR / AR RTL)"]
        LOCAL["Local Pass-and-Play (In-Memory React State)"]
        ROOM["Join by Code (src/routes/room.$code.tsx)"]
        KEY["Guest UUID (fynko.playerKey in localStorage)"]
    end

    subgraph Edge["TanStack createServerFn RPCs (Edge Runtime / workerd)"]
        RPC_GAME["Authoritative Round, Deadline & Scoring RPCs"]
        RPC_MAFIA["mafiaMe (Scoped Zero-Knowledge Role View)"]
        RPC_LB["fetchLeaderboard (Top-20 Sanitized Public Projection)"]
    end

    subgraph Data["PostgreSQL (Lovable Cloud) + Supabase Realtime"]
        PUB[("Public Tables (12h Ephemeral Policy)\npublic.rooms · public.room_players · public.room_answers\npublic.profiles · public.scores")]
        LOCKED[("RLS-Locked Table (Zero Client SELECT)\npublic.mafia_state")]
        CDC["Supabase Realtime (Postgres CDC over WebSockets)"]
    end

    ROOM <-->|WebSocket CDC Subscription| CDC
    ROOM -->|4s Reconciliation Polling Fallback| RPC_GAME
    ROOM -->|playerKey Validated RPC| RPC_MAFIA
    UI -->|Public Top-20 Query| RPC_LB
    KEY -.->|Matches room_id + player_key| ROOM

    RPC_GAME --> PUB
    RPC_MAFIA --> LOCKED
    RPC_LB --> PUB
    PUB -->|CDC Broadcast| CDC
```

### Core Engineering Pillars
- **Two Modes & Resilient Sync Loop:** Supports zero-network **Local Pass-and-Play** (in-memory React state) alongside **Join-by-Code** rooms (`src/routes/room.$code.tsx`) subscribed to Supabase Realtime Postgres CDC on `rooms`, `room_players`, and `room_answers`, backed by a **4-second reconciliation polling fallback** to recover seamlessly from mobile backgrounded tabs or throttled WebSockets.
- **Guest-First Seat Persistence:** Generates a cryptographic UUID (`fynko.playerKey` stored in `localStorage`) matched on `(room_id, player_key)` so disconnected players re-attach directly to their exact seat, score, and role without creating ghost entries.
- **Server-Authoritative Anti-Cheat Timing:** Round deadlines are computed exclusively on the server (`deadline = now() + roundDurationSeconds`), and submissions are graded against the server clock (`deadline - submittedAt`) so client clock skew or browser tampering cannot extend timers.
- **Zero-Knowledge RLS Security Boundary (`public.mafia_state`):** Master roles and night actions are stored in `public.mafia_state` with Row-Level Security completely locked (**zero client `SELECT` privileges**), blocking DevTools network/WebSocket sniffing. Clients invoke the `mafiaMe` TanStack `createServerFn` RPC (`workerd`), which validates `playerKey` and returns strictly role-scoped projections.
- **Database Governance & Ephemeral Hygiene:** Relational schema (`public.rooms` → `public.room_players` → `public.room_answers`, plus locked `public.mafia_state`, `public.profiles`, and `public.scores`) enforces a **12-hour ephemeral room expiry** (`updated_at > now() - interval '12 hours'`) via Postgres policies, while `fetchLeaderboard` (`src/lib/leaderboard.functions.ts`) exposes only sanitized top-20 public projections.
- **Bidirectional i18n (`src/lib/i18n.tsx`):** `LanguageProvider` toggles root `dir="rtl"` and `lang` for Arabic alongside Tailwind CSS v4 logical properties, while wrapping alphanumeric room codes (e.g., `43NMZV`) and scores in explicit `dir="ltr"` containers so codes remain readable in RTL layouts.

For the full sequence diagram, relational ER schema, RLS access-control matrix, and game state-machine specifications, see [docs/architecture.md](docs/architecture.md).

---

## 3. Core Modules (4 Game Engines)

| Game Module | Category | Key Engineering Mechanics |
| --- | --- | --- |
| **Trivia Showdown** | `TRIVIA` | Synchronized Q&A state machine with `Easy` / `Medium` / `Hard` score multipliers, server-authoritative deadline grading, and dynamic React keying on `questionIndex` to eliminate timer leaks between turns. |
| **Word Duel** | `WORDS` | Turn-based word submission loop with dictionary verification and real-time player handoff state synchronization. |
| **Act It Out** | `PARTY` | **216 curated bilingual prompts** (72 Easy, 72 Medium, 72 Hard) driven by a non-repeating deck cycle (`shuffleWithoutImmediateRepeat`) that prevents consecutive repeats even across deck reshuffles. |
| **Mafia Night** | `SOCIAL DEDUCTION` | Zero-knowledge social deduction for 4–21 players backed by RLS-locked `public.mafia_state` and the `mafiaMe` scoped RPC (Citizens see only their role; Mafia see teammates; Doctor/Sheriff see only their night targets). Host-driven phase machine (`Roles Reveal -> Night -> Day -> Voting -> Resolution`) with deterministic win evaluation (`Alive Mafia = 0` → Town Wins; `Alive Mafia >= Alive Town` → Mafia Wins). |

### Future Engineering Roadmap
- **WebRTC Phase-Muted Audio Rooms:** Integrated peer-to-peer voice channels automatically muted/unmuted by the *Mafia Night* phase state machine (e.g., muting town players during Night phases while opening Mafia coordination).
- **Heartbeat Host-Failover Migration:** Deterministic host-transfer protocol triggered by missed player heartbeats so active rooms promote a new host automatically without interrupting an ongoing round.

---

## 4. Live Demo & Local Setup

### Live Demo
- **Deployed Web App:** [https://fynko.lovable.app](https://fynko.lovable.app)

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

> **Note:** This repository is published as a sanitized architecture and engineering case study containing verified system topology, database schema specifications, security boundaries, environment templates, and UI documentation.

### Local Environment Configuration (Template)
When running the React 19 / TanStack Start + Supabase application locally from the source bundle:

```bash
# 1. Install dependencies
npm install

# 2. Configure Supabase credentials from the provided template
cp .env.example .env.local
# Populate VITE_SUPABASE_URL and VITE_SUPABASE_PUBLISHABLE_KEY in .env.local

# 3. Start the Vite 7 development server
npm run dev
```

*Built as a completed non-commercial MIS & full-stack web product showcase demonstrating relational database governance, real-time Postgres CDC sync, zero-knowledge Row-Level Security, server-authoritative timing, and bidirectional EN/AR UX design.*
