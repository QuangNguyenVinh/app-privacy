# app-privacy

Public privacy-policy pages for my apps, served by GitHub Pages from `main` (root):

| App | URL | Source |
|---|---|---|
| Open Layout | https://quangnguyenvinh.github.io/app-privacy/open-layout/ | `open-layout/index.md` |
| LiScan | https://quangnguyenvinh.github.io/app-privacy/liscan/ | `liscan/index.md` |

LiScan's App Store listing still points at the older
[liscan-privacy](https://quangnguyenvinh.github.io/liscan-privacy/) page; keep both copies in sync until that URL is switched.

## Adding an app

1. Create `<app-slug>/index.md` starting with front matter:
   ```
   ---
   title: <App> Privacy Policy
   ---
   ```
2. Add a row to the table in `index.md`.
3. Push to `main`. Pages redeploys in about a minute, at `https://quangnguyenvinh.github.io/app-privacy/<app-slug>/`.

Each app's source policy also lives in its own repo (for Open Layout: `docs/privacy-policy.md`); copy changes here.
