# Profile images

One 16:10 card per project, 1200×750 WebP (ImbatranimOS is 960×600, the size of its source GIF).
Every card shows made-up demo data from a local copy, never a real account or library.
Re-make a card when the app's main screen changes. The crops and composites are in the script
described at the bottom.

## Paused

Six projects were archived on 2026-12-14 and are off the profile until they resume: hackathons,
mini-projects, public-resource-map, SocialEvents, sports-app and ro-housing. Their cards stay in
this folder so they can go back on unchanged.

## Retaken on 2026-11-17

These apps were redesigned on 2026-11-13 and their own repos still had older pictures, so the
cards come from fresh captures: Playwright's Chromium at 1440×900 @2x (ward at 1200×800,
sports-app as an iPhone 14), each app run from a fresh clone of `main` with its own demo recipe
(`docs/images/shots.md` in that repo).

| Card | App state | Data |
|---|---|---|
| atrium.webp | Library home, profile Default | 14 small EPUBs of public-domain classics, built for the shot with plain typeset covers (Project Gutenberg was not reachable) |
| shelfmark.webp | Library, Covers view | the repo's `docs/images/demo-seed.mjs` |
| ro-housing.webp | Listings, cropped above the sixth row | the repo's `docs/images/demo-seed.mjs` |
| sports-app.webp | Today, Plan and Progress, light theme, side by side | the generated `demo` history from the repo's shots.md |
| the-board.webp | The board with three made-up projects (`recipe-box`, `garden-planner`, `photo-archive`) and a ticket in every status | synced from scratch briefs with the `brief-board` CLI |
| ward.webp | Console, Apps, after registering the ten apps | scratch database, throwaway break-glass login |
| wicket.webp | The queue with ticket 3 running and two waiting | the repo's stand-in cloud and recipe |

## Taken from each repo's `docs/images/`

| Card | Source | Change |
|---|---|---|
| game-engine.webp | game-engine `four-games.webp` | cropped to 16:10 |
| imbatranimos.webp | ImbatranimOS `desktop.gif`, last frame | none |
| imbatranim-apps.webp | imbatranim-apps `docs.webp` | top 16:10 |
| solstice.webp | 3D-sandbox `wall-inspector.webp` | none |
| lantern.webp, almanac.webp, postern.webp, newspapper.webp | each repo's `hero.webp` (`editor.webp` for newspapper) | top 16:10 |
| satchel.webp | Satchel `desktop.webp` | none |
| socialevents.webp | SocialEvents `calendar.webp` | left 16:10 |
| piataro.webp | comercial-website `hero.webp` | top 16:10 |
| public-resource-map.webp | public-resource-map `whats-on.webp` | top 16:10. Its map hero predates the redesign and the tile servers were not reachable, so What's on stands in |
| presentation-sites.webp | presentation-sites `saloon-home`, `auto-service-home`, `tractari-home`, `churchix-home` | 2×2 grid on #e9e6df |
| just-a-bot.webp | just-a-bot `img-card.webp` | centred on #1e1f24 |
| hackathons.webp | hackathons `nutrisha-home.webp` | left 16:10 |
| mini-projects.webp | mini-projects `git-helper-ui.webp` | left 16:10 |

## Making the cards

A short Pillow script crops each source to 16:10 (or builds the composite on a 2400×1500 canvas),
scales it to 1200 px wide with Lanczos and saves WebP at quality 80. Keep each card under 100 KB
and look at the whole set side by side before committing, so no card is much darker or busier
than its neighbours.
