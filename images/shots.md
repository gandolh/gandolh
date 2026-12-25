# Profile images

One 16:10 card per project, 1200×750 WebP. Every card shows invented demo data from a local copy, never a real account or
library. Make a card again when its app's own picture changes.

## The cards (2026-12-25)

Each comes from the picture in that project's `docs/images/`, taken from the app on 2026-12-25. Its `shots.md` says how.

| Card | Source | Change |
|---|---|---|
| atrium, shelfmark, lantern, almanac, gatehouse, piataro | `hero.webp` of each repo (comercial-website for piataro) | top 16:10 |
| satchel | `desktop.webp` | none |
| the-board | `board.webp` | none |
| ward | ward-auth `console-apps.webp` | top 16:10 |
| wicket, newspapper | `hero.webp`, `editor.webp` | made 16:10 with empty page at the bottom, so nothing is cut at the side |
| game-engine | `four-games.webp` | top 16:10 |
| solstice | 3D-sandbox `wall-inspector.webp` | none |
| imbatranimos | the last frame of ImbatranimOS's `desktop.gif`, at its full 1280×800 | none |
| imbatranim-apps | `docs.webp` | top 16:10 |
| orangery | `today.webp`, `plants.webp`, `today-night.webp` | three side by side on #e4ead9, cut at the bottom |
| presentation-sites | `saloon-home`, `auto-service-home`, `tractari-home`, `churchix-home` | 2×2 on #e9e6df |
| just-a-bot | `img-card.webp` | centred on #1e1f24 |

## Off the page

The cards of hackathons, mini-projects, public-resource-map, SocialEvents, sports-app and ro-housing (archived on
2026-12-14) and of Postern (retired on 2026-12-10) stay in this folder, so they can go back on unchanged.

## Making the cards

A short Pillow script crops each source to 16:10 or builds the composite, scales it to 1200 px wide with Lanczos and saves
WebP at quality 80. Keep each card under 100 KB and look at the whole set side by side before committing.
