# 🔍 Mystery Agency

A collaborative, community-driven detective game built for the **Reddit Developer Platform (Devvit)**. Players work together to solve complex crime files, analyze clues, submit theories, and vote on community ideas. The top-voted theory becomes **canon** and drives a dynamic, multi-chapter campaign.

![Reddit Devvit](https://img.shields.io/badge/Platform-Reddit_Devvit_v0.13.7-FF4500?logo=reddit&logoColor=white)
![Phaser Engine](https://img.shields.io/badge/Frontend-Phaser_v4.2.0-2ecc71?logo=phaser&logoColor=white)
![Hono Server](https://img.shields.io/badge/Backend-Hono_v4.12.28-E36002?logo=hono&logoColor=white)
![TypeScript](https://img.shields.io/badge/Language-TypeScript_v6.0.3-3178c6?logo=typescript&logoColor=white)
![License](https://img.shields.io/badge/License-BSD_3--Clause-blue)

---

## 📖 Table of Contents

- [🎯 Overview](#-overview)
- [🧩 Problem Statement & Solution](#-problem-statement--solution)
- [🎮 Gameplay Loop & Mechanics](#-gameplay-loop--mechanics)
- [📊 Progression, Ranks & Achievements](#-progression-ranks--achievements)
- [🏗️ Technical Architecture](#%EF%B8%8F-technical-architecture)
- [📂 Project Structure](#-project-structure)
- [⚙️ Tech Stack](#%EF%B8%8F-tech-stack)
- [🗄️ Database Architecture (Redis Keys)](#%EF%B8%8F-database-architecture-redis-keys)
- [🔒 Security & Fair Play Guards](#-security--fair-play-guards)
- [🔌 API Reference](#-api-reference)
- [🚀 Installation & Local Development](#-installation--local-development)
- [🚢 Deployment Guide](#-deployment-guide)
- [🛠️ Moderator Admin Guide](#%EF%B8%8F-moderator-admin-guide)
- [🗺️ Roadmap](#%EF%B8%8F-roadmap)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)

---

## 🎯 Overview

**Mystery Agency** runs natively inside Reddit feeds using Devvit Webviews. In the Reddit feed, it renders a lightweight, branded inline splash card. Tapping **Start Investigation** expands the post into an immersive, fullscreen Phaser-based detective suite. 

Backed by a lightweight REST API built on Hono and backed by Reddit-managed Redis, the game drives community consensus: **the truth of the mystery is decided by community vote.**

---

## 🧩 Problem Statement & Solution

### The Challenge
Subreddit roleplay, mystery events, and community-driven storytelling traditionally suffer from:
*   **High Moderator Overhead**: Moderators must manually count votes, track player stats, edit posts, and write updates.
*   **Fragmented Discourse**: Discussion is scattered across comments, making it difficult to establish a single source of truth.
*   **Limited Engagement**: Static text posts lack visual immersion, interactive boards, and structured game rules.

### The Solution
Mystery Agency automates and gamifies community storytelling:
*   **Immersive Game Client**: A Phaser 4 interface loaded with animated clue folders, interactive evidence cards, and progress HUDs.
*   **Automated Scheduling**: A hybrid state machine handles phase transitions (Submissions ➡️ Voting ➡️ Canonization ➡️ Next Chapter) on a default 12-hour timer.
*   **Decentralized Consensus**: The community's highest-voted theory becomes the true lore, shaping the starting point of the next chapter.
*   **Subreddit-Native Controls**: Real-time moderation tools built directly into the game UI let moderators override timers, skip phases, reset campaigns, or manually award canon.

---

## 🎮 Gameplay Loop & Mechanics

The game campaign spans a **10-chapter arc** divided into two books:

```
[Chapter Start] ➡️ 🧪 Submissions (12h) ➡️ 🗳️ Voting Opens (12h) ➡️ 🏆 Canon Picked ➡️ [Next Chapter]
```

1.  **Investigate**: Explore the **Evidence Board** containing clues grouped by type:
    *   `EVIDENCE` (Physical clues/forensics)
    *   `TESTIMONY` (Dialogue transcriptions)
    *   `DOCUMENT` (Logs, ledgers, and credentials)
2.  **Formulate & Submit**: Draft a theory of up to 280 characters. Select the theory type (`Suspect`, `Motive`, `Method`, or `Prediction`) and tag at least one valid clue. Submission rules are restricted server-side (only 1 submission per chapter).
3.  **Cast Votes**: Once the voting phase begins, browse community theories and upvote. Voters earn XP; authors earn XP when their theories receive votes. Daily vote counts are capped based on the player's rank.
4.  **Enact Canon**: At the end of the voting phase, the top-voted theory becomes **canon**. The author receives a massive XP reward, and the next chapter is loaded.
5.  **Campaign Finale**: Repeat through all ten chapters to solve the overarching case.
    *   **Book One (Ch. 1-5) — The Red Fox**: Trace a series of calling-card museum heists back to the first Fox and discover the mastermind has a twin.
    *   **Book Two (Ch. 6-10) — The Second Fox**: Track the sibling through copycat robberies, insurance shell companies, safehouse tunnels, and double bluffs to the finale.

---

## 📊 Progression, Ranks & Achievements

### XP Earnings

| Action | XP Reward | Frequency |
| :--- | :--- | :--- |
| **Daily Login** | `+5 XP` | Once per calendar day |
| **Submit a Theory** | `+10 XP` | Once per chapter |
| **Cast a Vote** | `+2 XP` | Per vote cast |
| **Receive a Vote** | `+5 XP` | Per upvote received |
| **Theory Canonized** | `+100 XP` | When theory is crowned winner |
| **7-Day Streak** | `+50 XP` | Maintaining active submissions |
| **30-Day Streak** | `+200 XP` | Maintaining active submissions |

### Detective Ranks & Daily Voting Limits
Ranks are calculated dynamically based on total XP. Higher ranks allow players to cast more votes per day:

```
Rookie (0 XP) ➡️ Investigator (101 XP) ➡️ Detective (501 XP) ➡️ Sr. Detective (2,001 XP) ➡️ Lead Detective (5,001 XP) ➡️ Director (10,000+ XP)
```

*   **Rookie** (`0 - 100 XP`): Max 5 votes/day | Max 1 active theory
*   **Investigator** (`101 - 500 XP`): Max 8 votes/day | Max 2 active theories
*   **Detective** (`501 - 2,000 XP`): Max 12 votes/day | Max 3 active theories
*   **Senior Detective** (`2,001 - 5,000 XP`): Max 15 votes/day | Max 5 active theories
*   **Lead Detective** (`5,001 - 9,999 XP`): Max 20 votes/day | Unlimited theories
*   **Agency Director** (`10,000+ XP`): Max 20 votes/day | Unlimited theories

### Achievement Badges
*   🏆 **First Canon**: Have at least 1 theory voted into canon history.
*   📈 **Trendsetter**: Amass 50 total votes on your theories.
*   🔥 **Consistent**: Submit theories consecutively to maintain a 30-day streak.
*   🌟 **Influencer**: Amass 500 total votes on your theories.
*   🧩 **Story Weaver**: Guide the campaign by getting 10 of your theories canonized.

---

## 🏗️ Technical Architecture

Mystery Agency separates interactive graphics from business logic. It consists of a Phaser 4 client operating inside an iframe, communicating with a Hono backend server backed by Reddit's key-value Redis store.

```mermaid
flowchart TD
    subgraph Client ["Client Interface (Phaser 4 Webview)"]
        SF[splash.html - Feed Inline Widget] -->|Taps Start Investigation| EX[Request Expanded Mode]
        EX --> GM[game.html - Phaser Canvas]
        GM --> SC[Scenes: Menu, Clues, Theories, Leaderboards, Profiles, Admin]
        SC --> API[api.ts - Typed HttpClient]
    end

    subgraph Backend ["Backend Runtime (Hono Serverless)"]
        API -->|REST over Fetch| RT[Hono Router]
        RT --> R_USR["/api/profile"]
        RT --> R_THE["/api/theories"]
        RT --> R_ADM["/api/admin"]
        
        R_USR --> SVC_XP[XP & Badge Engine]
        R_THE --> SVC_PH[Phase Scheduler - Lazy Cron]
        R_ADM --> SVC_PH
        
        SVC_XP --> REDIS[(Devvit-Managed Redis)]
        SVC_PH --> REDIS
    end

    subgraph Reddit ["Reddit Devvit Platform Integration"]
        REDIS --> DEV[Devvit Runtime Context]
        DEV -->|Validate Mod / Fetch User| R_API[Reddit REST APIs]
    end
```

### Lazy Cron Scheduling
Because serverless container runtimes do not support active background processes, Mystery Agency implements **lazy cron execution**. Every API read request initiates a phase-evaluation step (`resolvePhase`). If the current time exceeds the stored `ends_at` timestamp, the backend transparently triggers phase transitions, awards canon, writes changes to Redis, and advances the active chapter before returning the refreshed response.

---

## 📂 Project Structure

```
mystery-agency/
├── .github/                        # GitHub configuration files
├── .vscode/                        # Recommended editor settings
├── public/                         # Static assets
│   └── snoo.png                    # App profile/splash icon
├── src/
│   ├── client/                     # Phaser Frontend
│   │   ├── components/
│   │   │   └── UIComponents.ts     # Canvas UI widgets (buttons, cards, badges, toast, scroll lists)
│   │   ├── scenes/                 # Game Screens
│   │   │   ├── Boot.ts             # System bootloader
│   │   │   ├── Preloader.ts        # Resource assets preloader
│   │   │   ├── MainMenu.ts         # Navigation Hub & Live Status banner
│   │   │   ├── EvidenceScene.ts    # Clue review board
│   │   │   ├── TheoryScene.ts      # Theory composition board
│   │   │   ├── TheoryListScene.ts  # Voting list & details
│   │   │   ├── CanonResultScene.ts # Winning theory showcase
│   │   │   ├── LeaderboardScene.ts # Global rankings (XP, Canon, Votes)
│   │   │   ├── ProfileScene.ts     # Player stats & badge display
│   │   │   ├── SettingsScene.ts    # Preferences & options
│   │   │   └── AdminScene.ts       # Moderator control room
│   │   ├── api.ts                  # Typed client-side API handler
│   │   ├── phase.ts                # Phase formatting & toast utilities
│   │   ├── game.ts                 # Fullscreen Phaser canvas setup
│   │   ├── game.html               # Fullscreen game document
│   │   ├── splash.ts               # Inline feed widget controller
│   │   └── splash.html             # Reddit feed inline widget view
│   ├── server/                     # Hono Backend
│   │   ├── routes/                 # Endpoint controller layers
│   │   │   ├── api.ts              # Core profile, logins, leaderboards, and admin overrides
│   │   │   ├── theories.ts         # Submissions, voting, and manual canon markers
│   │   │   ├── menu.ts             # Reddit subreddit moderator context menus
│   │   │   └── triggers.ts         # Devvit platform installation hooks
│   │   ├── services/               # Core business logic handlers
│   │   │   ├── auth.ts             # Devvit session validation & mod checking
│   │   │   ├── phase.ts            # Phase advancement & lazy cron resolution
│   │   │   ├── post.ts             # Automated custom post generation
│   │   │   ├── redis.ts            # High-level Redis query wrapper
│   │   │   ├── story-init.ts       # Initial story campaign seed configuration
│   │   │   └── xp.ts               # XP calculations, streaks, and badge awards
│   │   └── index.ts                # Server entry point and composition
│   └── shared/                     # Cross-layer types and constants
│       ├── constants.ts            # Milestones, badge data, keys, and values
│       └── types.ts                # Types for User, Chapter, Clue, and Theories
├── tools/                          # TSC build compiler profiles
├── devvit.json                     # App entrypoints, triggers, menus, and dev settings
├── package.json                    # Dependencies and package configuration
├── tsconfig.json                   # Base TypeScript compiler settings
└── vite.config.ts                  # Client compilation bundler settings
```

---

## ⚙️ Tech Stack

*   **Platform**: [Reddit Devvit v0.13.7](https://developers.reddit.com/) (Developer Platform)
*   **Game Engine**: [Phaser v4.2.0](https://phaser.io/)
*   **Language**: [TypeScript v6.0.3](https://www.typescriptlang.org/)
*   **Backend Server**: [Hono v4.12.28](https://hono.dev/)
*   **Runtime Host**: Node.js Serverless (>= v22.2.0 required)
*   **Database**: Reddit-managed Redis (String, Hash, Sorted Set support)
*   **Vite**: [Vite v8.1.3](https://vite.dev/) (Asset Bundler)

---

## 🗄️ Database Architecture (Redis Keys)

Because Reddit's Devvit Redis runtime client does not support Set commands (such as `SADD` or `SISMEMBER`), all listings and memberships are modeled as **Sorted Sets** scored by epoch timestamp, or **Hashes**.

```
  ┌─────────────────────────────────────────────────────────────┐
  │                        REDIS SCHEMA                         │
  ├───────────────────┬───────────────────┬─────────────────────┤
  │ Key Pattern       │ Data Type         │ Description         │
  ├───────────────────┼───────────────────┼─────────────────────┤
  │ user:{id}         │ Hash              │ User stats & profile│
  │ chapter:{id}      │ Hash              │ Chapter details     │
  │ theory:{id}       │ Hash              │ Theory text & tags  │
  │ theories:chap:{id}│ Sorted Set        │ Theories in chapter │
  │ chap:{id}:authors │ Hash              │ Author submit logs  │
  │ votes:theory:{id} │ Sorted Set        │ Votes per theory    │
  │ leaderboard:xp    │ Sorted Set        │ Global XP ranks     │
  │ leaderboard:canon │ Sorted Set        │ Global canon ranks  │
  │ leaderboard:votes │ Sorted Set        │ Global votes received│
  └───────────────────┴───────────────────┴─────────────────────┘
```

### Key Reference Map

#### User & Stats
*   **`user:<userId>`** *(Hash)*: Holds player profiles.
    *   `username` (string): Reddit username.
    *   `xp` (integer): Total accumulated experience points.
    *   `rank` (string): Calculated detective rank.
    *   `theories_submitted` (integer): Count of total theories.
    *   `theories_canonized` (integer): Count of theories voted into canon.
    *   `votes_cast_today` (integer): Tracked daily votes.
    *   `last_vote_date` (string): Calendar date (`YYYY-MM-DD`) of last vote.
    *   `submission_streak` (integer): Submission streak counter.
    *   `badges` (JSON array): List of unlocked badge titles.
    *   `last_login_date` (string): Calendar date (`YYYY-MM-DD`) of last login claim.
    *   `votes_reset_date` (string): Calendar date (`YYYY-MM-DD`) when daily vote limits reset.

#### Campaign Data
*   **`chapter:<chapterId>`** *(Hash)*: Chapter parameters.
    *   `title` (string), `content` (string)
    *   `clues` (JSON array of `Clue` objects)
    *   `canon_theory` (string | null): Text of the winning theory.
    *   `theory_type` (string): Target question type.
*   **`story:current_chapter`** *(String)*: ID of the active chapter.
*   **`theories:canon`** *(Sorted Set)*: Canonized theory IDs scored by canonization timestamp.

#### Theories & Votes
*   **`theory:<theoryId>`** *(Hash)*: Individual theory metadata.
    *   `author_id` (string), `author_username` (string), `chapter_id` (string)
    *   `content` (string), `theory_type` (string)
    *   `evidence_tags` (JSON array of clue IDs)
    *   `votes` (integer): Upvote count.
    *   `is_canon` ("true" | "false"): Canon flag.
    *   `created_at` (integer): Submission timestamp.
*   **`theories:chapter:<chapterId>`** *(Sorted Set)*: Map of theory IDs to submission timestamps.
*   **`chapter:<chapterId>:authors`** *(Hash)*: Map of `userId` ➡️ `theoryId` to enforce submission limits.
*   **`votes:theory:<theoryId>`** *(Sorted Set)*: Voter user IDs scored by voting timestamps to prevent duplicate voting.

#### System Leaderboards
*   **`leaderboard:xp`** *(Sorted Set)*: User IDs scored by total XP.
*   **`leaderboard:canon_rate`** *(Sorted Set)*: User IDs scored by theories voted into canon.
*   **`leaderboard:votes_received`** *(Sorted Set)*: User IDs scored by total votes received on their theories.

#### Timing & Scheduling
*   **`voting:phase`** *(String)*: Active phase name (`submission`, `voting`, or `closed`).
*   **`voting:ends_at`** *(String)*: Epoch timestamp when the active phase expires.
*   **`voting:started_at`** *(String)*: Epoch timestamp when the active phase began.
*   **`voting:auto`** *(String)*: Flag (`true` or `false`) indicating if automatic progression is enabled.
*   **`voting:chapter`** *(String)*: The chapter ID tied to the active timer, preventing race conditions.

---

## 🔒 Security & Fair Play Guards

*   **Verified Identity (Server-side)**: Player identity is derived entirely from the Devvit context (`context.userId`). No client-supplied headers or parameters are accepted, preventing identity spoofing.
*   **Server-Gate Authorization**: Subreddit moderator permissions are checked on the server using `reddit.getCurrentUser().getModPermissionsForSubreddit(subredditName)`. All admin controls are validated server-side.
*   **Duplicate Vote Mitigation**: Votes are stored in a Sorted Set mapped by theory ID. Attempting to vote again returns a `400 Bad Request` error.
*   **Self-Voting Block**: The voting endpoint rejects actions where the theory author matches the voter's user ID.
*   **Validation of Clues**: When theories are submitted, the backend verifies that all tagged clue IDs exist within the active chapter.
*   **Enforced Submission Limits**: The `chapter:<chapterId>:authors` hash enforces a one-theory-per-chapter rule per account.

---

## 🔌 API Reference

All requests must be prefixed with `/api`. Since identity is derived from the Devvit context, client-side requests do not pass user IDs.

### Player Endpoints

#### 1. Fetch Profile
*   **Route**: `GET /api/profile`
*   **Access**: Authenticated Player
*   **Description**: Retrieves the player's profile stats. Automatically registers new users and processes daily login bonuses.
*   **Response**: `200 OK`
    ```json
    {
      "user": {
        "username": "DetectiveSnoo",
        "xp": 120,
        "rank": "Investigator",
        "theories_submitted": 2,
        "theories_canonized": 0,
        "votes_cast_today": 0,
        "last_vote_date": "2026-07-16",
        "submission_streak": 2,
        "badges": ["First Submission"],
        "last_login_date": "2026-07-16",
        "votes_reset_date": "2026-07-16"
      }
    }
    ```

#### 2. Claim Daily Login
*   **Route**: `POST /api/daily-login`
*   **Access**: Authenticated Player
*   **Description**: Claims the daily login bonus.
*   **Response**: `200 OK`
    ```json
    {
      "xp_gained": 5,
      "already_claimed": false
    }
    ```

#### 3. Get Current Chapter
*   **Route**: `GET /api/chapter`
*   **Access**: Authenticated Player
*   **Description**: Retrieves the current chapter's content and clues.
*   **Response**: `200 OK`
    ```json
    {
      "chapter": {
        "id": "chapter1",
        "title": "The Midnight Heist",
        "content": "The Aurelia Diamond vanished...",
        "clues": [
          { "id": "clue1", "description": "Camera 3 catches a figure...", "type": "evidence" }
        ],
        "canon_theory": null,
        "theory_type": "suspect",
        "created_at": 1721116800000
      }
    }
    ```

#### 4. Get Theories
*   **Route**: `GET /api/theories`
*   **Access**: Authenticated Player
*   **Description**: Returns all theories submitted for the current chapter, sorted by votes.
*   **Response**: `200 OK`
    ```json
    {
      "chapter": { "id": "chapter1", "title": "The Midnight Heist" },
      "theories": [
        {
          "id": "theory_12345",
          "author_id": "user_abc",
          "author_username": "DetectiveSnoo",
          "chapter_id": "chapter1",
          "content": "The curator disabled the alarm using a clone card...",
          "theory_type": "suspect",
          "evidence_tags": ["clue1", "clue2"],
          "votes": 12,
          "is_canon": false,
          "created_at": 1721118900000
        }
      ],
      "voting_phase": {
        "active": true,
        "phase": "voting",
        "ends_at": 1721160000000,
        "started_at": 1721116800000,
        "auto": true,
        "remaining_ms": 43200000,
        "next_phase": "submission",
        "chapter_id": "chapter1"
      },
      "user_submitted": true
    }
    ```

#### 5. Submit Theory
*   **Route**: `POST /api/theories`
*   **Access**: Authenticated Player
*   **Description**: Submits a theory for the current chapter.
*   **Request Body**:
    ```json
    {
      "content": "The curator disabled the alarm using a clone card...",
      "theory_type": "suspect",
      "evidence_tags": ["clue1", "clue2"]
    }
    ```
*   **Response**: `200 OK`
    ```json
    {
      "theory": { "id": "theory_12345", "content": "..." },
      "xp_gained": 10
    }
    ```

#### 6. Vote for Theory
*   **Route**: `POST /api/theories/:theoryId/vote`
*   **Access**: Authenticated Player
*   **Description**: Casts a vote for a theory during the voting phase.
*   **Response**: `200 OK`
    ```json
    {
      "theory": { "id": "theory_12345", "votes": 13 },
      "xp_gained": 2
    }
    ```

#### 7. Fetch Leaderboard
*   **Route**: `GET /api/leaderboard?type=xp|canon_rate|votes_received`
*   **Access**: Authenticated Player
*   **Description**: Returns top 10 rankings.
*   **Response**: `200 OK`
    ```json
    {
      "leaderboard": [
        { "username": "DetectiveSnoo", "xp": 120, "rank": "Investigator", "theories_canonized": 0, "total_votes": 2, "score": 120 }
      ],
      "type": "xp"
    }
    ```

---

### Moderator Admin Endpoints

#### 1. Fetch Admin Status
*   **Route**: `GET /api/admin/status`
*   **Access**: Authenticated Player
*   **Description**: Checks moderator status and returns status information for the admin panel.
*   **Response**: `200 OK`
    ```json
    {
      "userId": "user_abc",
      "username": "ModeratorSnoo",
      "subreddit": "mystery_agency_dev",
      "isModerator": true,
      "adminAccess": true,
      "phase": "submission",
      "chapterId": "chapter1",
      "voting_phase": { "phase": "submission", "auto": true },
      "chapterCount": 10
    }
    ```

#### 2. Set Phase Manually
*   **Route**: `POST /api/voting-phase`
*   **Access**: Subreddit Moderator
*   **Request Body**: `{ "phase": "submission" | "voting" | "closed" }`
*   **Response**: `200 OK`
    ```json
    {
      "message": "Voting phase updated",
      "phase": "voting"
    }
    ```

#### 3. Toggle Automation
*   **Route**: `POST /api/phase/auto`
*   **Access**: Subreddit Moderator
*   **Request Body**: `{ "auto": boolean }`
*   **Response**: `200 OK`
    ```json
    {
      "message": "Automatic progression paused"
    }
    ```

#### 4. Force Phase Transition
*   **Route**: `POST /api/phase/skip`
*   **Access**: Subreddit Moderator
*   **Description**: Immediately transitions to the next phase, skipping active timers.
*   **Response**: `200 OK`

#### 5. Set Chapter Manually
*   **Route**: `POST /api/set-chapter`
*   **Access**: Subreddit Moderator
*   **Request Body**: `{ "chapterId": "chapter1" }`
*   **Response**: `200 OK`

#### 6. Reset Game
*   **Route**: `POST /api/admin/reset`
*   **Access**: Subreddit Moderator
*   **Description**: Resets the campaign, clearing all submissions and canon.
*   **Response**: `200 OK`

---

## 🚀 Installation & Local Development

### Prerequisites
*   **Node.js**: Version `>= 22.2.0`
*   **Reddit Account**: Access to the [Reddit Developer Portal](https://developers.reddit.com/)
*   **Subreddit**: Moderator permissions on a test subreddit

### Setup Guide

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/your-username/mystery-agency.git
    cd mystery-agency
    ```

2.  **Install Dependencies**:
    ```bash
    npm install
    ```

3.  **Authenticate Devvit CLI**:
    ```bash
    npm run login
    ```
    *Follow the browser prompts to authorize your Reddit developer account.*

4.  **Configure Subreddit**:
    Open `devvit.json` and update the test subreddit field:
    ```json
    "dev": {
      "subreddit": "your_test_subreddit_name"
    }
    ```

5.  **Run Development Server**:
    ```bash
    npm run dev
    ```
    *This command compiles your code, watches for changes, and runs the application in playtest mode on your specified subreddit.*

---

### Useful Commands

*   `npm run dev` — Watch files and run `devvit playtest` on your subreddit.
*   `npm run type-check` — Runs TypeScript compile checks using project references.
*   `npm run lint` — Analyzes files using ESLint.
*   `npm run build` — Compiles and builds the production client and server bundles.
*   `npm run prettier` — Re-formats your code.

---

## 🚢 Deployment Guide

1.  **Build and Validate Project**:
    Ensure the application compiles without errors:
    ```bash
    npm run type-check
    npm run lint
    npm run build
    ```

2.  **Upload to Devvit**:
    Upload the app bundle to your Reddit developer account:
    ```bash
    npm run deploy
    ```
    *This runs compile checks, lints files, and uploads the project using `devvit upload`.*

3.  **Publish to Production**:
    Deploy the application to the App Directory:
    ```bash
    npm run launch
    ```
    *This publishes the application for Reddit review and listing.*

4.  **Install App on Subreddit**:
    Go to the Reddit developer console and install the app on your target subreddit.

---

## 🛠️ Moderator Admin Guide

Subreddit moderators can manage campaigns directly within the game interface.

```
       [ 🛠️ ADMIN PANEL ]
┌──────────────────────────────────────┐
│ Chapter: Ch. 1   Phase: Submission   │
│ Timer: 11h 45m   Automation: Active  │
├──────────────────────────────────────┤
│  [Open Submissions]   [Open Voting]  │
│  [Close Voting]       [Skip Phase]   │
│  [Pause Auto]         [Resume Auto]  │
│  [Advance Chapter]    [Reset Game]   │
└──────────────────────────────────────┘
```

*   **Skip Phase**: Skip the current timer and advance immediately.
*   **Pause/Resume Automation**: Pause the lazy cron timer to keep a chapter open for extended periods.
*   **Reset Campaign**: Resets the game to Chapter 1, clears all user theories, and resets the story.

---

## 🗺️ Roadmap

```
Phase 1: Foundation 🏁 ➡️ Phase 2: Engagement 📢 ➡️ Phase 3: Polish 🎨 ➡️ Phase 4: Expansion 🗺️
(Core Loop, Phaser UI)    (Feed Alerts, Threads)    (Audio, Animations)       (Custom Campaigns)
```

*   **Phase 1: Core Mechanics (Completed)**
    *   Phaser canvas UI with navigation controls.
    *   Hono REST API backed by Devvit Redis.
    *   Lazy cron phase timers and moderator override panels.
*   **Phase 2: Subreddit Integration (In Progress)**
    *   Automatic submission notifications sent directly to the subreddit.
    *   Automated text posts showcasing winning canon theories.
*   **Phase 3: Visual & Audio Polish (Planned)**
    *   Animated transition effects and clues board layout updates.
    *   Support for atmospheric music tracks.
*   **Phase 4: Customizable Campaigns (Planned)**
    *   Allow moderators to upload custom chapters, clues, and story settings.
    *   Support for multiple concurrent mystery cases.

---

## 🤝 Contributing

We welcome contributions to Mystery Agency! Please review our guidelines before submitting a pull request:

1.  **Fork the Repository** and create a feature branch off of `main`.
2.  **Verify Types and Code Style**:
    ```bash
    npm run type-check
    npm run lint
    npm run prettier
    ```
3.  **Submit a Pull Request** describing your changes and testing process.

---

## 📜 License

This project is licensed under the **BSD 3-Clause License**. See the [LICENSE](LICENSE) file for details.

---

*Built with ❤️ for the Reddit Devvit developer community.*
#   M y s t e r y - A g e n c y  
 