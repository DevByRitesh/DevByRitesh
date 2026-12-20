# Setup

This goes into **github.com/DevByRitesh/DevByRitesh**, the special repo whose README shows on
your profile. Everything is already filled in with your details; these steps get the
auto-generated parts (stats, calendar, snake, language radar) running.

---

## 1. Replace the old README

From the unzipped folder:

```bash
git clone https://github.com/DevByRitesh/DevByRitesh.git
cd DevByRitesh
# copy everything from this folder in, including the hidden .github folder, overwriting README.md
git add -A && git commit -m "new profile readme"
git push
```

The repo must stay **public**. The SVGs load by URL, so a private repo shows broken images.

## 2. Let Actions write to the repo

Repo → **Settings** → **Actions** → **General** → **Workflow permissions** →
**Read and write permissions** → Save.

Without this the Charts and Snake workflows fail when they try to push.

## 3. Add the metrics token

`lowlighter/metrics` needs its own token; the built-in `GITHUB_TOKEN` can't read profile data.

1. https://github.com/settings/tokens → **Generate new token (classic)**
2. Scopes: **`read:user`** (add **`repo`** if you want private repos counted)
3. Copy it, then repo → **Settings** → **Secrets and variables** → **Actions** →
   **New repository secret** → name **`METRICS_TOKEN`**, paste the value

## 4. Run the workflows once

Repo → **Actions** tab → enable workflows if asked, then **Run workflow** on each:

| workflow | produces | lands in |
|---|---|---|
| **Metrics** | 3D isometric calendar, language mix, achievements | `assets/metrics.*.svg` on `main` |
| **Snake** | snake eating your contribution graph | the `output` branch |
| **Charts and cards** | both radars, stat card, project cards | `assets/radar*.svg`, `assets/card-*.svg` on `main` |

Until they've run, the calendar, snake, stat card and language radar show as broken images.
That's expected. After the first run they're on a schedule (metrics every 6h, snake every 12h,
charts daily).

---

## Customising

### Link the project cards to real repos

`assets/projects.json` drives the four cards under "selected work". Each entry has an empty
`"repo"` field. Put the exact name of a **public** repo on your account there, for example:

```json
{ "card": "placealert", "name": "PlaceAlert", "repo": "PlaceAlert", ... }
```

On the next workflow run that card swaps its stack chips for live language, stars and forks.
Leave `"card"` alone: it's the file name the README points at.

To make a card clickable, wrap its `<picture>` in the README with
`<a href="https://github.com/DevByRitesh/REPO_NAME"> … </a>`.

### The skill radar

Edit `assets/skills.json` (values 0-100, self-rated, 5-8 axes) and push. The starting numbers
are a guess from your resume, so adjust them.

The second radar is built from real language byte counts across your public repos and needs no
editing. `--exclude` and `--curve` in `.github/workflows/radar.yml` tune it.

### The portrait

Made from `assets/me.png`, your photo with the background removed and the shadows lifted
(otherwise your dark hair and shirt vanish on GitHub's dark theme). To regenerate or try a new photo
(background removed, saved as a transparent PNG):

```bash
pip install pillow numpy
python scripts/dotify.py assets/me.png -o assets/portrait --cols 100 --equalize --detail 0.5 --color --reveal --gamma 0.8
```

Other looks:

```bash
# green monochrome with a shimmer
python scripts/dotify.py assets/me.png -o assets/portrait --cols 88 --equalize --detail 0.5 --animate
# 0s and 1s instead of dots
python scripts/dotify.py assets/me.png -o assets/portrait --mode binary --cols 62 --equalize --detail 0.5
```

- `--equalize` matters most for faces; `--detail 0.5` restores facial structure on top.
- `--cols` is the quality/size dial: 60 chunky, 100 detailed (~300 KB), 130+ gets heavy.
- `--reveal` scans the image in row by row on load. Open `preview.html` to replay it.
- `--square --focus X,Y` crops to 1:1; `--circle` masks to a circle.

### Rebuilding locally

```bash
python scripts/radar.py --data assets/skills.json -o assets/radar
python scripts/cards.py --offline --user DevByRitesh --out assets   # project cards only
python scripts/cards.py --user DevByRitesh --out assets             # + stat card (needs internet)
```

Then open `preview.html` in a browser.

---

## If something looks broken

**Images don't load.** The repo must be public and the files pushed; paths are relative (`assets/…`).

**Metrics workflow fails.** Almost always `METRICS_TOKEN`: missing, expired, or created as a
fine-grained token instead of a classic one.

**Snake images 404.** The Snake workflow hasn't finished yet, or step 2 was skipped so it couldn't
create the `output` branch.
