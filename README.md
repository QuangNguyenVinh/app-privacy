# app-privacy

Public privacy-policy pages for my apps, served by GitHub Pages from `main` (root):

| App | URL | Source |
|---|---|---|
| Open Layout | https://quangnguyenvinh.github.io/app-privacy/open-layout/ | `open-layout/index.md` |
| LiScan | https://quangnguyenvinh.github.io/app-privacy/liscan/ | `liscan/index.md` |
| Wordsnap | https://quangnguyenvinh.github.io/app-privacy/wordsnap/ | `wordsnap/index.md` (source: p2f repo `docs/privacy-policy.md`) |
| SHIFT | https://quangnguyenvinh.github.io/app-privacy/shift/ | `shift/index.md` (source: shift repo `docs/release/PRIVACY_POLICY.md`) |

LiScan's App Store listing uses the URL above (since version 1.1). The older
[liscan-privacy](https://quangnguyenvinh.github.io/liscan-privacy/) page is no longer used.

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
