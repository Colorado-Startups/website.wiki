# 🏔️ Colorado Startups Website Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  HUB["5 Public Hubs + 6 Regions (&lt; 100 sq mi)"] --> SITE["Colorado-Startups/website<br/>Astro + Single Worker (d9d07ab)"]
  SITE --> WEB["Static Site + Open Data<br/>/regions/ · /leaderboard/ · /investors/<br/>/ecosystem-canvas/ · /perks/ · /event-calendar/"]
  SITE --> VOL["30 Unified Volunteer Seats<br/>4 Free Courses · 8 hr 2 min · $0 · 0 mailto Seats"]
  SITE --> MCP["6 MCP Endpoints<br/>/mcp + 5 Keepers · SEP-2127 · AI Catalog 0.9"]
  SITE --> GEO["GEO + SEO<br/>Markdown for Agents · /llms-full.txt · JSON-LD"]
```

[![Map of Colorado with six regions under 100 sq mi](https://coloradostartups.org/maps/colorado.svg?v=6-regions)](https://coloradostartups.org/regions/)

## 📊 KPIs

| Metric | State |
| --- | --- |
| Live host | [`coloradostartups.org`](https://coloradostartups.org) |
| Static surface | Unlisted `/webseidon-app/`, `/guildalf-app/`, `/assistwen-app/` & `/perkules-app/` (`noindex` previews) + `/data/*.json` CC0 1.0 Public Domain feeds |
| Volunteer track | Option `1` (`8 hr 2 min`, `$0`, zero manual coding, `30/30` seats unified on `/get-involved/apply/`) |
| Companion apps | `/linken-app/` (`noindex`) · `/webseidon-app/` (`noindex`, `$99` Mac & Microsoft stores) · `/guildalf-app/` (`noindex`, `$99` Mac & Microsoft stores) · `/assistwen-app/` (`noindex`, `$99` Mac & Microsoft stores) · `/perkules-app/` (`noindex`, `$99` Mac & Microsoft stores) |
| Six regions | `< 100 sq mi` each (`MAX_AREA_SQ_MI = 100`, `0.75x` to `1.04x` Silicon Valley) |
| MCP surface | `/mcp` umbrella + `5` keepers (`/mcp/{eventus,resourcus,perkus,ascendus,venturus}`) |
| AI discovery | `/.well-known/ai-catalog.json` (`0.9`) · `/mcp/*/server-card` (SEP-2127) |
| Edge AI | Cloudflare Markdown for Agents (`search=yes, ai-input=yes, ai-train=yes`) |
| Latest PRs | [`#253`](https://github.com/Colorado-Startups/website/pull/253) (`d9d07ab`) · [`#252`](https://github.com/Colorado-Startups/website/pull/252) (`80845ab`) · [`#250`](https://github.com/Colorado-Startups/website/pull/250) · [`#251`](https://github.com/Colorado-Startups/website/pull/251) · [`#248`](https://github.com/Colorado-Startups/website/pull/248) · [`#246`](https://github.com/Colorado-Startups/website/pull/246) |
| Extra spend | `$0` |

## 🎓 Volunteer Track (Option 1 + 30 Unified Seats, Live `9053bbe2`)

| Order | Course | Time | Credential | Link |
| ---: | --- | ---: | --- | --- |
| `1` | Career Essentials in Generative AI (Microsoft & LinkedIn) | `4 hr` | LinkedIn Certificate | [Course](https://www.linkedin.com/learning/paths/career-essentials-in-generative-ai-by-microsoft-and-linkedin) |
| `2` | Hugging Face MCP Course: Unit 1 (Fundamentals) | `3 hr` | Hugging Face Certificate | [Course](https://huggingface.co/learn/mcp-course/unit1/introduction) |
| `3` | Introduction to MCP Server | `35 min` | Microsoft Learn Module | [Course](https://learn.microsoft.com/en-us/training/modules/mcp-server/) |
| `4` | Contribute to an open-source project on GitHub | `27 min` | Microsoft Learn Module | [Course](https://learn.microsoft.com/en-us/training/modules/contribute-open-source/) |

| Seat Group | Seats (`30` Total, `0` Mailto) | Intake Path |
| --- | --- | --- |
| Community Captains (`3`) | `LinkedIn Network Captain` (`linkedin-network-captain`), `Slack Basecamp Captain` (`slack-community-lead`), `Statewide Community Captain` (`community-organizer`) | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| Regional Connectors (`6`) | `Photon Mountain`, `Space Peak`, `Fusion Canyon`, `Genome Basin`, `Aero Plateau`, `Therma Mesa` | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| City Hosts (`15`, `<= 2 words + Host`, `2-3`/region) | Boulder, Denver, Golden · Downtown Springs, North Springs, South Springs · Fort Collins, Loveland, Windsor · Aurora, Glendale · Centennial, Lone Tree · Bayfield, Durango | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| Public Repo Maintainers (`6`) | `Events Maintainer` (`events`), `Investors Maintainer` (`investor-leaderboard`), `Perks Maintainer` (`startup-credits`, `perkules`), `Resources Maintainer` (`resources`), `Startups Maintainer` (`startup-leaderboard`), `Website Maintainer` (`website`) | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |

## 🗺️ Six Regions (< `100 sq mi`, `15d8dd9`)

| Region | Area | Span | vs Silicon Valley | Roads | Core Cities | Live Surface |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Photon Mountain | `99 sq mi` | `25.4 mi` | `1.04x` | `10` | Boulder, Golden, Arvada, Denver | [`/regions/photon-mountain/`](https://coloradostartups.org/regions/photon-mountain/) · [`photonmountain.co`](https://photonmountain.co) |
| Space Peak | `89 sq mi` | `22.7 mi` | `0.94x` | `5` | Colorado Springs, Fountain | [`/regions/space-peak/`](https://coloradostartups.org/regions/space-peak/) · [`spacepeak.co`](https://spacepeak.co) |
| Fusion Canyon | `81 sq mi` | `16.7 mi` | `0.85x` | `6` | Fort Collins, Loveland, Windsor | [`/regions/fusion-canyon/`](https://coloradostartups.org/regions/fusion-canyon/) · [`fusioncanyon.co`](https://fusioncanyon.co) |
| Aero Plateau | `96 sq mi` | `24.1 mi` | `1.01x` | `8` | Centennial, Lone Tree, Greenwood Village | [`/regions/aero-plateau/`](https://coloradostartups.org/regions/aero-plateau/) · [`aeroplateau.co`](https://aeroplateau.co) |
| Therma Mesa | `71 sq mi` | `17.3 mi` | `0.75x` | `7` | Durango, Bayfield | [`/regions/therma-mesa/`](https://coloradostartups.org/regions/therma-mesa/) · [`thermamesa.co`](https://thermamesa.co) |
| Genome Basin | `76 sq mi` | `14.8 mi` | `0.80x` | `8` | Aurora, Glendale, Cherry Hills Village | [`/regions/genome-basin/`](https://coloradostartups.org/regions/genome-basin/) · [`genomebasin.co`](https://genomebasin.co) |

## 🔌 Named MCP Keepers

| Keeper | Endpoint | Repo | Scope |
| --- | --- | --- | --- |
| Eventus | `/mcp/eventus` | [`Colorado-Startups/events`](https://github.com/Colorado-Startups/events) | Startup events & 3-calendar ICS feeds |
| Resourcus | `/mcp/resourcus` | [`Colorado-Startups/resources`](https://github.com/Colorado-Startups/resources) | 10-category resources & founder paths |
| Perkus | `/mcp/perkus` | [`Colorado-Startups/startup-credits`](https://github.com/Colorado-Startups/startup-credits) | Startup credits, perks & trap checks |
| Ascendus | `/mcp/ascendus` | [`Colorado-Startups/startup-leaderboard`](https://github.com/Colorado-Startups/startup-leaderboard) | Colorado startup profiles & Fan Favorites |
| Venturus | `/mcp/venturus` | [`Colorado-Startups/investor-leaderboard`](https://github.com/Colorado-Startups/investor-leaderboard) | Colorado investors & Fan Favorites |

## 🎯 Next Session Pickup ([Board `#13`](https://github.com/orgs/Colorado-Startups/projects/13), Ordered `P0` to `P3`)

| Order | Priority | Lane | Item | Action |
| ---: | :---: | --- | --- | --- |
| `1` | `P0` | `Next` | [`#161`](https://github.com/Colorado-Startups/website/issues/161) | Verify & keep `/leaderboard/` LCP `< 2.5 s` |
| `2` | `P1` | `Next` | Draft Card | Interactive district HUD (RTS/Civ layer + Guildalf [Board `#30`](https://github.com/orgs/Colorado-Startups/projects/30)) |
| `3` | `P2` | `Next` | [`#226`](https://github.com/Colorado-Startups/website/issues/226) | Enable DNSSEC on Cloudflare Registrar for `coloradostartups.org` |
| `4` | `P2` | `Next` | [`#169`](https://github.com/Colorado-Startups/website/issues/169) | Out-of-footprint outposts (Grand Junction Western Slope) & post-launch tracking (`30` unified seats live) |
| `5` | `P2` | `Next` | [`#164`](https://github.com/Colorado-Startups/website/issues/164) | Extend `/leaderboard/nominate/` to 3-yr revenue & funding |
| `6` | `P2` | `Next` | [`#57`](https://github.com/Colorado-Startups/website/issues/57) | Measure post-launch AI findability baseline |
| `7` | `P2` | `Ideas` | [`#232`](https://github.com/Colorado-Startups/website/issues/232) | Enable `/webseidon-app/` checkout links after store approval |
| `8` | `P2` | `Ideas` | [`#243`](https://github.com/Colorado-Startups/website/issues/243) | Enable `/guildalf-app/` checkout links after store approval |
| `9` | `P2` | `Ideas` | [`#249`](https://github.com/Colorado-Startups/website/issues/249) | Open `/perkules-app/` checkout links after Mac and Microsoft store listings go live |
| `10` | `P2` | `Ideas` | [`#191`](https://github.com/Colorado-Startups/website/issues/191) | Delivery Worker unlock endpoint for Flathub Linken Pro |
| `11` | `P3` | `Ideas` | [`#210`](https://github.com/Colorado-Startups/website/issues/210) | Activate live IndexNow ping (`INDEXNOW_KEY`) |

## ✅ Shipped Milestones

| Milestone | PRs / Issues | Outcome |
| --- | --- | --- |
| Brand `v5.4.0`, Assistwen/Perkules & Live D1 Investor Tiers | [`PR #253`](https://github.com/Colorado-Startups/website/pull/253) (`d9d07ab`, closes `#167`) | Pinned `brand.lock.json` to `v5.4.0`, published `Assistwen` + `Perkules` on `/agents/`, implemented 5-tier Founder Rating Tier Rubric (`N >= 5`, `m = 10`, 24m decay, reversible `top-public`), wired `GET /api/investor-ratings` + live `/mcp/venturus` D1 aggregation |
| `CC0 1.0` Open Data & Map Bounds Test | [`PR #252`](https://github.com/Colorado-Startups/website/pull/252) (`80845ab`, closes `#192`, `#220`) | Switched Startup Resources open data (`/data/*.json`) to `CC0 1.0` Public Domain Dedication and tightened zoomed map assertion |
| Perks Maintainer (`30/30`) & `/perkules-app/` | [`PR #250`](https://github.com/Colorado-Startups/website/pull/250) (`9053bbe2`, `#249` Ideas) | Added `Perks Maintainer` (`perks-maintainer`) as `30th` unified apply seat (`1000_applications_roles.sql`), created [`perkules`](https://github.com/Colorado-Startups/perkules) & `perkules-pro`, and shipped unlisted `/perkules-app/` (`$99` Mac & Microsoft Store preview) |
| Brand `v5.3.2` & `Guildalf` Unification | [`PR #251`](https://github.com/Colorado-Startups/website/pull/251) (`52b0de18`) | Pinned `brand.lock.json` to `v5.3.2` and unified all human-facing `Communitas` keeper copy, Welcome Desk, seat diagram, `/privacy/`, Slack manifest, and `cs-communitas` responses under **Guildalf** while keeping internal `id: communitas` and portraits at `$0` spend (Decision 134) |
| `/assistwen-app/` Store Page | [`PR #248`](https://github.com/Colorado-Startups/website/pull/248) (`cc95df6f`), [`PR #246`](https://github.com/Colorado-Startups/website/pull/246) (`a9e0343c`) | Added and moved `/mailadriel-app/` to `/assistwen-app/` (`noindex` preview, `$99` Mac & Microsoft Store) per Brand Decision 135 |
| Brand `v5.2.0` & `/guildalf-app/` | [`PR #244`](https://github.com/Colorado-Startups/website/pull/244) (`a4ef42a3`, `#243` Ideas) | Bumped `brand.lock.json` to `v5.2.0`, added `Guildalf` as card `7` on `/agents/`, and launched unlisted `/guildalf-app/` (`$99` Mac & Microsoft Store preview) |
| 29 Unified Apply Seats & Short Hosts | [`PR #242`](https://github.com/Colorado-Startups/website/pull/242) (`6b6eb395`) | Shortened all `15` City Hosts to `<= 2 words + Host`, unified `29/29` seats on `/get-involved/apply/` (`0` mailto seats), added `5` Public Repo Maintainers, and applied D1 `0900_applications_roles.sql` (`CASE role` remap) |
| 23-Seat Hub-and-Spoke Volunteers | [`PR #241`](https://github.com/Colorado-Startups/website/pull/241) (`76c583c9`) | Opened `/get-involved/apply/` & D1 (`0800_applications_roles.sql`) for `Slack Basecamp Captain`, `LinkedIn Network Captain`, all `6` Connectors, and `15` City/Place Hosts (`min 2, max 3`/region) |
| Guildalf Community Forum | [`PR #240`](https://github.com/Colorado-Startups/website/pull/240) (`36d1fe5`) | Wired `/community/`, `/founders/`, and `/data/` to live 100% Cloudflare-native `Guildalf` ([`Colorado-Startups/guildalf`](https://github.com/Colorado-Startups/guildalf), `community.coloradostartups.org`) while keeping `Communitas` Keeper |
| Brand `v5.1.0` & Webseidon Agents | [`PR #239`](https://github.com/Colorado-Startups/website/pull/239) (`e628094`, closes `#231`) | Bumped `brand.lock.json` to `v5.1.0`, published Webseidon on `/agents/`, and wired `/webseidon-app/` disclosure to `PROJECT_AGENTS` |
| Webseidon Process Pack | [`PR #238`](https://github.com/Colorado-Startups/website/pull/238) (`7917a8b`) | Re-pinned `quality/config.json` to `Colorado-Startups/webseidon` (`4d5354f`), decoupling `website` from `SoulCraft-Org/lighthouse` |
| Option 1 Volunteer Track | [`PR #229`](https://github.com/Colorado-Startups/website/pull/229), [`PR #237`](https://github.com/Colorado-Startups/website/pull/237) | Replaced Claude courses with 4 free Option 1 credentials (`8 hr 2 min`) on `/get-involved/apply/` |
| 5-Tab IA & Open Catalogs | [`PR #234`](https://github.com/Colorado-Startups/website/pull/234), [`PR #236`](https://github.com/Colorado-Startups/website/pull/236) (`#163`, `#165`, `#223`, `#225`) | `1180px` map + Region Games, L0-L5 levels, open `/ecosystem-canvas/`, `/perks/` 301, Communitas links |
| Companion Store Preview | [`PR #233`](https://github.com/Colorado-Startups/website/pull/233) (`#230`) | Unlisted `/webseidon-app/` Mac & Windows preview (`noindex`) |
| 6 Regions (< `100 sq mi`) | `PR #224` (`#219`), `PR #222`, `PR #221`, `PR #217` | Soft `<= 8` road loops, I-70/major loops, 6-region geo bounds & brand navy diagrams |

## 📚 Canonical Docs

| Need | Go to |
| --- | --- |
| Overview & setup | [`README.md`](https://github.com/Colorado-Startups/website#readme) |
| Roadmap | [`ROADMAP.md`](https://github.com/Colorado-Startups/website/blob/main/ROADMAP.md) |
| Project board `#13` | [`Project #13`](https://github.com/orgs/Colorado-Startups/projects/13) |
| Support & ideas | [`SUPPORT.md`](https://github.com/Colorado-Startups/website/blob/main/SUPPORT.md) |
| Geo methodology | [`data/geo/README.md`](https://github.com/Colorado-Startups/website/blob/main/data/geo/README.md) |
| Quality & speed | [`colorado-startups.github.io/website/`](https://colorado-startups.github.io/website/) |
