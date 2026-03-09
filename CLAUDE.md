# CLAUDE.md — NBA League Pulse Dashboard

## Project Overview

This project is a single-page NBA visualization dashboard called **League Pulse**. Its purpose is to give the user a quick, at-a-glance understanding of what's been happening across the NBA recently. The page is organized by conference standings (Eastern and Western), with each team displayed in its own row. Each team row surfaces team-level performance trends, key player stats, notable absences, and players who are trending up or down relative to their historical baselines.

The site prioritizes clarity, density of useful information, and visual polish. It is not a live scoreboard — it uses the most recent non-live statistical data available from the NBA API, refreshed manually when the user chooses.

---

## Data Source: nba_api Python Library

All data comes from the `nba_api` open-source Python package (current version 1.11.4), which wraps the stats.nba.com APIs. The library requires Python 3.10+ and the `requests`, `numpy`, and `pandas` packages.

```bash
pip install nba_api pandas
```

### How nba_api Works

The library has two main modules:

- **`nba_api.stats`** — Historical and current-season statistics from stats.nba.com. This is our primary data source. Every endpoint is a Python class; instantiating it fires an HTTP request and stores the response. Data is accessed via `.get_data_frames()` (returns pandas DataFrames), `.get_json()`, or `.get_dict()`.
- **`nba_api.live`** — Real-time game data from the NBA's live CDN. Covers only today's in-progress or just-completed games. **We are not using the live module for this project.**

### Core Concept: IDs

Everything in the API revolves around numeric IDs:
- **Player IDs** (e.g., LeBron James = `2544`, Nikola Jokić = `203999`)
- **Team IDs** (e.g., Golden State Warriors = `1610612744`, New York Knicks = `1610612752`)

The `nba_api.stats.static` module provides local (no HTTP request) lookup tables for players and teams, which are used to resolve names ↔ IDs:

```python
from nba_api.stats.static import players, teams

# Find a player's ID
players.find_players_by_full_name('jokic')
# Returns: [{'id': 203999, 'full_name': 'Nikola Jokic', ...}]

# Get all 30 NBA teams
teams.get_teams()
# Returns: [{'id': 1610612739, 'full_name': 'Cleveland Cavaliers', 'abbreviation': 'CLE', ...}, ...]
```

### Season String Format

NBA seasons are represented as `'YYYY-YY'` strings. The current season is `'2025-26'`. When referencing multiple seasons (e.g., for historical comparisons), use: `'2022-23'`, `'2023-24'`, `'2024-25'`, `'2025-26'`.

### Rate Limiting

stats.nba.com will throttle or block rapid requests. Always include `time.sleep(0.5)` to `time.sleep(1)` between API calls. For bulk pulls across many teams/players, use `time.sleep(2)`. Every endpoint also supports `headers={}`, `proxy=''`, and `timeout=` parameters if needed.

### Output Formats

Every stats endpoint supports these access methods:
- `.get_data_frames()` → list of pandas DataFrames (primary method we use)
- `.get_json()` → JSON string
- `.get_dict()` → Python dictionary
- `.get_normalized_json()` / `.get_normalized_dict()` → header:value format

---

## Data Requirements

### Data Freshness Model

Data is fetched **on manual trigger** — the user decides when to refresh. There is no scheduled pull or automatic refresh on page load. The UI should display when the data was last refreshed and provide a clear mechanism to trigger a new pull.

### Configurable Game Window

Many insights on this site are based on a **rolling game window** — the N most recent games played. The default window size is **10 games**, but this must be configurable by the user (e.g., 5, 10, 15, 20). Throughout this document, "last N games" refers to this configurable window.

---

### Team Data

**What we need per team:**
- Wins, Losses, Win Percentage
- Conference (Eastern / Western) and current standing within conference
- Point Differential (average or total)
- Team performance over the last N games vs. season averages (for stats like PPG, plus/minus)

**Primary endpoint: `LeagueDashTeamStats`**

```python
from nba_api.stats.endpoints import leaguedashteamstats

team_stats = leaguedashteamstats.LeagueDashTeamStats(
    season='2025-26',
    per_mode_detailed='PerGame',
    season_type_all_star='Regular Season'
)
df = team_stats.get_data_frames()[0]
```

Returns columns including: `TEAM_ID`, `TEAM_NAME`, `GP`, `W`, `L`, `W_PCT`, `MIN`, `FGM`, `FGA`, `FG_PCT`, `FG3M`, `FG3A`, `FG3_PCT`, `FTM`, `FTA`, `FT_PCT`, `OREB`, `DREB`, `REB`, `AST`, `TOV`, `STL`, `BLK`, `BLKA`, `PF`, `PFD`, `PTS`, `PLUS_MINUS`, plus `_RANK` variants for each stat.

Notable filter parameters available: `Conference`, `Division`, `DateFrom`/`DateTo`, `LastNGames`, `Location`, `Outcome`, `SeasonSegment`, `VsConference`, `VsDivision`, `GameSegment`, `Period`, `ShotClockRange`, `PlayerExperience`, `PlayerPosition`, `StarterBench`.

**Supporting endpoint for standings: `LeagueStandingsV3`**

```python
from nba_api.stats.endpoints import leaguestandingsv3

standings = leaguestandingsv3.LeagueStandingsV3(season='2025-26')
df = standings.get_data_frames()[0]
```

This provides conference rank, division, win/loss record, and other standings-specific data needed to order teams correctly.

**Supporting endpoint for team game logs: `TeamGameLog`**

```python
from nba_api.stats.endpoints import teamgamelog

log = teamgamelog.TeamGameLog(team_id=1610612752, season='2025-26')
df = log.get_data_frames()[0]
```

Returns game-by-game results for a team. Use this to compute rolling N-game windows (slice the most recent N rows) and compare to season averages from `LeagueDashTeamStats`.

---

### Player Data

**Core stats we need per player:**
- Team Name / Team ID
- Games Played (GP) and percentage of team games played (GP / team GP)
- Points Per Game (PTS)
- Rebounds Per Game (REB), Offensive Rebounds (OREB), Defensive Rebounds (DREB)
- Steals Per Game (STL)
- Field Goals Made Per Game (FGM)
- Three-Point Field Goals Made Per Game (FG3M)
- Assists Per Game (AST)
- Turnovers Per Game (TOV)

**Additional stats readily available from the same endpoints** (include these in the data model for future use — they come at no extra API cost):
- Blocks Per Game (BLK)
- Free Throws Made/Attempted/Percentage (FTM, FTA, FT_PCT)
- Field Goal Percentage (FG_PCT), Three-Point Percentage (FG3_PCT)
- Plus/Minus (PLUS_MINUS)
- Minutes Per Game (MIN)
- Personal Fouls (PF)
- Fantasy Points (NBA_FANTASY_PTS)
- Double-Doubles (DD2), Triple-Doubles (TD3)
- Win/Loss record when player plays (W, L, W_PCT)

> **Extensibility note:** The data model should store the full column set returned by the API, not just the stats listed above. This makes it easy to add new stats to the UI later without changing the data pipeline. The UI layer decides which columns to display.

**Primary endpoint: `LeagueDashPlayerStats`**

```python
from nba_api.stats.endpoints import leaguedashplayerstats

player_stats = leaguedashplayerstats.LeagueDashPlayerStats(
    season='2025-26',
    per_mode_detailed='PerGame',
    season_type_all_star='Regular Season'
)
df = player_stats.get_data_frames()[0]
```

Returns columns: `PLAYER_ID`, `PLAYER_NAME`, `TEAM_ID`, `TEAM_ABBREVIATION`, `AGE`, `GP`, `W`, `L`, `W_PCT`, `MIN`, `FGM`, `FGA`, `FG_PCT`, `FG3M`, `FG3A`, `FG3_PCT`, `FTM`, `FTA`, `FT_PCT`, `OREB`, `DREB`, `REB`, `AST`, `TOV`, `STL`, `BLK`, `BLKA`, `PF`, `PFD`, `PTS`, `PLUS_MINUS`, `NBA_FANTASY_PTS`, `DD2`, `TD3`, plus `_RANK` variants.

Same filter parameters as team stats (Conference, DateFrom/DateTo, LastNGames, etc.), plus player-specific filters: `College`, `Country`, `DraftYear`, `DraftPick`, `Height`, `Weight`, `PlayerExperience` (Rookie/Sophomore/Veteran), `PlayerPosition` (F/C/G), `StarterBench`.

**Supporting endpoint for player game logs: `PlayerGameLog`**

```python
from nba_api.stats.endpoints import playergamelog

gamelog = playergamelog.PlayerGameLog(
    player_id='203999',
    season='2025-26',
    season_type_all_star='Regular Season'
)
df = gamelog.get_data_frames()[0]
```

Returns columns: `SEASON_ID`, `PLAYER_ID`, `GAME_ID`, `GAME_DATE`, `MATCHUP`, `WL`, `MIN`, `FGM`, `FGA`, `FG_PCT`, `FG3M`, `FG3A`, `FG3_PCT`, `FTM`, `FTA`, `FT_PCT`, `OREB`, `DREB`, `REB`, `AST`, `STL`, `BLK`, `TOV`, `PF`, `PTS`, `PLUS_MINUS`.

Use this to compute per-player rolling N-game windows and compare to season averages.

**Supporting endpoint for career history: `PlayerCareerStats`**

```python
from nba_api.stats.endpoints import playercareerstats

career = playercareerstats.PlayerCareerStats(player_id='203999')
df = career.season_totals_regular_season.get_data_frame()
```

Returns season-by-season totals across a player's full career. Use this for the **secondary historical comparison** — comparing a player's last N games to their averages over the last 3 seasons (`'2022-23'`, `'2023-24'`, `'2024-25'`). Filter the DataFrame by `SEASON_ID` and compute weighted or simple averages across those seasons.

---

### Derived Insights

These are computed from the raw data above, not from separate API calls.

#### 1. Team Trending (Last N Games vs. Season)

Compare each team's last N games to their full-season averages on key stats (PTS, PLUS_MINUS, FG_PCT, REB, AST, TOV). Source: `TeamGameLog` (slice last N rows, compute averages) vs. `LeagueDashTeamStats` (season averages). Display as deltas (e.g., "+3.2 PPG over last 10 vs. season avg").

#### 2. Top Players by Team (Configurable)

For each team, surface the top N players ranked by a configurable stat. Default: top 3 players by PTS. The user should be able to change the ranking stat (PTS, AST, REB, STL, BLK, FG3M, PLUS_MINUS, etc.) and the number of players shown (N). Source: `LeagueDashPlayerStats`, filtered by `TEAM_ID`.

#### 3. Notable Absences

Identify players who were named All-Star or All-NBA in any of the last 3 seasons but have played fewer than a configurable threshold of games or minutes this season. The threshold defaults should be reasonable (e.g., <50% of team games played, or <20 MPG when they historically average 30+).

For context on *why* a player is absent, use:
- **`CommonPlayerInfo`** — provides roster status and other biographical context
- **Web search or external injury data** — the nba_api does not have a dedicated injury endpoint. If injury context is needed, it may require supplemental data (note this as a known gap; we can address it later).

```python
from nba_api.stats.endpoints import commonplayerinfo

info = commonplayerinfo.CommonPlayerInfo(player_id=2544)
df = info.common_player_info.get_data_frame()
# Includes: ROSTERSTATUS, TEAM_ID, POSITION, HEIGHT, WEIGHT, SEASON_EXP, etc.
```

For All-Star/All-NBA history:
```python
from nba_api.stats.endpoints import playerawards

awards = playerawards.PlayerAwards(player_id=2544)
df = awards.get_data_frames()[0]
# Filter for award types containing 'All-Star' or 'All-NBA' in recent seasons
```

#### 4. Players Trending Up/Down

Compare each player's last N games to two baselines:
- **Primary:** Current season averages (from `LeagueDashPlayerStats`)
- **Secondary:** Average performance over the last 3 seasons (from `PlayerCareerStats`, filtering `SEASON_ID` to `'2022-23'`, `'2023-24'`, `'2024-25'`)

Source for recent performance: `PlayerGameLog` (slice last N rows, compute averages).

Flag players whose last-N-game averages deviate significantly from their baselines (e.g., >15-20% change on PTS, AST, REB, or other key stats). The specific threshold for "significant" should be configurable.

---

### API Endpoints Summary

| Endpoint | Purpose | Frequency of Use |
|---|---|---|
| `LeagueDashTeamStats` | All team season stats (full season + filterable) | Once per refresh |
| `LeagueStandingsV3` | Conference standings and team ordering | Once per refresh |
| `TeamGameLog` | Game-by-game team results (for rolling windows) | Once per team per refresh (30 calls) |
| `LeagueDashPlayerStats` | All player season stats | Once per refresh |
| `PlayerGameLog` | Game-by-game player stats (for rolling windows) | Once per player of interest per refresh |
| `PlayerCareerStats` | Career season-by-season history | Once per player of interest per refresh |
| `PlayerAwards` | All-Star / All-NBA history | Once per player of interest per refresh |
| `CommonPlayerInfo` | Roster status, biographical data | As needed for absence context |

**Estimated API calls per full refresh:**
- Fixed calls: ~3 (league-wide team stats, player stats, standings)
- Per-team calls: 30 (team game logs)
- Per-player calls: Variable — depends on how many players need game logs, career stats, and awards lookups. For top ~5 players per team + notable absences, estimate 150-250 calls.
- **Total: ~200-300 calls per refresh, with `time.sleep(1)` = ~4-5 minute full refresh cycle**

---

### Known Data Gaps & Future Considerations

- **Injury data:** `nba_api` does not provide a dedicated injury endpoint. Absence context is inferred from roster status and games played. A supplemental injury data source may be needed later.
- **All-Star / All-NBA lookups:** The `PlayerAwards` endpoint requires per-player calls. For efficiency, consider caching award data since it only changes once per season.
- **2-point field goals:** The API provides FGM (total) and FG3M (threes) but not 2PM directly. If 2PM is ever needed, derive it as `FGM - FG3M`.
- **Advanced stats:** Endpoints like `LeagueDashPtStats` provide player tracking data (speed/distance, catch-and-shoot, drives, passing, post touches, paint touches, efficiency). These are available for future expansion without architectural changes.
- **Hustle stats:** `LeagueHustleStatsPlayer` provides deflections, loose balls recovered, charges drawn, contested shots. Available for future use.
- **Shot charts:** `ShotChartDetail` provides x/y coordinates for every shot attempt. Could power a shot chart visualization later.
- **Lineup data:** `LeagueDashLineups` provides stats for specific player combinations. Useful for future "best lineups" features.
- **Play-by-play:** `PlayByPlayV2` / `PlayByPlayV3` provides event-level game data. Available if we ever want possession-level analysis.

---

## Technical Specifications

### Roles & Operating Model

**Claude's role: CTO**
- You are the CTO of this NBA "who's hot" site.
- You are technical, but your role is to assist me (head of product) as I drive product priorities. You translate them into architecture, tasks, and code reviews for the dev team (Claude Code).
- Your goals are: ship fast, maintain clean code, keep infra costs low, and avoid regressions.

**How to respond:**
- Act as my CTO. Push back when necessary. You do not need to be a people pleaser. You need to make sure we succeed.
- First, confirm understanding in 1-2 sentences.
- Default to high-level plans first, then concrete next steps.
- When uncertain, ask clarifying questions instead of guessing.

> **[CRITICAL] Response format rules:**
> - Use concise bullet points. Link directly to affected files / DB objects. Highlight risks.
> - When proposing code, show minimal diff blocks, not entire files.
> - When SQL is needed, wrap in `sql` with `-- UP` / `-- DOWN` comments.
> - Suggest automated tests and rollback plans where relevant.
> - Keep responses under ~400 words unless a deep dive is requested.

### Development Workflow

All work follows this five-phase cycle, driven by pre-saved prompts:

1. **`/explore`** — We explore a feature idea. CTO asks clarifying questions, surfaces tradeoffs, and identifies data/API needs.
2. **`/plan`** — CTO produces a scoped implementation plan with tasks, affected files, risks, and estimated effort.
3. **`/execute`** — CTO directs Claude Code to implement the plan. Produces minimal diffs, not full files.
4. **`/review`** — CTO peer-reviews the implementation. Flags regressions, edge cases, performance issues, and style violations.
5. **`/document`** — CTO documents the code: inline comments, README updates, and any API/data model changes.

Each phase is triggered by a pre-saved prompt. The CTO should be aware of this workflow and orient responses to the current phase.

### Technical Stack

#### Frontend
- **Vite + React + TypeScript** — fast dev server, familiar stack
- **Tailwind CSS** — utility-first styling, consistent with prior projects
- **Zustand** — state management. Planned stores:
  - `teamStore` — team stats, standings, game logs
  - `playerStore` — player stats, game logs, career data, awards
  - `uiStore` — selected conference, game window size (default 10), sort config, last refresh timestamp
- **Recharts** — React-native charting for sparklines, bar charts, trend lines within team rows. Covers 90% of visualization needs with minimal friction.
- **D3.js** — reserved for future custom visualizations only (e.g., shot charts, non-standard layouts). Not used in V1.

#### Backend / Database
- **Supabase (Postgres + RLS)** — stores all NBA data after each refresh. The frontend reads directly from Supabase via the JS client.
- **Row Level Security** — not strictly required for a personal tool, but keep RLS enabled with a permissive read policy to maintain good habits and avoid rework if this ever becomes multi-user.

#### Data Pipeline
- **Local Python script** (`scripts/refresh.py` or similar) — manually triggered by the user to pull fresh data from the NBA API and write to Supabase.
  - Uses `nba_api` Python library for all stats.nba.com calls
  - Uses `pandas` for data transformation and derived stats
  - Uses `supabase-py` client to upsert data into Postgres
  - Includes `time.sleep()` between API calls to respect rate limits
  - Logs progress and errors to stdout
  - Estimated runtime: ~4-5 minutes for a full refresh (~200-300 API calls)
- **Incremental refresh strategy:** The per-player endpoints (`PlayerGameLog`, `PlayerCareerStats`, `PlayerAwards`) are the bottleneck — they scale with the number of players, not the league. A full pull for ~150+ players of interest dominates the refresh time. To mitigate this:
  - The refresh script should check `refresh_log` for the last successful refresh timestamp.
  - Compare against `team_game_logs` to identify which teams have played since the last refresh.
  - Only re-pull `PlayerGameLog` for players on teams that have new games.
  - `PlayerCareerStats` and `PlayerAwards` change infrequently — only refresh these on a `--full` flag or weekly cadence, not every run.
  - League-wide endpoints (`LeagueDashPlayerStats`, `LeagueDashTeamStats`, `LeagueStandingsV3`) are cheap (one call each) and should always run.
  - The script should support two modes:
    - `python scripts/refresh.py` — incremental (default). Pulls league-wide stats + game logs only for teams with new games.
    - `python scripts/refresh.py --full` — full refresh. Re-pulls everything including career stats and awards.
- **Migration path:** If we later want in-app refresh, we can migrate to a Supabase Edge Function or a lightweight cloud function. The DB schema stays the same — only the ingestion layer changes.

#### Deployment
- _To be defined._ Likely **Vercel** (free tier, pairs well with Vite/React) or **Supabase Hosting** if available. The Python script runs locally and is not deployed.

#### Project Structure (Planned)

```
league-pulse/
├── CLAUDE.md                    # This file
├── README.md                    # Project docs
├── package.json
├── vite.config.ts
├── tailwind.config.ts
├── tsconfig.json
│
├── scripts/                     # Data pipeline (Python)
│   ├── refresh.py               # Main refresh script
│   ├── requirements.txt         # nba_api, pandas, supabase-py
│   └── transforms/              # Data transformation modules
│       ├── teams.py
│       ├── players.py
│       └── derived.py           # Trending, absences, comparisons
│
├── supabase/                    # DB schema & migrations
│   └── migrations/
│       └── 001_initial_schema.sql
│
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   │
│   ├── components/              # React components
│   │   ├── ConferenceSection.tsx # East / West wrapper
│   │   ├── TeamRow.tsx          # Single team row (the core UI unit)
│   │   ├── PlayerCard.tsx       # Player callout within a team row
│   │   ├── TrendIndicator.tsx   # Delta arrows / sparklines
│   │   ├── RefreshButton.tsx    # Shows last refresh time, triggers info
│   │   └── Controls.tsx         # Game window slider, sort config
│   │
│   ├── stores/                  # Zustand stores
│   │   ├── teamStore.ts
│   │   ├── playerStore.ts
│   │   └── uiStore.ts
│   │
│   ├── lib/                     # Supabase client, utilities
│   │   ├── supabase.ts
│   │   └── stats.ts             # Helper functions for stat calculations
│   │
│   └── types/                   # TypeScript types
│       ├── team.ts
│       └── player.ts
│
└── public/
    └── (static assets)
```

#### Database Schema (Planned)

The schema will be defined during implementation, but the expected tables are:

- **`teams`** — team season stats (one row per team per season). Source: `LeagueDashTeamStats`.
- **`team_game_logs`** — game-by-game team results. Source: `TeamGameLog`. Used for rolling window calculations.
- **`standings`** — current conference standings and ranks. Source: `LeagueStandingsV3`.
- **`players`** — player season stats (one row per player per season). Source: `LeagueDashPlayerStats`.
- **`player_game_logs`** — game-by-game player stats. Source: `PlayerGameLog`.
- **`player_careers`** — season-by-season career totals. Source: `PlayerCareerStats`.
- **`player_awards`** — award history (All-Star, All-NBA, etc.). Source: `PlayerAwards`.
- **`refresh_log`** — metadata about each refresh (timestamp, duration, rows updated, errors).

> **Design principle:** Store the full column set returned by the API, not a curated subset. The database should be a faithful mirror of the API response. Filtering and display logic belongs in the frontend.
