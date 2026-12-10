# 🏔️ Colorado Startups Website Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  H["5 Public Hubs + 6 Regions (< 100 sq mi)"] --> S["Colorado-Startups/website<br/>Astro + Single Worker"]
  S --> WEB["792 Static Pages<br/>/regions/ · /leaderboard/ · /investors/<br/>/ecosystem-canvas/ · /perks/ · /event-calendar/"]
  S --> MCP["6 MCP Endpoints<br/>/mcp + 5 Named Keepers<br/>SEP-2127 + AI Catalog v0.9"]
  S --> GEO["GEO + SEO<br/>Markdown for Agents · /llms.txt<br/>/llms-full.txt · JSON-LD"]
```

[![Map of Colorado with six regions under 100 sq mi](https://coloradostartups.org/maps/colorado.svg?v=6-regions)](https://coloradostartups.org/regions/)

## 📊 KPIs

| Metric | State |
| --- | --- |
| Live host | [`https://coloradostartups.org`](https://coloradostartups.org) |
| Static surface | `792` HTML pages + `/data/*.json` CC BY 4.0 feeds |
| Six regions | Strictly `< 100 sq mi` (`MAX_AREA_SQ_MI = 100`, `0.75x` to `1.05x` Silicon Valley `95 sq mi`) |
| MCP surface | `/mcp` umbrella + `5` named keepers (`/mcp/{eventus,resourcus,perkus,ascendus,venturus}`) |
| Discovery | `/.well-known/ai-catalog.json` (`0.9`) + `/mcp/*/server-card` (SEP-2127) |
| Edge AI | Cloudflare Markdown for Agents (`Content-Signal: search=yes, ai-input=yes, ai-train=yes`) |
| Latest shipped releases | `PR #217` (`032238c`, `< 100 sq mi` geo) · `PR #213` (`328f438`, map callouts & inset) · `PR #212` (`cf5cdf1`, 6-Place Wave 1) · `PR #221` (`7c12417`, docs sync) |
| Infrastructure spend | `$0` extra cloud cost |

## 🗺️ Six Regions Under `100 sq mi` (`032238c`)

| Region | Area | Span | vs Silicon Valley | Core Cities | Live Page |
| --- | ---: | ---: | ---: | --- | --- |
| Photon Mountain | `75 sq mi` | `24.6 mi` | `0.79x` | Boulder, Golden, Arvada, Denver | [`/regions/photon-mountain/`](https://coloradostartups.org/regions/photon-mountain/) |
| Fusion Canyon | `81 sq mi` | `16.7 mi` | `0.85x` | Fort Collins, Loveland, Windsor | [`/regions/fusion-canyon/`](https://coloradostartups.org/regions/fusion-canyon/) |
| Genome Basin | `82 sq mi` | `16.1 mi` | `0.86x` | Aurora, Glendale, Cherry Hills Village | [`/regions/genome-basin/`](https://coloradostartups.org/regions/genome-basin/) |
| Space Peak | `89 sq mi` | `22.7 mi` | `0.94x` | Colorado Springs, Fountain | [`/regions/space-peak/`](https://coloradostartups.org/regions/space-peak/) |
| Aero Plateau | `92 sq mi` | `24.1 mi` | `0.97x` | Centennial, Lone Tree, Greenwood Village | [`/regions/aero-plateau/`](https://coloradostartups.org/regions/aero-plateau/) |
| Therma Mesa | `97 sq mi` | `17.3 mi` | `1.02x` | Durango, Bayfield (`Pagosa Springs` nearby) | [`/regions/therma-mesa/`](https://coloradostartups.org/regions/therma-mesa/) |

## 🔌 Named MCP Keepers

| Keeper | Endpoint | Repo | Core Scope |
| --- | --- | --- | --- |
| Eventus | `/mcp/eventus` | [`Colorado-Startups/events`](https://github.com/Colorado-Startups/events) | Startup events & 3-calendar ICS subscribe links |
| Resourcus | `/mcp/resourcus` | [`Colorado-Startups/resources`](https://github.com/Colorado-Startups/resources) | 10-category Startup Resources & founder paths |
| Perkus | `/mcp/perkus` | [`Colorado-Startups/startup-credits`](https://github.com/Colorado-Startups/startup-credits) | Startup credits, perks & trap checks |
| Ascendus | `/mcp/ascendus` | [`Colorado-Startups/startup-leaderboard`](https://github.com/Colorado-Startups/startup-leaderboard) | Colorado startup profiles & Fan Favorites |
| Venturus | `/mcp/venturus` | [`Colorado-Startups/investor-leaderboard`](https://github.com/Colorado-Startups/investor-leaderboard) | Colorado investors & Fan Favorites |

## 🎯 Next Session Pickup (Board `#13`, Ordered `P0` to `P3`)

| Priority | Kind | Item | Summary |
| --- | --- | --- | --- |
| `P0` | Board `#13` Next | [`#161`](https://github.com/Colorado-Startups/website/issues/161) | Verify and bring `/leaderboard/` LCP under `2.5 s` |
| `P1` | Board `#13` Next | [`#163`](https://github.com/Colorado-Startups/website/issues/163), [`#165`](https://github.com/Colorado-Startups/website/issues/165), Draft HUD | Entrepreneur leveling tiers (L0-L5), Startup Games standings, interactive district HUD |
| `P1` | Bug (off board) | [`#192`](https://github.com/Colorado-Startups/website/issues/192) | Switch Startup Resources data license from CC BY 4.0 to CC0 1.0 |
| `P2` | Board `#13` Next | [`#57`](https://github.com/Colorado-Startups/website/issues/57), [`#164`](https://github.com/Colorado-Startups/website/issues/164), [`#167`](https://github.com/Colorado-Startups/website/issues/167), [`#169`](https://github.com/Colorado-Startups/website/issues/169) | AI findability baseline, 3-yr revenue/funding nominations, VC leaderboard, Hub-and-Spoke volunteer seats |
| `P2` | Board `#13` Ideas | [`#191`](https://github.com/Colorado-Startups/website/issues/191) | Delivery Worker unlock endpoint for Flathub Linux build of Linken Pro |
| `P3` | Board `#13` Ideas | [`#210`](https://github.com/Colorado-Startups/website/issues/210) | Activate live IndexNow ping with `INDEXNOW_KEY` secret |
| `P3` | Task (off board) | [`#219`](https://github.com/Colorado-Startups/website/issues/219), [`#220`](https://github.com/Colorado-Startups/website/issues/220), [`#223`](https://github.com/Colorado-Startups/website/issues/223) | Refresh `photon-mountain` route comment (`boundaries.yaml:16-18`); tighten zoomed circle test lower bound; sync remaining `"three regions"` JSON plugin metadata |
| `Done` | Shipped | [`#168`](https://github.com/Colorado-Startups/website/issues/168) (`PR #217`), `PR #213`, [`#211`](https://github.com/Colorado-Startups/website/issues/211) (`PR #212`), [`#179`](https://github.com/Colorado-Startups/website/issues/179) & [`#218`](https://github.com/Colorado-Startups/website/issues/218) (`PR #221`) | All 6 regions `< 100 sq mi` + Aurora anchor; statewide callouts & inset; Wave 1 tests; docs + navy Mermaid sync |

## 📚 Canonical Docs

| Need | Go to |
| --- | --- |
| Overview & setup | [`README.md`](https://github.com/Colorado-Startups/website#readme) |
| Roadmap | [`ROADMAP.md`](https://github.com/Colorado-Startups/website/blob/main/ROADMAP.md) |
| Project board `#13` | [`Project #13`](https://github.com/orgs/Colorado-Startups/projects/13) |
| Support & ideas | [`SUPPORT.md`](https://github.com/Colorado-Startups/website/blob/main/SUPPORT.md) |
| Geo methodology | [`data/geo/README.md`](https://github.com/Colorado-Startups/website/blob/main/data/geo/README.md) |
| Quality & Speed | [`colorado-startups.github.io/website/`](https://colorado-startups.github.io/website/) |
