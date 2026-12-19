# API-Football for Home Assistant: implementation plan

Status: **draft, for review**. Researched 2026-12-19 against HA **2026.12.2** and API-Football **v3**
(docs 3.9.3).

## 1. Goal

A custom integration that follows one or more favourite football teams through
[API-Football v3](https://www.api-football.com/documentation-v3). It provides:

- the next match and the last result;
- a live score and match status while a game is on;
- the team's position in each competition's table;
- a calendar of fixtures;
- events you can automate on, such as a goal, a red card or the final whistle.

It is distributed through the Home Assistant **Marketplace**, which is what HACS became when it moved into
core in 2026.11.

## 2. Findings that shape the design

### Home Assistant (Dec 2026)

| Topic | What it means for us |
|---|---|
| Core stopped accepting new integrations on 2026-12-01 | Ship as a custom integration through the Marketplace. Repo layout: `custom_components/api_football/` plus a root `hacs.json`. |
| Docs moved to `contributors.home-assistant.io` | Use it as the reference. `developers.home-assistant.io` now redirects there. |
| Config **subentries** (`ConfigSubentryFlow`) | The documented pattern for "one account, many locations". Here that is one API key, with each followed team as a subentry. |
| Custom integrations use `translations/en.json`, not `strings.json` | Write every string in full. `[%key:…%]` references aren't resolved there. |
| `brand/` folder inside the integration (since 2026.3) | `custom_components/api_football/brand/icon.png` (256×256) and `logo.png`. No PR to `home-assistant/brands` is needed. |
| `DeviceInfo` is a dataclass (2026.11); dict access deprecated (2026.12) | Construct it with keyword arguments only. |
| `UpdateFailedUnreachable` (2026.12), `UpdateFailed(retry_after=)` | Use these for clean logging when the API is unreachable and for backing off on rate limits. |
| `OptionsFlowWithReload`; an update listener combined with reload helpers is an **error** from 2026.12 | Don't register `add_update_listener`. |
| `step_id` required in `async_show_form` (enforced 2027.5) | Always pass it. |
| Python ≥ 3.14.2; test with `pytest-homeassistant` (official, version tracks HA) | Replaces `pytest-homeassistant-custom-component`. The `enable_custom_integrations` fixture is no longer needed. |
| Quality Scale has no tiers for custom integrations | We still target the **Gold** rules, plus Platinum's `inject-websession` and `strict-typing`. |

### API-Football v3

- **Auth:** `https://v3.football.api-sports.io` with the header `x-apisports-key`. RapidAPI uses a different URL,
  key and headers; it's out of scope for v1.
- **Errors arrive as HTTP 200** with a non-empty `errors` *object*. On success `errors` is an empty *array*.
  Known keys:
  - `token`: invalid key, so start reauth;
  - `requests`: daily quota used up, so wait until 00:00 UTC;
  - `rateLimit`: per-minute limit hit (may also come as HTTP 429), so wait 60 s;
  - `plan`: the feature isn't in the user's plan, so create a repair issue;
  - `access`: account suspended.
- **Quota:**
  - Calls that return errors still count against the quota. `/status` doesn't count.
  - Headers report what's left: `x-ratelimit-requests-remaining` (per day) and `X-RateLimit-Remaining` (per minute).
- **⚠️ The free plan probably can't follow the current season (to verify in M0).**
  - The pricing page lists the same endpoints on every plan (Free $0 / 100 per day, Pro $16 / 7,500,
    Ultra $26 / 75,000, Mega $36 / 150,000). It lists *endpoints* only and says nothing about *seasons*.
  - Developers' reports from 2026 show the API rejecting current-season requests on Free keys, with HTTP 200 and
    `errors.plan: "Free plans do not have access to this season, try from 2022 to 2024."`. Similar reports say
    `next` is blocked (`"Free plans do not have access to the Next parameter."`) and that `date=` only allows about
    ±1 day.
  - Even if seasons were open, 100 requests/day and 10/min is tight: polling a live match every 60 s uses about
    120 calls. On Free we'd poll every 3–5 min while live and refresh fixtures and standings daily.
  - We read the plan from `/status`. Then we probe once: on `errors.plan` we raise a clear repair issue rather than
    failing silently.
- **Useful endpoints:**
  - `/leagues?team=X&current=true`: every competition the team plays this season, with `coverage` flags.
  - `/fixtures?team=X&season=S`: the full season across all competitions in one call. We work out next and last ourselves, so we don't need `next`/`last`.
  - `/fixtures?id=F`: also returns **events, lineups and statistics**, so one call per minute drives everything during a live match.
  - `/standings?team=X&season=S`: only the team's row, one item per league. `standings` is an array of arrays to allow for groups.
  - `/teams?search=…` for the setup flow; `/status` for plan and quota.
- **Season** is the year the season starts. Read it from `seasons[].current`; don't compute it from the calendar,
  because some leagues run on the calendar year.
- **Statuses:**

  | Group | Codes |
  |---|---|
  | Scheduled | `TBD` `NS` |
  | Live | `1H` `HT` `2H` `ET` `BT` `P` `SUSP` `INT` `LIVE` |
  | Finished | `FT` `AET` `PEN` |
  | Other | `PST` `CANC` `ABD` `AWD` `WO` |

  `NS` can persist for up to 48 h after kickoff in competitions that publish only final results, so "NS after kickoff" must not be read as "live".
- **No maintained async Python client exists.** We write our own small aiohttp client.
- **Logos** come from `media.api-sports.io`. They don't count against the quota and aren't owned by API-Sports.
  Use them only as `entity_picture` URLs; never put them in the repo.

## 3. Architecture

```
Config entry  (API key, unique_id = account e-mail from /status, lower-cased)
├── runtime_data: ApiFootballData(client, account_coordinator, team_coordinators{subentry_id: …})
├── Device "API-Football account"   (service device: quota sensors)
└── Subentry "team" × N  (data: team_id, team_name, league_ids[])
     └── Device "<Team name>"  (DeviceEntryType.SERVICE, one per subentry)
          ├── TeamCoordinator  (adaptive polling, see §5)
          └── sensors / binary_sensor / calendar / event
```

### Repository layout

```
custom_components/api_football/
  __init__.py          setup/unload, build coordinators per subentry, stale-device cleanup
  manifest.json        domain, name, codeowners, config_flow, connectivity=["cloud"],
                       documentation, integration_type="service", iot_class="cloud_polling",
                       issue_tracker, loggers, version
  const.py
  api/                 standalone client, no HA imports (can be published to PyPI later)
    __init__.py  client.py  models.py  exceptions.py
  coordinator.py       AccountCoordinator, TeamCoordinator
  entity.py            ApiFootballTeamEntity(CoordinatorEntity) with DeviceInfo
  config_flow.py       ConfigFlow (user/reauth/reconfigure), TeamSubentryFlow, OptionsFlowWithReload
  sensor.py  binary_sensor.py  calendar.py  event.py
  diagnostics.py       redacts api key, account e-mail/name
  repairs.py           issue helpers (plan restriction, quota)
  icons.json
  translations/en.json
  brand/icon.png  brand/logo.png
hacs.json              {"name": "API-Football", "homeassistant": "2026.12.0"}
tests/                 conftest.py, fixtures/*.json, snapshots/, test_*.py
pyproject.toml         ruff, mypy (strict), pytest config, dev deps pinned to HA 2026.12.2
.github/workflows/     validate.yaml (hacs/action + hassfest), tests.yaml (pytest + ruff + mypy)
README.md              install (My-link badge), setup, entities, plan requirements, removal
```

## 4. Configuration flows

1. **User step (API key):**
   - Validate with `/status` (free call). This satisfies *test-before-configure*.
   - Errors: `invalid_auth`, `cannot_connect`, `account_suspended`, `unknown`.
   - If the plan is Free, show a warning step that explains the season limit and let the user continue or cancel.
   - `unique_id` is the account e-mail; abort if it's already configured.
   - Use `async_on_create_entry` to open the "Add team" subentry flow right away.
2. **Reauth:** re-enter the key, check the same account with `_abort_if_unique_id_mismatch`, then
   `async_update_reload_and_abort`.
3. **Reconfigure:** change the key; same checks as reauth.
4. **Team subentry flow** (`config_subentries.team`):
   1. `user`: free-text search (at least 3 characters) → `/teams?search=`.
   2. `pick_team`: `SelectSelector` showing "Name (Country)".
   3. `competitions`: multi-select from `/leagues?team=X&current=true`, all ticked by default.
   4. Create the subentry with `unique_id = team_id`.

   Plus a `reconfigure` step to change the selected competitions.
5. **Options** (`OptionsFlowWithReload`):
   - live polling interval: 30–300 s, default 60;
   - how many minutes before kickoff to start match-day polling: default 30;
   - include the full league table as an attribute: default off;
   - quota safety reserve: stop non-essential calls when fewer than N requests remain; default 50.

## 5. Data fetching and quota budget

**One `TeamCoordinator` per subentry.** It keeps a TTL cache for each dataset, and each run fetches only what is due.

| Dataset | Call | Refresh |
|---|---|---|
| Competitions & seasons | `/leagues?team&current=true` | every 24 h (and at setup via `_async_setup`) |
| Season fixtures | `/fixtures?team&season` (once per distinct season, usually 1–2) | every 6 h; hourly on match day; right after full time |
| Standings | `/standings?team&season` | every 6 h; hourly on match day; 15 min after full time |
| Live fixture | `/fixtures?id=F` (includes events, lineups, statistics) | every *live interval* from kickoff minus the pre-match window until a finished, postponed or cancelled status |
| Full table (optional) | `/standings?league&season` | same as standings |

**Polling interval.** At the end of every update we set `self.update_interval` dynamically:

- live interval during a match;
- otherwise, `min(time until next kickoff minus pre-match window, next TTL expiry)`;
- never shorter than 60 s outside matches.

**Account polling.** `AccountCoordinator` polls `/status` every 30 min (a free call) and records the rate-limit
headers from every response.

**Budget for one team on Pro:** about 10 calls on a normal day; about 130 on a match day (2 h × 60/h plus
standings and fixtures). That's under 2% of 7,500.
**Budget on Free (100/day), if current seasons turn out to be accessible:** about 10 calls a day plus live polling every 3 min
(about 45 calls per match). This becomes the default live interval when `/status` reports the Free plan.

**Errors:**

| Error | Action |
|---|---|
| `token` | `ConfigEntryAuthFailed` |
| `rateLimit` / 429 | `UpdateFailed(retry_after=60)` |
| `requests` | `UpdateFailed(retry_after=<seconds to 00:00 UTC>)` and a repair issue that removes itself |
| `plan` | repair issue on the subentry (`config_subentry_id`); keep the last data |
| network | `UpdateFailedUnreachable` |

## 6. Entities (per team device unless noted)

All entities use `has_entity_name=True`, translation keys and EntityDescriptions with a `value_fn`.

| Platform | Key | State | Notes |
|---|---|---|---|
| sensor | `next_match` | timestamp of kickoff | attrs: opponent, home/away, competition, round, venue, opponent logo; `entity_picture` = opponent logo |
| sensor | `next_opponent` | opponent name | |
| sensor | `last_match` | result text, e.g. "2–1" | attrs: opponent, outcome (`win`/`draw`/`loss`), competition, date |
| sensor | `match_status` | enum (translated): `scheduled`, `first_half`, `halftime`, `second_half`, `extra_time`, `penalties`, `finished`, `postponed`, `suspended`, … | `none` when no match is in progress or upcoming |
| sensor | `live_score` | "1–0" or unknown | attrs: elapsed minute, extra time, scorers; available only around a match |
| sensor | `league_position` | rank (one per competition with standings coverage) | attrs: points, played, W/D/L, goal difference, form, description; full table optional (marked `_unrecorded_attributes`) |
| sensor | `league_points` | points (one per competition) | `state_class: measurement` |
| binary_sensor | `match_in_progress` | on during live statuses | |
| calendar | `fixtures` | all season fixtures across selected competitions | `CalendarEvent(summary="Home – Away", start=kickoff, end=kickoff+2h, location=venue, description=competition/round, uid=fixture_id)` |
| event | `match_event` | event types: `kickoff`, `goal`, `opponent_goal`, `own_goal`, `penalty_missed`, `yellow_card`, `red_card`, `substitution`, `var`, `halftime`, `full_time` | event attrs: minute, player, assist, detail. Deduplicated by (fixture, elapsed, type, player) so a restart doesn't re-fire events |
| sensor (account device, diagnostic) | `requests_today`, `requests_limit`, `plan` | | |

Devices for removed subentries are cleaned up (*stale-devices*). Competition sensors are added or removed
dynamically when the competition set changes (*dynamic-devices*), for example when a team enters a cup.

## 7. Quality checklist (target)

- **Bronze:**
  - config-flow with 100% test coverage;
  - test-before-configure and test-before-setup (`async_config_entry_first_refresh`);
  - unique-config-entry, runtime-data (typed `type ApiFootballConfigEntry = ConfigEntry[ApiFootballData]`);
  - entity-unique-id (`{subentry_id}_{key}[_{league_id}]`), has-entity-name;
  - docs sections in the README.
- **Silver:**
  - config-entry-unloading, entity-unavailable, log-when-unavailable, reauthentication-flow;
  - `PARALLEL_UPDATES = 0`;
  - test coverage above 95%.
- **Gold:**
  - devices, diagnostics, dynamic-devices, stale-devices;
  - entity-category, entity-device-class, entity-disabled-by-default (points, opponent);
  - entity, exception and icon translations;
  - reconfiguration-flow, repair-issues.
- **Platinum (partial):** inject-websession (`async_get_clientsession`), async client, strict mypy.
  *async-dependency* would also require publishing the client on PyPI. That's deferred.

## 8. Testing

- `pytest-homeassistant==2026.12.2`, syrupy snapshots, `asyncio_mode=auto`.
- Mock the `ApiFootballClient` class in both `__init__` and `config_flow`, using JSON fixtures recorded from real
  responses. Redact them first.
- Client tests use `aioresponses` against the envelope and error cases, including errors-as-object, errors-as-array
  and 429.
- Coordinator tests use `freezer` to step through a match day:
  - no match → pre-match → `1H` → `HT` → `2H` → `FT`;
  - check the interval changes and that events fire exactly once.
- Snapshot tests for every platform and for diagnostics.

## 9. Milestones

| # | Deliverable |
|---|---|
| **M0** | Verify behaviour with a live key (see §10). Record fixture JSONs. Repo scaffolding: pyproject, CI, hacs.json, brand. |
| **M1** | `api/` client and models with tests. |
| **M2** | Config flow, team subentry flow, options, reauth, reconfigure; 100% flow tests. |
| **M3** | TeamCoordinator with TTL caching and adaptive polling; sensors and binary_sensor. |
| **M4** | Calendar and event entities; live match handling. |
| **M5** | Diagnostics, repairs, stale and dynamic devices, account quota sensors. |
| **M6** | README and docs, example automations and dashboard card YAML, release `v0.1.0`, optional PR to `hacs/default`. |
| Later | Full table as a response-returning action (`api_football.get_standings`); lineups/statistics sensors; injuries; RapidAPI support; publish the client to PyPI; `RestoreDataUpdateCoordinator` (HA 2027.1) to survive restarts without spending quota. |

## 10. Open points to verify with a live key (M0)

1. Exact error texts, and whether the per-minute limit arrives as HTTP 200 or 429.
2. Whether a Free key can get *current-season* fixtures through `date=` (the docs hint at a ±1-day window).
3. Whether `last` is blocked on Free.
4. The full shape of the `/status` response; confirm the account e-mail is a usable `unique_id`.
5. Whether aiohttp's default headers trigger the "only allowed headers" error.
6. `/standings?team=` shape for cup group stages, such as the UEFA league phase.

## 11. Decisions needed from you

1. **API plan:** which plan is your key on? A live call with it settles whether Free can read the current season
   (M0, point 2–3 of §10). If it can't, Free is "detected and explained" and Pro ($16/mo) is required.
2. **Multiple teams:** support several teams under one key through subentries from the start? Recommended.
3. **Repo name and domain:** `api_football`, display name "API-Football"?
4. **Your team:** which one, so I can record real fixtures and test against your competitions.
