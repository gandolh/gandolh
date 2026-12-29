# Profile images

One 16:10 card per project: a 1200×750 WebP under 100 KB, or an 800×500 GIF where the thing moves. Every card shows
invented demo data, books in the public domain or an app's own content, never a real account.

## How they were made (2026-12-29)

Each app was installed and run from its `main` of that day in a cloud container, then captured with Playwright and
Chromium at 1280×800, scale 2, with the browser in English and on Bucharest time unless the table says otherwise. The
demo data comes from the seed that each repo's own `docs/images/shots.md` describes.

| Card | Shows | Different from the above |
|---|---|---|
| game-engine.gif | Farm Valley, Citadel, Hollow and MateQuest playing, 2×2 | Farm Valley seed `0xc0ffee`, Citadel `?cozy`, Hollow seed 42 at 1x from year 18, MateQuest `?seed=1`. 30 frames each at 4 a second, 80 colours |
| farm-valley.gif | Pip's island, the clock and the Farmers panel | Seed `0xc0ffee` at 4x, day 0 from 12:41 PM. 1440×900 at scale 1, cut to 1040×650 at x 400, y 0. 30 frames at 5 a second. The background is the median of all frames, and a pixel differs from it only by more than 36 of 255, which keeps the water still and the file small |
| solstice.webp | The wall W-02 in the inspector | 1440×900 |
| design-study.gif | The front page in ten of the 19 styles | Scale 1. Bento, NeoBrutalism, Painterly Anime, Swiss, Pixel, Glassmorphism, Maximalism, Claymorphism, Skeuomorphism, Y2K; 1.5 seconds each |
| watch.gif | The movement from the first screen of `sites/tavi` | Scale 1. Clip at x 440, y 104, 840×566, widened with the page's colour. Playwright's clock stepped by 83 ms, 48 frames at 12.5 a second |
| piataro.webp | Mercatus's listings | |
| imbatranimos.webp | Firefox beside a Terminal | From the built container, with Firefox installed through Settings |
| imbatranim-apps.webp | Docs over Sheets | Same container, Office installed from the Marketplace |
| prism-rust.webp | The Play screen | The real window, 2560×1600 under Xvfb, with invented installations |
| oriel.webp | The garden session | Dark, with the demo sessions from that repo's `shots.md` |
| atrium, shelfmark, lantern, almanac | The first screen after signing in | |
| satchel.webp | A group chat | 1440×900 |
| orangery.webp | Today, Plants, and Today at night | Three phone screens on `#e4ead9` |
| presentation-sites.webp | Salon, garage, towing, parish | 2×2 on `#e9e6df` |
| newspapper.webp | The editor | 1480×800, cut at the right |
| just-a-bot.webp | What `/img card` draws | The bot's own renderer, centred on `#1e1f24` |
| ward, gatehouse | The Apps page of the console, the front page | |
| wicket.webp | The queue with one call running and two waiting | 1200×750 |
| the-board.gif | Agents walking to their rooms on the Rooms page | 11 seconds |

Stills are cut to 16:10, scaled to 1200 px with Lanczos and saved as WebP at quality 80. Look at the whole set side by
side before committing. Make a card again when its app's own screen changes.

## Off the page

The cards of hackathons, mini-projects, public-resource-map, SocialEvents, sports-app and ro-housing (archived on
2026-12-14) and of Postern (retired on 2026-12-10) stay in this folder, so they can go back on unchanged.
