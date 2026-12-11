# 🏔️ Colorado Startups Website Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  HUB["5 Public Hubs + 6 Regions (&lt; 100 sq mi)"] --> SITE["Colorado-Startups/website<br/>Astro + Single Worker (a5dfeb7)"]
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
| Companion apps | `/linken-app/` (`noindex`) · `/webseidon-app/` · `/guildalf-app/` · `/assistwen-app/` · `/perkules-app/` (`noindex`, `$99` Mac & Microsoft stores) |
| Six regions | `< 100 sq mi` each (`MAX_AREA_SQ_MI = 100`, `0.80x` to `1.03x` Silicon Valley) |
| MCP surface | `/mcp` umbrella + `5` keepers (`/mcp/{eventus,resourcus,perkus,ascendus,venturus}`) |
| AI discovery | `/.well-known/ai-catalog.json` (`0.9`) · `/mcp/*/server-card` (SEP-2127) |
| Edge AI | Cloudflare Markdown for Agents (`search=yes, ai-input=yes, ai-train=yes`) |
| Latest PRs | [`#259`](https://github.com/Colorado-Startups/website/pull/259) (`a5dfeb7`) · [`#261`](https://github.com/Colorado-Startups/website/pull/261) (`7884776`) · [`#260`](https://github.com/Colorado-Startups/website/pull/260) (`73c9f09`) · [`#255`](https://github.com/Colorado-Startups/website/pull/255) (`a1bd813`) · [`#254`](https://github.com/Colorado-Startups/website/pull/254) (`f5a4ae8`) · [`#253`](https://github.com/Colorado-Startups/website/pull/253) (`d9d07ab`) |
| Extra spend | `$0` |

## 🗺️ Six Regions (< `100 sq mi`, `a5dfeb7`)

| Region | Area | Span | vs Silicon Valley | Roads | Core Cities | Live Surface |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Photon Mountain | `92 sq mi` | `27.3 mi` | `0.97x` | `9` | Boulder, Golden, Arvada, Denver | [`/regions/photon-mountain/`](https://coloradostartups.org/regions/photon-mountain/) · [`photonmountain.co`](https://photonmountain.co) |
| Space Peak | `93 sq mi` | `22.7 mi` | `0.98x` | `5` | Colorado Springs, Fountain | [`/regions/space-peak/`](https://coloradostartups.org/regions/space-peak/) · [`spacepeak.co`](https://spacepeak.co) |
| Fusion Canyon | `98 sq mi` | `24.9 mi` | `1.03x` | `8` | Fort Collins, Loveland, Windsor, Greeley | [`/regions/fusion-canyon/`](https://coloradostartups.org/regions/fusion-canyon/) · [`fusioncanyon.co`](https://fusioncanyon.co) |
| Aero Plateau | `96 sq mi` | `24.1 mi` | `1.01x` | `8` | Centennial, Lone Tree, Greenwood Village | [`/regions/aero-plateau/`](https://coloradostartups.org/regions/aero-plateau/) · [`aeroplateau.co`](https://aeroplateau.co) |
| Therma Mesa | `98 sq mi` | `21.8 mi` | `1.03x` | `8` | Durango, Bayfield, Ignacio | [`/regions/therma-mesa/`](https://coloradostartups.org/regions/therma-mesa/) · [`thermamesa.co`](https://thermamesa.co) |
| Genome Basin | `76 sq mi` | `14.8 mi` | `0.80x` | `8` | Aurora, Glendale, Cherry Hills Village | [`/regions/genome-basin/`](https://coloradostartups.org/regions/genome-basin/) · [`genomebasin.co`](https://genomebasin.co) |

## 🎓 Volunteer Track (Option 1 + 30 Unified Seats, Live `9053bbe2`)

| Order | Course | Time | Credential | Link |
| ---: | --- | ---: | --- | --- |
| `1` | Career Essentials in Generative AI (Microsoft & LinkedIn) | `4 hr` | LinkedIn Certificate | [Course](https://www.linkedin.com/learning/paths/career-essentials-in-generative-ai-by-microsoft-and-linkedin) |
| `2` | Hugging Face MCP Course: Unit 1 (Fundamentals) | `3 hr` | Hugging Face Certificate | [Course](https://huggingface.co/learn/mcp-course/unit1/introduction) |
| `3` | Introduction to MCP Server | `35 min` | Microsoft Learn Module | [Course](https://learn.microsoft.com/en-us/training/modules/mcp-server/) |
| `4` | Contribute to an open-source project on GitHub | `27 min` | Microsoft Learn Module | [Course](https://learn.microsoft.com/en-us/training/modules/contribute-open-source/) |

| Seat Group | Seats (`30` Total, `0` Mailto) | Intake Path |
| --- | --- | --- |
| Community Captains (`3`) | `LinkedIn Network Captain`, `Slack Basecamp Captain`, `Statewide Community Captain` | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| Regional Connectors (`6`) | `Photon Mountain`, `Space Peak`, `Fusion Canyon`, `Genome Basin`, `Aero Plateau`, `Therma Mesa` | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| City Hosts (`15`, `<= 2 words + Host`, `2-3`/region) | Boulder, Denver, Golden · Downtown Springs, North Springs, South Springs · Fort Collins, Loveland, Windsor · Aurora, Glendale · Centennial, Lone Tree · Bayfield, Durango | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| Public Repo Maintainers (`6`) | `Events`, `Investors`, `Perks`, `Resources`, `Startups`, `Website` | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |

## 🔌 Named MCP Keepers

| Keeper | Endpoint | Repo | Scope |
| --- | --- | --- | --- |
| Eventus | `/mcp/eventus` | [`Colorado-Startups/events`](https://github.com/Colorado-Startups/events) | Startup events & 3-calendar ICS feeds |
| Resourcus | `/mcp/resourcus` | [`Colorado-Startups/resources`](https://github.com/Colorado-Startups/resources) | 10-category resources & founder paths |
| Perkus | `/mcp/perkus` | [`Colorado-Startups/startup-credits`](https://github.com/Colorado-Startups/startup-credits) | Startup credits, perks & trap checks |
| Ascendus | `/mcp/ascendus` | [`Colorado-Startups/startup-leaderboard`](https://github.com/Colorado-Startups/startup-leaderboard) | Colorado startup profiles & Fan Favorites |
| Venturus | `/mcp/venturus` | [`Colorado-Startups/investor-leaderboard`](https://github.com/Colorado-Startups/investor-leaderboard) | Colorado investors & Fan Favorites |

## 🎯 Project Board `#13` (`84` Items: `11` Active `P0` to `P3` Above `73` `Done`)

| Order | Priority | Column | Item | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P0` | `Next` | [`#161`](https://github.com/Colorado-Startups/website/issues/161) | Verify & keep `/leaderboard/` LCP `< 2.5 s` |
| `2` | `P1` | `Next` | Draft Card | Interactive district HUD (RTS/Civ layer + Guildalf [Board `#30`](https://github.com/orgs/Colorado-Startups/projects/30)) |
| `3` | `P2` | `Next` | [`#226`](https://github.com/Colorado-Startups/website/issues/226) | Enable DNSSEC on Cloudflare Registrar for `coloradostartups.org` |
| `4` | `P2` | `Next` | [`#169`](https://github.com/Colorado-Startups/website/issues/169) | Out-of-footprint outposts (Grand Junction Western Slope) & post-launch tracking (`30` seats) |
| `5` | `P2` | `Next` | [`#164`](https://github.com/Colorado-Startups/website/issues/164) | Extend `/leaderboard/nominate/` to 3-yr revenue & funding |
| `6` | `P2` | `Next` | [`#57`](https://github.com/Colorado-Startups/website/issues/57) | Measure post-launch AI findability baseline |
| `7` | `P2` | `Ideas` | [`#232`](https://github.com/Colorado-Startups/website/issues/232) | Open `/webseidon-app/` checkout links after store approval |
| `8` | `P2` | `Ideas` | [`#243`](https://github.com/Colorado-Startups/website/issues/243) | Open `/guildalf-app/` checkout links after store approval |
| `9` | `P2` | `Ideas` | [`#249`](https://github.com/Colorado-Startups/website/issues/249) | Open `/perkules-app/` checkout links after store approval |
| `10` | `P2` | `Ideas` | [`#191`](https://github.com/Colorado-Startups/website/issues/191) | Delivery Worker unlock endpoint for Flathub Linken Pro |
| `11` | `P3` | `Ideas` | [`#210`](https://github.com/Colorado-Startups/website/issues/210) | Activate live IndexNow ping (`INDEXNOW_KEY`) |
| `12+` | `P1` | `Done` | [`Project #13`](https://github.com/orgs/Colorado-Startups/projects/13) | Top `Done`: `PR #260`, `#258` (`PR #259`), `PR #255`, `PR #254`, `PR #261`, `#192`, `#167` (`73` completed) |

## 🐛 GitHub Issues (Errors, Bug Fixes & Quick Fixes, Ordered `P0` to `P3`)

| Order | Priority | State | Issue | Action |
| ---: | :---: | --- | --- | --- |
| `1` | `P0` | `Open` | [`#161`](https://github.com/Colorado-Startups/website/issues/161) | Verify & keep `/leaderboard/` LCP `< 2.5 s` |
| `2` | `P2` | `Open` | [`#226`](https://github.com/Colorado-Startups/website/issues/226) | Enable DNSSEC for `coloradostartups.org` on Cloudflare Registrar |
| `3` | `P2` | `Open` | [`#57`](https://github.com/Colorado-Startups/website/issues/57) | Run 40-prompt AI findability follow-up measurement |
| `4` | `P3` | `Open` | [`#262`](https://github.com/Colorado-Startups/website/issues/262) | Assert all `4` Fusion Canyon cities including Greeley in `site/e2e/colorado-map.spec.ts` |
| `5` | `P3` | `Open` | [`#263`](https://github.com/Colorado-Startups/website/issues/263) | Sync upstream Brand `brand.json` & volunteer-kit `positions/geo.yaml` for `4`-city Fusion Canyon |
| `6` | `Done` | `Closed` | [Closed issues](https://github.com/Colorado-Startups/website/issues?q=is%3Aissue+is%3Aclosed) | Completed fixes including `#258` (`PR #259`), `#167`, `#192`, `#218` to `#220`, `#223`, `#225`, `#230`, `#231`, `#245`, `#247` |

## ✅ Shipped Milestones

| Milestone | PRs / Issues | Outcome |
| --- | --- | --- |
| Space Peak (`93 sq mi`) Loop | [`PR #259`](https://github.com/Colorado-Startups/website/pull/259) (`a5dfeb7`, closes `#258`) | Smoothed Space Peak loop via `Northgate Blvd`, `CO-83`, `CO-21`, and `CO-16` (`93 sq mi`, `0.98x` SV, `5` roads) |
| README Team & Guildalf Sync | [`PR #261`](https://github.com/Colorado-Startups/website/pull/261) (`7884776`) | Synced `README.md` Team row (`30` seats + `3` keepers) and Mermaid/Worker table (`Guildalf`, id `communitas`) |
| Therma Mesa (`98 sq mi`) & Ignacio | [`PR #260`](https://github.com/Colorado-Startups/website/pull/260) (`73c9f09`) | Expanded Therma Mesa east of Bayfield to Ignacio (`98 sq mi`, `1.03x` SV, `8` roads, `21.8 mi` span) |
| Photon Mountain I-70 Bus Loop | [`PR #255`](https://github.com/Colorado-Startups/website/pull/255) (`a1bd813`) | Adjusted Photon Mountain loop to North Broadway and W Colfax (`I-70 Bus`, `92 sq mi`, `9` roads) |
| Fusion Canyon (`98 sq mi`) & Greeley | [`PR #254`](https://github.com/Colorado-Startups/website/pull/254) (`f5a4ae8a`) | Expanded Fusion Canyon via `US-34 Bus` and `US-85` to include Greeley (`98 sq mi`, `8` roads) and synced `loadGeo()` core cities |
| Brand `v5.4.0` & Live D1 Investor Tiers | [`PR #253`](https://github.com/Colorado-Startups/website/pull/253) (`d9d07ab`, `#167`) | Published `Assistwen` + `Perkules` on `/agents/`, 5-tier VC rating rubric, and `/mcp/venturus` D1 aggregation |
| `CC0 1.0` Open Data & Map Test | [`PR #252`](https://github.com/Colorado-Startups/website/pull/252) (`80845ab`, `#192`, `#220`) | Switched Startup Resources open data (`/data/*.json`) to `CC0 1.0` and tightened zoomed map bounds |
| Brand `v5.3.2` & `30` Unified Seats | [`PR #251`](https://github.com/Colorado-Startups/website/pull/251), [`PR #250`](https://github.com/Colorado-Startups/website/pull/250), [`PR #242`](https://github.com/Colorado-Startups/website/pull/242) | Unified `Communitas` copy under **Guildalf**, added `Perks Maintainer` (`30/30`), and retired `mailto` apply links |
| 5-Tab IA, Keepers & Store Previews | `PR #233` to `PR #248` | Launched `/mcp` + `5` keepers, `Guildalf` forum, Region Games `L0-L5`, and unlisted Mac/MS store previews |

## 📚 Canonical Docs

| Need | Go to |
| --- | --- |
| Overview & setup | [`README.md`](https://github.com/Colorado-Startups/website#readme) |
| Roadmap | [`ROADMAP.md`](https://github.com/Colorado-Startups/website/blob/main/ROADMAP.md) |
| Project board `#13` | [`Project #13`](https://github.com/orgs/Colorado-Startups/projects/13) |
| Support & ideas | [`SUPPORT.md`](https://github.com/Colorado-Startups/website/blob/main/SUPPORT.md) |
| Geo methodology | [`data/geo/README.md`](https://github.com/Colorado-Startups/website/blob/main/data/geo/README.md) |
| Quality & speed | [`colorado-startups.github.io/website/`](https://colorado-startups.github.io/website/) |
