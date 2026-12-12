# 🏔️ Colorado Startups Website Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  HUB["5 Public Hubs + 6 Regions (&lt; 100 sq mi)"] --> SITE["Colorado-Startups/website<br/>Astro + Single Worker (4ebea4e)"]
  SITE --> WEB["Static Site + Open Data<br/>/regions/ · /leaderboard/ · /investors/<br/>/ecosystem-canvas/ · /perks/ · /event-calendar/"]
  SITE --> VOL["30 Unified Volunteer Seats<br/>4 Free Courses · 8 hr 2 min · $0 · 0 mailto Seats"]
  SITE --> MCP["9 MCP Endpoints<br/>/mcp + 8 Keepers · SEP-2127 · AI Catalog 0.9"]
  SITE --> GEO["GEO + SEO<br/>Markdown for Agents · /llms-full.txt · JSON-LD"]
```

[![Map of Colorado with six regions under 100 sq mi](https://coloradostartups.org/maps/colorado.svg?v=6-regions)](https://coloradostartups.org/regions/)

## 📊 KPIs & Architecture

| Metric | State |
| --- | --- |
| Live host | [`coloradostartups.org`](https://coloradostartups.org) (`$0` extra spend) |
| Static & previews | `/data/*.json` (`CC0 1.0`) + `/agents/` + `/calendriel-app/` (`#269`), `/leaderbeard-app/` (`#283`, MS `9P7JGK30560N`, Linux `v1.0.0`), `/sponsor-leaderboard/` (`#278`), `/linken-app/` (`#282`: `$99` Mac & MS, `$0` Linux OSS `linken`, 14 AI hosts), `/webseidon-app/` (`#270`; MS `9P6PWGXGTVGG`, MCP `io.github.Colorado-Startups/webseidon` active), `/guildalf-app/`, `/assistwen-app/`, `/perkules-app/` (`9N40BR42MJND`), `/legallas-app/`, `/resourzeus-app/` (`#279`, `#286`; MS `9NC58FVRGBF2`, Linux `v1.0.0`) (`noindex`) |
| Volunteer track | Option `1` (`4` free courses, `8 hr 2 min`, `$0`, `30/30` seats unified on `/get-involved/apply/`) |
| Six regions | `< 100 sq mi` each (`MAX_AREA_SQ_MI = 100`, `0.97x` to `1.03x` Silicon Valley) |
| MCP & AI surface | `/mcp` umbrella + `8` named endpoints (`eventus`, `resourcus`, `perkus`, `ascendus`, `venturus`, `sponsorus`, `calendriel`, `leaderbeard`) · `ai-catalog.json` (`0.9`) · `server-card` (`SEP-2127`) · Markdown for Agents |
| Latest PRs | [`#289`](https://github.com/Colorado-Startups/website/pull/289) (`linken-app` `releases/latest`) · [`#286`](https://github.com/Colorado-Startups/website/pull/286) (`resourzeus-app`) · [`#285`](https://github.com/Colorado-Startups/website/pull/285) (`sync-hub.mjs` zero-PAT Pages sync) · [`#283`](https://github.com/Colorado-Startups/website/pull/283) (`leaderbeard-app` + `/mcp/leaderbeard` `1.0.1`) · [`#282`](https://github.com/Colorado-Startups/website/pull/282) (`linken-app`) · [`#280`](https://github.com/Colorado-Startups/website/pull/280) (`Calendriel` on `/agents/`) · [`#279`](https://github.com/Colorado-Startups/website/pull/279) · [`#278`](https://github.com/Colorado-Startups/website/pull/278) (`sponsor-leaderboard`) · [`#270`](https://github.com/Colorado-Startups/website/pull/270) · [`#268`](https://github.com/Colorado-Startups/website/pull/268) |

## 🗺️ Six Regions (`< 100 sq mi`, `4ebea4e`)

| Region | Area | Span | vs Silicon Valley | Roads | Scale (10 sq mi/▇) | Core Cities | Live Surface |
| --- | ---: | ---: | ---: | ---: | --- | --- | --- |
| Photon Mountain | `92 sq mi` | `27.3 mi` | `0.97x` | `9` | `▇▇▇▇▇▇▇▇▇` | Boulder, Golden, Arvada, Denver | [`/regions/photon-mountain/`](https://coloradostartups.org/regions/photon-mountain/) · [`photonmountain.co`](https://photonmountain.co) |
| Space Peak | `93 sq mi` | `22.7 mi` | `0.98x` | `5` | `▇▇▇▇▇▇▇▇▇` | Colorado Springs, Fountain | [`/regions/space-peak/`](https://coloradostartups.org/regions/space-peak/) · [`spacepeak.co`](https://spacepeak.co) |
| Genome Basin | `95 sq mi` | `14.6 mi` | `1.00x` | `8` | `▇▇▇▇▇▇▇▇▇▇` | Aurora, Glendale, Cherry Hills Village | [`/regions/genome-basin/`](https://coloradostartups.org/regions/genome-basin/) · [`genomebasin.co`](https://genomebasin.co) |
| Aero Plateau | `98 sq mi` | `15.5 mi` | `1.03x` | `4` | `▇▇▇▇▇▇▇▇▇▇` | Centennial, Lone Tree, Greenwood Village | [`/regions/aero-plateau/`](https://coloradostartups.org/regions/aero-plateau/) · [`aeroplateau.co`](https://aeroplateau.co) |
| Fusion Canyon | `98 sq mi` | `24.9 mi` | `1.03x` | `8` | `▇▇▇▇▇▇▇▇▇▇` | Fort Collins, Loveland, Windsor, Greeley | [`/regions/fusion-canyon/`](https://coloradostartups.org/regions/fusion-canyon/) · [`fusioncanyon.co`](https://fusioncanyon.co) |
| Therma Mesa | `98 sq mi` | `21.8 mi` | `1.03x` | `8` | `▇▇▇▇▇▇▇▇▇▇` | Durango, Bayfield, Ignacio | [`/regions/therma-mesa/`](https://coloradostartups.org/regions/therma-mesa/) · [`thermamesa.co`](https://thermamesa.co) |

## 🎓 Volunteer Track (`30/30` Seats) & Keepers

| Seat Group / Track | Details | Link |
| --- | --- | --- |
| Option `1` (`8 hr 2 min`, `$0`) | [MS/LinkedIn GenAI](https://www.linkedin.com/learning/paths/career-essentials-in-generative-ai-by-microsoft-and-linkedin) (`4 hr`) · [HF MCP Unit 1](https://huggingface.co/learn/mcp-course/unit1/introduction) (`3 hr`) · [MS MCP Server](https://learn.microsoft.com/en-us/training/modules/mcp-server/) (`35 min`) · [MS Contribute OSS](https://learn.microsoft.com/en-us/training/modules/contribute-open-source/) (`27 min`) | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| Community Captains (`3`) | `LinkedIn Network Captain`, `Slack Basecamp Captain`, `Statewide Community Captain` | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| Regional Connectors (`6`) | `Photon Mountain`, `Space Peak`, `Fusion Canyon`, `Genome Basin`, `Aero Plateau`, `Therma Mesa` | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| City Hosts (`15`) | `<= 2 words + Host`, `2-3`/region (Boulder, Denver, Golden, Springs x3, Fort Collins, Loveland, Windsor, Aurora, Glendale, Centennial, Lone Tree, Bayfield, Durango) | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |
| Repo Maintainers (`6`) | `Events`, `Investors`, `Perks`, `Resources`, `Startups`, `Website` | [`/get-involved/apply/`](https://coloradostartups.org/get-involved/apply/) |

| Keeper | Endpoint | Repo | Scope |
| --- | --- | --- | --- |
| Eventus (Calendriel alias) | `/mcp/eventus` | [`Colorado-Startups/events`](https://github.com/Colorado-Startups/events) | Compatibility alias for startup events & 3-calendar ICS feeds |
| Resourcus | `/mcp/resourcus` | [`Colorado-Startups/resources`](https://github.com/Colorado-Startups/resources) | 10-category resources & founder paths |
| Perkus | `/mcp/perkus` | [`Colorado-Startups/startup-credits`](https://github.com/Colorado-Startups/startup-credits) | Startup credits, perks & trap checks |
| Ascendus | `/mcp/ascendus` | [`Colorado-Startups/startup-leaderboard`](https://github.com/Colorado-Startups/startup-leaderboard) | Colorado startup profiles & Startup Karma |
| Venturus | `/mcp/venturus` | [`Colorado-Startups/investor-leaderboard`](https://github.com/Colorado-Startups/investor-leaderboard) | Colorado investors & Investor Karma |
| Sponsorus | `/mcp/sponsorus` | [`Colorado-Startups/sponsor-leaderboard`](https://github.com/Colorado-Startups/sponsor-leaderboard) | Colorado sponsors & Impact Karma |
| Leaderbeard | `/mcp/leaderbeard` | [`Colorado-Startups/leaderbeard`](https://github.com/Colorado-Startups/leaderbeard) | Unified Startup, Investor & Sponsor directory, Proof status & Karma |
| Calendriel | `/mcp/calendriel` | [`Colorado-Startups/events`](https://github.com/Colorado-Startups/events) | Synced Colorado ecosystem events calendar |

## 🧭 Work Routing

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  F["Features & Improvements"] --> B["Project #13<br/>9 Next · 4 Ideas · 18 Done"]
  E["Bugs, Errors & Quick Fixes"] --> I["GitHub Issues<br/>9 Open (P0 to P3) · Closed"]
```

## 🎯 [Project Board #13](https://github.com/orgs/Colorado-Startups/projects/13) (Active `P0` to `P3` Above Consolidated `Done`)

| # | Priority | Lane | Card | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P0` | `Next` | Host public `/terms/` page | Serve `coloradostartups.org/terms/` required by OpenAI plugin ZIP ([`#287`](https://github.com/Colorado-Startups/website/issues/287)) |
| `2` | `P1` | `Next` | Optional `CLOUDFLARE_DEPLOY_HOOK` | Trigger automated Workers rebuilds from 6h `events-sync` ([`#288`](https://github.com/Colorado-Startups/website/issues/288)) |
| `3` | `P1` | `Next` | Linken App live Store URLs (`/linken-app/`) | Add live Mac App Store & Microsoft Store URLs once [`linken-pro#75`](https://github.com/Colorado-Startups/linken-pro/issues/75) clears (`$0` Linux OSS points to `Colorado-Startups/linken/releases/latest`) |
| `4` | `P1` | `Next` | RTS/Civ interactive district HUD & Region Games layer | Gamification HUD across `6` regions + [Guildalf Board #30](https://github.com/orgs/Colorado-Startups/projects/30) |
| `5` | `P2` | `Next` | Leaderboard 3-yr customer revenue & capital tracks | D1 nomination extension (migrated from `#164`) |
| `6` | `P2` | `Next` | Grand Junction Western Slope outpost & seat tracking | Pair Grand Junction with Durango outpost (migrated from `#169`) |
| `7` | `P1` | `Ideas` | Flip `/resourzeus-app/` `CHECKOUT.mode` to live | Open `$99` checkout after Mac & Microsoft Store (`9NC58FVRGBF2`) certification (`resourzeus-pro#4`) |
| `8` | `P2` | `Next` | [`#290`](https://github.com/Colorado-Startups/website/issues/290) | Open `/leaderbeard-app/` checkout & Store URLs after Mac + Microsoft (`9P7JGK30560N`) approval |
| `9` | `P2` | `Ideas` | Companion App Storefronts live checkout | Unified gate for `/webseidon-app/` (`9P6PWGXGTVGG`), `/guildalf-app/`, `/assistwen-app/`, `/perkules-app/` (`#232`, `#243`, `#249`) |
| `10` | `P2` | `Ideas` | Flip `/legallas-app/` `CHECKOUT.mode` to live | Open `$99` Mac App Store & Microsoft Store checkout after Mac & Microsoft Store approval |
| `11` | `P3` | `Ideas` | SEO live IndexNow ping | Commit `site/public/<key>.txt` & configure `INDEXNOW_KEY` (`#210`) |
| `Done` | `P0` to `P2` | `Done` (`18`) | Consolidated Milestone Cards | Zero-PAT Events Pages sync (`#285`), Calendriel `/agents/` + `/calendriel-app/` (`#280`, `#269`), Leaderbeard App + `/mcp/leaderbeard` (`#283`), Sponsor Leaderboard + `/mcp/sponsorus` (`#275`/`#278`), Resourzeus App (`#279`, `#286`), Legallas `/agents/` + `/legallas-app/` (`#266`, `#267`), Linken App (`#282`), Webseidon (`#268`, `#270`), Six Regions `< 100 sq mi`, Region Games & L0 to L5, Hubs & Keepers, 30/30 Volunteers, VC 5-Tier Rubric, Guildalf Forum, Brand v5 & CC0, Companion Storefronts, Pylon Credits Tab, TLS 1.2 & `security.txt` |

## 🐛 [GitHub Issues](https://github.com/Colorado-Startups/website/issues) (Bugs, Errors & Quick Fixes, Ordered `P0` to `P3`)

| # | Priority | Type | Issue | Fix |
| ---: | :---: | :---: | --- | --- |
| `1` | `P0` | `Bug` | [`#287`](https://github.com/Colorado-Startups/website/issues/287) | Host public `/terms/` page (`coloradostartups.org/terms/`) required by OpenAI plugin ZIP |
| `2` | `P1` | `Task` | [`#288`](https://github.com/Colorado-Startups/website/issues/288) | Optional: configure `CLOUDFLARE_DEPLOY_HOOK` for 6h `events-sync` Workers rebuilds |
| `3` | `P1` | `Done` | [`#161`](https://github.com/Colorado-Startups/website/issues/161) | Fixed in [`PR #268`](https://github.com/Colorado-Startups/website/pull/268): deferred `/leaderboard/` LCP map CSS + `inlineStylesheets: "always"` |
| `4` | `P1` | `Done` | [`#264`](https://github.com/Colorado-Startups/website/issues/264) | Fixed in [`PR #268`](https://github.com/Colorado-Startups/website/pull/268): resolved `css-what` `8.1.0` Dependabot alerts |
| `5` | `P2` | `Task` | [`#226`](https://github.com/Colorado-Startups/website/issues/226) | Enable DNSSEC on Cloudflare Registrar (`paul`, 1-click) |
| `6` | `P2` | `Task` | [`#57`](https://github.com/Colorado-Startups/website/issues/57) | Record monthly `$0` AI findability baseline (`/mcp`, `8` keepers) |
| `7` | `P3` | `Task` | [`#262`](https://github.com/Colorado-Startups/website/issues/262) | Assert `4` Fusion Canyon (`+Greeley`) & `3` Therma Mesa (`+Ignacio`) cities in `colorado-map.spec.ts` |
| `8` | `P3` | `Task` | [`#263`](https://github.com/Colorado-Startups/website/issues/263) | Sync upstream Brand `brand.json` & `positions/geo.yaml` for `Greeley` & `Ignacio` |
| `Done` | `Closed` | `History` | [Closed issues](https://github.com/Colorado-Startups/website/issues?q=is%3Aissue+is%3Aclosed) | Completed bug & quick fixes (`#161`, `#264`, `#265`, `#258`, `#225`, `#223`, `#220`, `#219`, `#218`, `#205` to `#215`) |

## ✅ Shipped Milestones

| Milestone | PRs / Issues | Outcome |
| --- | --- | --- |
| Aero Plateau (`98 sq mi`) 4-Highway Loop | [`PR #257`](https://github.com/Colorado-Startups/website/pull/257) (`4ebea4e`) | Simplified Aero Plateau to `I-70 · E-470 · I-25 · I-225` (`98 sq mi`, `1.03x` SV, `4` roads) |
| Genome Basin (`95 sq mi`) Loop & `build.mjs` Fix | [`PR #256`](https://github.com/Colorado-Startups/website/pull/256) (`ad04009`, `#265`) | Expanded Genome Basin to `I-225`, `US-285`, `CO-95` & `W Colfax` (`95 sq mi`, `1.00x` SV, `8` roads) + S1630 ramps & `50 m` shared-border check |
| Space Peak (`93 sq mi`) Loop | [`PR #259`](https://github.com/Colorado-Startups/website/pull/259) (`a5dfeb7`, closes `#258`) | Smoothed Space Peak loop via Northgate Blvd, CO-83, CO-21 & CO-16 (`93 sq mi`, `0.98x` SV) |
| README Team & Guildalf Sync | [`PR #261`](https://github.com/Colorado-Startups/website/pull/261) (`7884776`) | Synced `README.md` Team row (`30` seats + `3` keepers) and Guildalf (`communitas`) Worker refs |
| Therma Mesa (`98 sq mi`) & Ignacio | [`PR #260`](https://github.com/Colorado-Startups/website/pull/260) (`73c9f09`) | Expanded Therma Mesa east of Bayfield to Ignacio (`98 sq mi`, `1.03x` SV, `8` roads) |
| Photon Mountain I-70 Bus Loop | [`PR #255`](https://github.com/Colorado-Startups/website/pull/255) (`a1bd813`) | Adjusted Photon Mountain loop to North Broadway and W Colfax (`92 sq mi`, `9` roads) |
| Fusion Canyon (`98 sq mi`) & Greeley | [`PR #254`](https://github.com/Colorado-Startups/website/pull/254) (`f5a4ae8`) | Expanded Fusion Canyon via `US-34 Bus` and `US-85` to Greeley (`98 sq mi`, `8` roads) & `loadGeo()` sync |
| Brand `v5.4.0` & Live D1 Investor Tiers | [`PR #253`](https://github.com/Colorado-Startups/website/pull/253) (`d9d07ab`, `#167`) | Published `Assistwen` + `Perkules`, 5-tier VC rating rubric & `/mcp/venturus` D1 aggregation |
| Resourzeus `/resourzeus-app/` & `/mcp/resourcus` | [`PR #279`](https://github.com/Colorado-Startups/website/pull/279) & [`PR #286`](https://github.com/Colorado-Startups/website/pull/286) | Launched `/resourzeus-app/` (`CHECKOUT = closed`), wired `9NC58FVRGBF2` & Linux `v1.0.0`, added `annotations.title` on `/mcp/resourcus` |
| Perkules `/perks/` + `/perkules-app/` Store Wiring | [`PR #281`](https://github.com/Colorado-Startups/website/pull/281) & [`PR #284`](https://github.com/Colorado-Startups/website/pull/284) | Aligned 47 programs (`/mcp/perkus`), wired Microsoft Store `9N40BR42MJND` & Linux `desktop-v1.0.0` (kept `closed` pending `perkules-pro#3/#4`) |
| Zero-PAT Events Pages Sync & Calendriel `/agents/` | [`PR #285`](https://github.com/Colorado-Startups/website/pull/285), [`PR #280`](https://github.com/Colorado-Startups/website/pull/280) | Added `scripts/events/sync-hub.mjs` Pages sync to `prebuild`, live `/mcp/calendriel` (`/mcp/eventus` alias), and Calendriel card on `/agents/` |
| Linken App `/linken-app/` Alignment | [`PR #282`](https://github.com/Colorado-Startups/website/pull/282) · [`PR #289`](https://github.com/Colorado-Startups/website/pull/289) | Aligned `/linken-app/` to Store-only `$99` Mac & Microsoft Store (15% MoR), `$0` Linux OSS (`linken` `/releases/latest`), `14` AI hosts, `3`-Adventure HUD, and `4`-Step Quests |
| Leaderbeard `/leaderbeard-app/` & `/mcp/leaderbeard` | [`PR #283`](https://github.com/Colorado-Startups/website/pull/283) | Added `/leaderbeard-app/` preview (`9P7JGK30560N`), unified `5`-tool `/mcp/leaderbeard` (`1.0.1`), and investor slug/route fixes |
| Sponsor Leaderboard `/sponsor-leaderboard/` | [`PR #278`](https://github.com/Colorado-Startups/website/pull/278) (`#275`) | Published Core-Register Sponsor Hub, `14` verified Colorado sponsors, and dual-spec `/mcp/sponsorus` keeper |
| `CC0 1.0` Data, `30` Unified Seats & 5-Tab IA | `PR #229` to `PR #252` | Switched `/data/*.json` to `CC0 1.0`, unified `30` seats (`0` mailto), launched Guildalf forum & `5` keepers |

## 📚 Canonical Docs

| Need | Go to |
| --- | --- |
| Overview & setup | [`README.md`](https://github.com/Colorado-Startups/website#readme) · [`ROADMAP.md`](https://github.com/Colorado-Startups/website/blob/main/ROADMAP.md) |
| Project board & support | [`Project #13`](https://github.com/orgs/Colorado-Startups/projects/13) · [`SUPPORT.md`](https://github.com/Colorado-Startups/website/blob/main/SUPPORT.md) |
| Geo method & Quality | [`data/geo/README.md`](https://github.com/Colorado-Startups/website/blob/main/data/geo/README.md) · [`colorado-startups.github.io/website/`](https://colorado-startups.github.io/website/) |
