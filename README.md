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
| `_headers` | Cloudflare Pages headers: no search indexing, data files not cached. |

It is a static site: there is no server code and no build step.

## Hosting (Cloudflare Pages)

1. Workers & Pages → Create → Pages → Connect to Git → choose this repository.
2. Build settings: framework **None**, build command **empty**, output directory **/**.
3. Every push to `main` redeploys the site automatically.

## Login (Cloudflare Access)

Zero Trust → Access → Applications → Add a self-hosted application for the `*.pages.dev` address (and `*.<project>.pages.dev` for preview builds), with a policy that allows only approved emails or the SPL email domain, using One-time PIN login.

## Running it locally

Browsers block the app from loading its data files when `index.html` is opened directly, so serve the folder instead:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

## Updating

- New ratings or players: replace the relevant `data/*.json` files (and `portraits/` or `crests/` shards if photos or clubs changed), then commit and push.
- Settings changed in the app's Settings page are saved in each user's own browser and do not change the files here.
