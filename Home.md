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
| Static surface | `793` HTML pages (`/webseidon-app/` `noindex` store preview) + `/data/*.json` CC BY 4.0 feeds |
| Companion apps | `/linken-app/` (`noindex`) and `/webseidon-app/` (`noindex`, `$99` Mac App Store & Microsoft Store) |
| Six regions | Strictly `< 100 sq mi` (`MAX_AREA_SQ_MI = 100`, `0.75x` to `1.05x` Silicon Valley `95 sq mi`) |
| MCP surface | `/mcp` umbrella + `5` named keepers (`/mcp/{eventus,resourcus,perkus,ascendus,venturus}`) |
| Discovery | `/.well-known/ai-catalog.json` (`0.9`) + `/mcp/*/server-card` (SEP-2127) |
| Edge AI | Cloudflare Markdown for Agents (`Content-Signal: search=yes, ai-input=yes, ai-train=yes`) |
| Latest shipped releases | `PR #224` (`15d8dd9`, soft `<= 8` road loops, closed `#219`) · `PR #222` (`7416a6b`, Central I-70 & major road loops) · `PR #217` (`032238c`, `< 100 sq mi` geo) · `PR #216` (`cf5cdf1`/hub) · `PR #213` (`328f438`) · `PR #212` · `PR #221` (`7c12417`) |
| Infrastructure spend | `$0` extra cloud cost |

## 🗺️ Six Regions Under `100 sq mi` (`15d8dd9`)

| Region | Area | Span | vs Silicon Valley | Roads | Core Cities | Live Surface |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Photon Mountain | `99 sq mi` | `25.4 mi` | `1.04x` | `10` | Boulder, Golden, Arvada, Denver | [`/regions/photon-mountain/`](https://coloradostartups.org/regions/photon-mountain/) · [`photonmountain.co`](https://photonmountain.co) |
| Space Peak | `89 sq mi` | `22.7 mi` | `0.94x` | `5` | Colorado Springs, Fountain | [`/regions/space-peak/`](https://coloradostartups.org/regions/space-peak/) · [`spacepeak.co`](https://spacepeak.co) |
| Fusion Canyon | `81 sq mi` | `16.7 mi` | `0.85x` | `6` | Fort Collins, Loveland, Windsor | [`/regions/fusion-canyon/`](https://coloradostartups.org/regions/fusion-canyon/) · [`fusioncanyon.co`](https://fusioncanyon.co) |
| Aero Plateau | `96 sq mi` | `24.1 mi` | `1.01x` | `8` | Centennial, Lone Tree, Greenwood Village | [`/regions/aero-plateau/`](https://coloradostartups.org/regions/aero-plateau/) · [`aeroplateau.co`](https://aeroplateau.co) |
| Therma Mesa | `71 sq mi` | `17.3 mi` | `0.75x` | `7` | Durango, Bayfield (`Pagosa Springs` nearby) | [`/regions/therma-mesa/`](https://coloradostartups.org/regions/therma-mesa/) · [`thermamesa.co`](https://thermamesa.co) |
| Genome Basin | `76 sq mi` | `14.8 mi` | `0.80x` | `8` | Aurora, Glendale, Cherry Hills Village | [`/regions/genome-basin/`](https://coloradostartups.org/regions/genome-basin/) · [`genomebasin.co`](https://genomebasin.co) (`biosciencebasin.co` 301) |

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
| `P1` | Board `#13` Next | [`#192`](https://github.com/Colorado-Startups/website/issues/192), Draft HUD, [Board `#30`](https://github.com/orgs/Colorado-Startups/projects/30) | Resources CC BY -> CC0 license switch, interactive district HUD, live Communitas Discourse peer-group provisioning |
| `P2` | Board `#13` Next | [`#231`](https://github.com/Colorado-Startups/website/issues/231), [`#232`](https://github.com/Colorado-Startups/website/issues/232), [`#226`](https://github.com/Colorado-Startups/website/issues/226), [`#57`](https://github.com/Colorado-Startups/website/issues/57), [`#164`](https://github.com/Colorado-Startups/website/issues/164), [`#167`](https://github.com/Colorado-Startups/website/issues/167), [`#169`](https://github.com/Colorado-Startups/website/issues/169) | Switch `/webseidon-app/` to `PROJECT_AGENTS` (`brand` tag bump) & go `live` after store approval (`#232`), Cloudflare Registrar DNSSEC, AI findability baseline, 3-yr nominations, VC leaderboard, Hub-and-Spoke seats |
| `P2` | Board `#13` Ideas | [`#191`](https://github.com/Colorado-Startups/website/issues/191) | Delivery Worker unlock endpoint for Flathub Linux build of Linken Pro |
| `P3` | Board `#13` Ideas | [`#210`](https://github.com/Colorado-Startups/website/issues/210), [`#220`](https://github.com/Colorado-Startups/website/issues/220) | Activate live IndexNow ping (`INDEXNOW_KEY`), tighten zoomed circle count test bound |
| `Done` | Shipped | [`PR #236`](https://github.com/Colorado-Startups/website/pull/236) (`28ffc1d`), [`PR #234`](https://github.com/Colorado-Startups/website/pull/234) (`ce462ef`, closed [`#163`](https://github.com/Colorado-Startups/website/issues/163), [`#165`](https://github.com/Colorado-Startups/website/issues/165), [`#223`](https://github.com/Colorado-Startups/website/issues/223), [`#225`](https://github.com/Colorado-Startups/website/issues/225)), `PR #224` (`15d8dd9`, closed `#219`), `PR #222`, `PR #217`, `PR #216`, `PR #213`, `PR #212`, `PR #221` | Full-width `1180px` map + `#1`-`#6` Region Games scoreboard, 5-tab nav (`Startups`, `Investors`, `Resources`, `Events`, `Community`), interactive `L0`-`L5` Founder Levels + `/founders/` prefill, open `/ecosystem-canvas/`, canonical `/perks/` + `301` from `/guides/startup-credits`, deduplicated `/event-calendar/`, Communitas OSS links + [Board `#30`](https://github.com/orgs/Colorado-Startups/projects/30), `/data/` Open Data & APIs (5 OSS repos), `griffin` keepers, joint Colorado Startups + Colorado Compute attribution |

## 📚 Canonical Docs

| Need | Go to |
| --- | --- |
| Overview & setup | [`README.md`](https://github.com/Colorado-Startups/website#readme) |
| Roadmap | [`ROADMAP.md`](https://github.com/Colorado-Startups/website/blob/main/ROADMAP.md) |
| Project board `#13` | [`Project #13`](https://github.com/orgs/Colorado-Startups/projects/13) |
| Support & ideas | [`SUPPORT.md`](https://github.com/Colorado-Startups/website/blob/main/SUPPORT.md) |
| Geo methodology | [`data/geo/README.md`](https://github.com/Colorado-Startups/website/blob/main/data/geo/README.md) |
| Quality & Speed | [`colorado-startups.github.io/website/`](https://colorado-startups.github.io/website/) |
