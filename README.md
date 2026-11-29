# SPL Player Rating System

Internal tool of the Player Recruitment Department, Saudi Pro League. It rates players by role in SPL terms and checks whether PACE-funded foreign signings would improve the club that requests them.

**Confidential.** Keep this repository private and serve the site only behind a login (see below).

## What's in here

| Path | Contents |
|---|---|
| `index.html` | The whole app (layout, logic and the small reference data: leagues, flags, club logos for SPL clubs). |
| `data/pos_*.json` | Ratings for each position group: GK, CB, FB, DM, CM, AM, WG, ST. |
| `data/people.json` | Player details from Transfermarkt (name, nationality, club, contract, height, foot). |
| `portraits/0.json … 63.json` | Player photos, split into 64 files and loaded on demand. |
| `crests/0.json … 15.json` | Club crests, split into 16 files and loaded on demand. |
| `_headers` | Response headers: no search indexing, data files not cached. |
| `wrangler.jsonc` | Cloudflare Workers config: serves this folder as static files, `workers.dev` address on, preview URLs off. |
| `.assetsignore` | Repo files that are not published to the site. |

It is a static site: there is no server code and no build step.

## Hosting (Cloudflare Workers)

The site runs as a Cloudflare Worker named `spl-player-rating-system`, connected to this repository:

- Address: https://spl-player-rating-system.sanjay-arulchelvam.workers.dev
- Every push to `main` rebuilds and redeploys automatically (about a minute). Progress shows under the Worker's Deployments tab.

## Login (Cloudflare Access)

Zero Trust → Access controls → Applications → **SPL Player Rating System** (self-hosted).

- Destination: the Worker `spl-player-rating-system`, production and preview URLs.
- Policy **SPL Staff** (Allow): only the people or email domain listed there can sign in. Edit this policy to give or remove access.
- Login: One-time PIN (a code sent to the person's email). Sessions last 24 hours.

Do not remove the Access application or turn off the policy while the `workers.dev` address is on.

## Running it locally

Browsers block the app from loading its data files when `index.html` is opened directly, so serve the folder instead:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

## Updating

- New ratings or players: replace the relevant `data/*.json` files (and `portraits/` or `crests/` shards if photos or clubs changed), then commit and push.
- Settings changed in the app's Settings page are saved in each user's own browser and do not change the files here.
