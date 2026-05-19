# SPCTR Creator Portal, May 19 Pilot Session Mockups

Self-contained static gallery for the redesigned creator-app mockups. Drop PNGs into the matching subfolders and push to a GitHub repo with Pages enabled to get a public URL to share in `#may19-session-notes`.

## Folder structure

```
.
├── index.html          gallery page, no build step, opens directly in any browser
├── desktop/            6 desktop mockup PNGs go here
│   ├── 01-calendar.png
│   ├── 02-deliverables.png
│   ├── 03-coach.png
│   ├── 04-analytics.png
│   ├── 05-media-kit.png
│   └── 06-challenges.png
├── mobile/             3 mobile mockup PNGs go here
│   ├── 01-calendar.png
│   ├── 02-coach.png
│   └── 03-briefs.png
└── foil/               3 Phase 3 Calendar-foil variants (from /design-shotgun)
    ├── variant-A.png
    ├── variant-B.png
    └── variant-C.png
```

The gallery shows a "drop your X mockup PNG here" placeholder for any image that's missing, so you can preview as you fill it in.

## Local preview

```bash
cd ~/may19-mockups-gallery
python3 -m http.server 8000
```

Open http://localhost:8000 in a browser. Done.

## Push to a GitHub repo (the user-facing share URL)

1. Make a new public repo (in the GitHub web UI, click `+ → New repository`, name it something like `spctr-may19-mockups`, check Public, don't initialize with README).
2. From this folder:

```bash
cd ~/may19-mockups-gallery
git init
git add .
git commit -m "spctr: may19 pilot session mockup gallery"
git branch -M main
git remote add origin https://github.com/<your-username>/spctr-may19-mockups.git
git push -u origin main
```

3. In the GitHub web UI for the new repo, go to `Settings → Pages`. Under `Source`, pick `Deploy from a branch`. Branch: `main`, folder: `/ (root)`. Save.
4. Wait ~1-2 minutes for the first deploy. Your URL will be:

```
https://<your-username>.github.io/spctr-may19-mockups/
```

5. Paste that URL into `#may19-session-notes` at the start of Phase 2.

## Filling in the mockups

### Six desktop screens (the redesigned IA you've already mocked)

Export each of the 6 desktop screens you sent me earlier as a PNG. Drop into `desktop/` with the matching filename:

- `desktop/01-calendar.png`
- `desktop/02-deliverables.png`
- `desktop/03-coach.png`
- `desktop/04-analytics.png`
- `desktop/05-media-kit.png`
- `desktop/06-challenges.png`

Recommended dimensions: 1920x1200 or whatever your source design tool exports natively. The gallery scales them to fit.

### Three mobile screens (also already mocked)

Drop into `mobile/`:

- `mobile/01-calendar.png`
- `mobile/02-coach.png`
- `mobile/03-briefs.png`

### Three foil variants (Calendar alternatives for Phase 3 Part B)

These come from `/design-shotgun`. They generate AUTOMATICALLY after you verify your OpenAI organization at https://platform.openai.com/settings/organization (one-time setup, wait ~15 min for propagation), then Claude re-runs the shotgun and drops the PNGs in.

If you don't want to verify the OpenAI org tonight, skip the foil variants. The session works without them, Phase 3 Part B just doesn't run.

## In-session usage

- At the start of Phase 2 (02:00 tomorrow), post the gallery URL in `#may19-session-notes`.
- For each surface walkthrough (Calendar, Deliverables, Coach, Analytics, Media Kit, Challenges), also drop the matching PNG as a Discord attachment for fast mobile viewing.
- At the start of Phase 3 (03:45 tomorrow), post the mobile mockup PNGs as Discord attachments + reference the foil section of the gallery if you generated it.

Everything else stays in the playbook + question battery + discord-posts file.
