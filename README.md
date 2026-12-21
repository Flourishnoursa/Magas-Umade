![logo](logo.png)

# مگس اومده! پنکه کجاست؟

A first-person, PS1-style wave shooter in Persian: hold a desk fan and blow flies, mosquitoes, cockroaches, ants and bosses out of the living room.

- **Modes:** Golabi (very easy, auto-aim and auto-fire, not ranked) and Ranked (hardest, scores go to the ranking)
- **Ranking:** shared online when played inside Claude; on other sites (itch.io) it is stored on the player's device
- **Upgrades** between waves, boss fights every 5 waves

- `game/` – the playable build (`index.html` + Ray font files)
- `.github/workflows/itch.yml` – uploads `game/` to itch.io with butler on every push to `main`

## Setup for itch.io
1. Create the game page on itch.io once (Kind of project: HTML).
2. Add the repository secret `BUTLER_API_KEY` (itch.io → Settings → API keys).
3. `ITCH_TARGET` in `.github/workflows/itch.yml` is set to `tow7xtra/magas-umade` (https://tow7xtra.itch.io/magas-umade).
4. After the first upload, tick “This file will be played in the browser” on the itch.io edit page.

Font: Ray. Check that your font licence allows web embedding before making the game public.
