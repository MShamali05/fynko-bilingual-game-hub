# FYNKO — System Architecture & Relational Data Model

This document details the client-to-database state synchronization flow, relational schema design, Row-Level Security (RLS) privacy boundaries, and bilingual LTR/RTL localization architecture behind **FYNKO**.

---

## 1. End-to-End Runtime Flow

```mermaid
sequenceDiagram
    autonumber
    participant Host as Host Client (EN / LTR)
    participant Guest as Player Client (AR / RTL)
    participant Auth as Supabase Auth / Guest Token
    participant PG as Supabase PostgreSQL + RLS
    participant RT as Supabase Realtime

    Host->>PG: Create room (game_type, difficulty, room_code)
    PG-->>Host: Return room_id & join code
    Host->>RT: Subscribe to room channel (room_code)

    Guest->>Auth: Resolve guest session or authenticated user
    Guest->>PG: Join room via room_code (insert into room_players)
    PG->>RT: Broadcast updated roster to room subscribers
    RT-->>Host: Render updated player list (LTR)
    RT-->>Guest: Render updated player list (RTL)

    Host->>PG: Start round / trigger role assignment
    PG->>PG: Write private roles (Mafia Night) or secret prompt (Act It Out)
    PG->>RT: Broadcast public phase change (round_started)
    Guest->>PG: Fetch own private role (enforced by RLS policy)
    PG-->>Guest: Return only requesting player's role record
```

---

## 2. Relational Database Model (PostgreSQL)

```mermaid
erDiagram
    PROFILES ||--o{ ROOM_PLAYERS : joins
    PROFILES ||--o{ USER_ACHIEVEMENTS : unlocks
    ROOMS ||--|{ ROOM_PLAYERS : contains
    ROOMS ||--|{ ROUNDS : progresses
    ROUNDS ||--o{ PLAYER_ROLES : assigns
    ROUNDS ||--o{ ROUND_ACTIONS : records

    PROFILES {
        uuid id PK
        text display_name
        text preferred_locale "en | ar"
        text active_skin_id
        int total_points
        timestamptz created_at
    }

    ROOMS {
        uuid id PK
        text room_code UK
        text game_type "trivia_showdown | word_duel | act_it_out | mafia_night"
        text difficulty "easy | medium | hard"
        text status "lobby | active | finished"
        uuid host_player_id FK
        timestamptz created_at
    }

    ROOM_PLAYERS {
        uuid id PK
        uuid room_id FK
        uuid profile_id FK "nullable for guest sessions"
        text session_token
        text nickname
        boolean is_alive
        int score
        timestamptz joined_at
    }

    ROUNDS {
        uuid id PK
        uuid room_id FK
        int round_number
        text phase "setup | night | day_discussion | voting | reveal"
        jsonb public_payload
        timestamptz started_at
    }

    PLAYER_ROLES {
        uuid id PK
        uuid round_id FK
        uuid room_player_id FK
        text role_name "hidden under RLS"
        text secret_prompt "nullable, hidden under RLS"
    }

    ROUND_ACTIONS {
        uuid id PK
        uuid round_id FK
        uuid actor_player_id FK
        text action_type "vote | guess | word_submit | night_target"
        jsonb action_payload
        timestamptz created_at
    }

    USER_ACHIEVEMENTS {
        uuid id PK
        uuid profile_id FK
        text achievement_code
        timestamptz unlocked_at
    }
```

---

## 3. Role-Privacy & Access Control Boundaries (RLS)

Hidden-information party games (*Mafia Night* for 4–21 players, and the secret prompt holder in *Act It Out*) fail if private game state leaks through shared broadcast payloads or browser DevTools network tabs.

FYNKO separates **public room state** from **private per-player state**:

1. **Public Room & Phase Tables (`rooms`, `room_players`, `rounds`):**
   - Readable by active members of the matching `room_id`.
   - Carries only non-sensitive metadata: room code, difficulty tier, player nicknames, phase status, public timers, and revealed round outcomes.
2. **Private Role & Secret Prompt Table (`player_roles`):**
   - Protected by PostgreSQL **Row-Level Security (RLS)** so `SELECT` queries return rows strictly where the row's `room_player_id` matches the requesting player's authenticated user ID or verified room session token.
   - Prevents players from inspecting opponents' roles during *Mafia Night* or reading the performer's hidden prompt during *Act It Out*.
3. **Key Management Hygiene:**
   - The frontend uses only the public publishable/anon key (`VITE_SUPABASE_PUBLISHABLE_KEY`) via environment variables; privileged server-side admin keys are never bundled into client code or version control.

---

## 4. Bilingual i18n (English LTR & Arabic RTL)

- **Session-Independent Locale Toggle:** Each player controls their own `EN` / `ع` toggle in the top navigation bar without disrupting other participants in the same room.
- **Directional Layout Mirroring:** Switching locales updates the root document direction (`dir="ltr"` ↔ `dir="rtl"`) and CSS logical properties (`margin-inline`, `padding-inline`, flex alignment) so navigation rails, room-code inputs, badges, and game cards mirror cleanly.
- **Difficulty & Progression Continuity:** Difficulty presets (`Easy`, `Medium`, `Hard`) and progression hubs (`Profile`, `Skins`, `Achievements`, `Leaderboard`) share canonical enum keys in PostgreSQL while rendering localized labels on the client.

---

## 5. Guest Mode vs. Authenticated Progression

| Capability | Guest Mode (Local Device) | Authenticated Account (Supabase Auth) |
| --- | --- | --- |
| Join & play all 4 games | Supported | Supported |
| Switch EN (LTR) / AR (RTL) | Supported | Persisted in user profile |
| Local session progress | Stored on current device only | Synced to PostgreSQL across devices |
| Profile, Skins, Achievements, Leaderboard | Device-scoped preview | Persistent account progression |
