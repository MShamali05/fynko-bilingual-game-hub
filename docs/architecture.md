# FYNKO — Verified System Architecture & Relational Data Model

This document details the verified engineering architecture of **FYNKO**: the React 19 + TanStack Start/Router (Vite 7) frontend, Edge RPC boundary (`createServerFn` on `workerd`), PostgreSQL relational schema on Lovable Cloud, Supabase Realtime CDC + 4-second reconciliation fallback loop, zero-knowledge Row-Level Security (RLS) boundary for *Mafia Night*, and bidirectional EN/AR localization.

---

## 1. End-to-End Runtime Topology

```text
+-----------------------------------------------------------------------------+
|  CLIENT: React 19 SPA · TanStack Start & Router (Vite 7) · Tailwind CSS v4  |
|                                                                             |
|  - LanguageProvider (src/lib/i18n.tsx): root dir="ltr"|"rtl" & lang         |
|    * Alphanumeric room codes (e.g., 43NMZV) & scores isolated in dir="ltr"  |
|  - Mode A: Local Pass-and-Play (in-memory React state)                      |
|  - Mode B: Join by Code (src/routes/room.$code.tsx)                         |
|    * Guest-first cryptographic UUID: fynko.playerKey in localStorage        |
|    * WebSocket CDC subscription + 4-second reconciliation polling fallback  |
+----------------------------+----------------------------+-------------------+
                             |                            |
            WebSocket CDC    |                            | Type-Safe RPC
         (rooms, players,    |                            | (createServerFn)
           room_answers)     |                            v
                             |         +--------------------------------------+
                             |         | EDGE RUNTIME (workerd)               |
                             |         | - Authoritative deadline & grading   |
                             |         |   deadline = now() + duration        |
                             |         |   margin   = deadline - submittedAt  |
                             |         | - mafiaMe(roomId, playerKey)         |
                             |         | - fetchLeaderboard (top-20 public)   |
                             |         +------------------+-------------------+
                             |                            |
                             v                            v
+-----------------------------------------------------------------------------+
|  DATA PLANE: PostgreSQL (Lovable Cloud) + Supabase Realtime (Postgres CDC)  |
|                                                                             |
|  [Public Policy: 12h Ephemeral Room Window]      [RLS LOCKED: 0 Client SEL] |
|  - public.rooms                                  - public.mafia_state       |
|  - public.room_players (room_id, player_key)       (Master roles & actions; |
|  - public.room_answers                              server-RPC access only) |
|  - public.profiles                                                          |
|  - public.scores                                                            |
+-----------------------------------------------------------------------------+
```

---

## 2. Resilient Sync Loop, Seat Re-Attachment & Anti-Cheat Timing

```mermaid
sequenceDiagram
    autonumber
    participant Client as Player Client (room.$code.tsx)
    participant LS as localStorage (fynko.playerKey)
    participant Edge as TanStack createServerFn (workerd)
    participant PG as PostgreSQL (Lovable Cloud)
    participant RT as Supabase Realtime (Postgres CDC)

    Client->>LS: Read or mint cryptographic UUID (fynko.playerKey)
    Client->>Edge: Join / Re-attach room via (room_id, player_key)
    Edge->>PG: Upsert seat in public.room_players (prevents ghost entries)
    PG->>RT: Emit Postgres CDC event (rooms / room_players / room_answers)
    RT-->>Client: Push real-time state update over WebSocket

    Note over Client,Edge: Mobile tab backgrounding or WebSocket throttle protection
    loop Every 4 seconds (Reconciliation Fallback)
        Client->>Edge: Poll authoritative room snapshot
        Edge->>PG: Query room + players + answers (12h active policy)
        Edge-->>Client: Reconcile missed CDC events
    end

    Note over Client,PG: Server-Authoritative Anti-Cheat Timing
    Edge->>PG: Start round with deadline = now() + roundDurationSeconds
    Client->>Edge: Submit answer payload
    Edge->>Edge: Grade against server clock (deadline - submittedAt)
    Edge->>PG: Persist validated score to public.room_answers / public.scores
```

### Why Both CDC and 4-Second Polling?
Mobile browsers aggressively suspend backgrounded tabs and drop idle WebSocket connections. Subscribing to Supabase Realtime Postgres CDC delivers low-latency updates during active play, while the **4-second reconciliation polling fallback** guarantees eventual consistency whenever a player switches apps or loses connectivity momentarily—re-attaching seamlessly to their original seat, score, and role via `(room_id, player_key)`.

---

## 3. Relational Database Schema & Governance

```mermaid
erDiagram
    ROOMS ||--|{ ROOM_PLAYERS : "has seats"
    ROOMS ||--o{ ROOM_ANSWERS : "records submissions"
    ROOMS ||--o| MAFIA_STATE : "locks secret state"
    ROOM_PLAYERS ||--o{ ROOM_ANSWERS : "submits"
    PROFILES ||--o{ SCORES : "accumulates"
    PROFILES ||--o{ ROOM_PLAYERS : "optional link"

    ROOMS {
        uuid id PK
        text code UK "Short alphanumeric code e.g. 43NMZV"
        text game_type "trivia | word_duel | act_it_out | mafia_night"
        text difficulty "easy | medium | hard"
        text phase
        timestamptz round_deadline "Server-computed deadline"
        timestamptz updated_at "12h ephemeral policy anchor"
    }

    ROOM_PLAYERS {
        uuid id PK
        uuid room_id FK "Composite identity with player_key"
        uuid player_key "Guest-first cryptographic UUID"
        uuid profile_id FK "Nullable for guest mode"
        text display_name
        int score
        boolean is_host
        boolean is_alive
    }

    ROOM_ANSWERS {
        uuid id PK
        uuid room_id FK
        uuid room_player_id FK
        int round_index
        jsonb payload
        timestamptz submitted_at "Graded against server deadline"
        int points_awarded
    }

    MAFIA_STATE {
        uuid room_id PK "FK -> rooms.id | ZERO client SELECT under RLS"
        jsonb role_assignments "Master hidden role map"
        jsonb night_actions "Mafia / Doctor / Sheriff targets"
        text phase "Roles Reveal | Night | Day | Voting | Resolution"
        jsonb resolution_log
    }

    PROFILES {
        uuid id PK
        text display_name
        text preferred_locale "en | ar"
        text active_skin
        timestamptz created_at
    }

    SCORES {
        uuid id PK
        uuid profile_id FK
        text game_type
        int score
        timestamptz recorded_at
    }
```

### Data Governance Policies
1. **12-Hour Ephemeral Room Expiry:** Active room visibility is constrained in PostgreSQL policies via `updated_at > now() - interval '12 hours'`, keeping stale party rooms from accumulating in live queries.
2. **Sanitized Public Leaderboard (`src/lib/leaderboard.functions.ts`):** `fetchLeaderboard` executes server-side and returns only a sanitized **top-20 public projection**, preventing raw table enumeration or exposure of private player metadata.
3. **Key Management Hygiene:** Client bundles reference only the publishable anon key (`VITE_SUPABASE_PUBLISHABLE_KEY`); privileged server credentials exist exclusively in the Edge RPC runtime environment.

---

## 4. Zero-Knowledge RLS Boundary (*Mafia Night*)

In browser-based social deduction games, any hidden role sent over a shared WebSocket channel or exposed to a permissive client `SELECT` policy can be read immediately in browser DevTools.

FYNKO eliminates this leak vector at the database layer:
- **`public.mafia_state` Lockout:** PostgreSQL Row-Level Security grants **zero client `SELECT` privileges** on `public.mafia_state`, preventing direct table reads and Realtime channel sniffing.
- **Scoped `mafiaMe` Server Function (`createServerFn`):** Each player's client calls `mafiaMe`, passing its room context and `fynko.playerKey`. The Edge RPC validates `(room_id, player_key)` and returns a strictly partitioned projection:

| Player Role | Permitted `mafiaMe` Projection | Withheld Data |
| --- | --- | --- |
| **Citizen** | Own role identity only | All other players' roles & night actions |
| **Mafia** | Own role + Mafia teammates' identities | Non-Mafia special roles & Doctor/Sheriff targets |
| **Doctor / Sheriff** | Own role + own night target selections/results | All other players' private roles & opposing actions |

### Host-Driven Phase Machine & Deterministic Win Evaluation

```mermaid
stateDiagram-v2
    [*] --> RolesReveal: Host starts Mafia Night
    RolesReveal --> Night: Players acknowledge private mafiaMe view
    Night --> Day: Night targets locked & resolved server-side
    Day --> Voting: Host advances from discussion
    Voting --> Resolution: Ballots tallied server-side
    Resolution --> TownWins: Alive Mafia == 0
    Resolution --> MafiaWins: Alive Mafia >= Alive Town
    Resolution --> Night: Game continues
    TownWins --> [*]
    MafiaWins --> [*]
```

---

## 5. Game Engine State Machines

1. **Trivia Showdown:**
   - Synchronized Q&A state machine with `Easy` / `Medium` / `Hard` score multipliers.
   - Server-authoritative deadlines (`deadline = now() + roundDurationSeconds`) grade submissions on `deadline - submittedAt`.
   - Dynamic React keying on `questionIndex` forces clean component remounts between turns, eliminating stale interval/timer leaks.
2. **Word Duel:**
   - Turn-based word submission workflow with dictionary verification and real-time turn handoff synchronized via Postgres CDC + 4s reconciliation.
3. **Act It Out:**
   - **216 curated bilingual prompts** partitioned evenly into **72 Easy**, **72 Medium**, and **72 Hard** entries.
   - Uses a non-repeating deck cycle (`shuffleWithoutImmediateRepeat`) that guarantees the first card after a deck reshuffle never duplicates the final card of the previous cycle.
4. **Mafia Night:**
   - Zero-knowledge social deduction for 4–21 players backed by locked `public.mafia_state`, `mafiaMe` scoped views, the 5-stage host phase machine, and deterministic win checks.

---

## 6. Bidirectional i18n (`src/lib/i18n.tsx`)

- **`LanguageProvider`:** Toggles root `dir="rtl"` and `lang="ar"` when switching to Arabic (`dir="ltr"` and `lang="en"` for English).
- **Tailwind CSS v4 Logical Properties:** Spacing, borders, and alignment use logical primitives so navigation rails, cards, and modals mirror cleanly without duplicate CSS overrides.
- **Explicit LTR Isolation:** Alphanumeric room codes (e.g., `43NMZV`) and numeric scores are wrapped in explicit `dir="ltr"` containers so character order stays intact inside Arabic RTL layouts.

---

## 7. Future Engineering Roadmap

- **WebRTC Phase-Muted Audio Rooms:** Low-latency room audio integrated directly with the *Mafia Night* phase state machine to automate voice permissions across Night and Day phases.
- **Heartbeat Host-Failover Migration:** Periodic client heartbeats paired with deterministic host promotion so an active room survives host disconnection without restarting the session.
