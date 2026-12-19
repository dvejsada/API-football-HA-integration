# Football data sources: comparison (researched 2026-12-19)

API-Football's free plan appears to block the current season, so we compared alternatives for following one team.
"Probed" means a live request from this environment succeeded. Prices are monthly.

## Summary

| Source | Cost / auth | Czech 1. Liga | Top leagues + UEFA | Full season calendar | Table | Live score / events | Risk |
|---|---|---|---|---|---|---|---|
| **ESPN** (undocumented JSON) | free, no key | ❌ (`cze.1` is an empty stub, probed) | ✅ all top leagues, cups, UCL/UEL/UECL (probed) | ✅ `all/teams/{id}/schedule?fixture=true` | ✅ | ✅ live + `keyEvents` (goals, cards, subs) | Medium: unofficial, but stable for years (used by Team Tracker) |
| **FotMob ICS feed** | free, no key | ✅ (probed, Sparta: league + UEFA + friendlies) | ✅ | ✅ (refreshed every 6 h) | ❌ | ❌ (final score in the title only) | Low–medium: a public "sync calendar" feature |
| **TheSportsDB** free key `123` | free | ✅ (league 4631, probed by agent) | ✅ | ❌ next 1 + last 1 only | top 5 only | ❌ | Low; ToS says free is for dev/testing |
| **TheSportsDB Premium** | **$9**, user's key | ✅ | ✅ | ✅ (250 events) | ✅ | live score every 2 min; no detailed events | Low |
| **football-data.org** free | free, user's key | ❌ (only €199 tier) | 12 comps: top 7 leagues, Championship, Brasileirão, UCL, Euro, WC; no cups/UEL/UECL | ✅ (free comps only) | ✅ | delayed scores; events €29 | Low |
| **API-Football Pro** | **$16**, user's key | ✅ incl. cup | ✅ | ✅ | ✅ | ✅ 15 s updates, events, lineups, stats | Low |
| apifootball.com European | $21 | ✅ league (cup $42) | ✅ UCL/UEL | ✅ | ✅ | ✅ | Website looks neglected |
| Sportmonks Starter | €29 (5 leagues) | ✅ | pick 5 | ✅ | ✅ | ✅ | Low |
| FotMob / Sofascore JSON | — | ✅ | ✅ | ✅ | ✅ | ✅ | **High**: Cloudflare-blocked (403 probed), signed headers, ToS forbids |
| LiveScore app API | free, no key | ✅ scores | ✅ | ? | ? | ✅ scores | High: unofficial, undocumented |
| OpenLigaDB | free | ❌ | Germany (+ community-entered others) | ✅ | ✅ | community | Hobby project |

## Existing HA integrations
- **Team Tracker** (ESPN, Marketplace, ~400★): one sensor per team with the current or next game, live score and big attributes.
  No standings entity, no calendar, no event entities, no Czech league.
- **Soccer Live** (ESPN + optional API-Football): calendar and standings, but it depends on ESPN, so no Czech league.
- **Football Hub** (FotMob with ESPN fallback): no key needed, but it relies on FotMob's protected JSON.

## Gap a new integration can fill
1. Czech league (and other ESPN-less leagues) support.
2. Modern HA entities:
   - a calendar entity
   - an event entity for goals and cards
   - standings sensors
   - next and last match sensors
   - config subentries per team
3. A pluggable provider layer, so the same entities work on more than one source:
   - ESPN (free, top leagues and UEFA)
   - FotMob ICS (free calendar, any league)
   - a paid, keyed API (TheSportsDB $9 or API-Football $16) for full coverage
