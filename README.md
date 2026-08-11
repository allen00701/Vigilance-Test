# The Vigilance Test

A short interactive experiment on AI trust and critical thinking. Five rounds evaluating AI-generated answers, two rounds solving the same style of problem unassisted, then a personalized report comparing the two — plus a downloadable PDF.

Live version (after you publish, see below): `https://<your-username>.github.io/<repo-name>/`

## What's in this repo

```
vigilance-test-repo/
├── index.html      ← the entire game (self-contained: HTML, CSS, JS)
└── README.md       ← this file
```

Everything runs client-side. Fonts (Fanwood Text, Raleway, League Mono — all from The League of Moveable Type / Google Fonts) and the PDF library (jsPDF) load from public CDNs at runtime. Nothing is stored or transmitted anywhere; all state lives in the visitor's browser tab.

## Publish it with GitHub Pages (free, no build step)

**Option A — using the GitHub website (no command line needed)**

1. Go to [github.com/new](https://github.com/new) and create a new repository (e.g. `vigilance-test`). Keep it **Public** — GitHub Pages on the free tier requires a public repo.
2. On the new repo's page, click **"uploading an existing file"**.
3. Drag in `index.html` and `README.md` from this folder, then commit.
4. Go to **Settings → Pages** (left sidebar).
5. Under **Build and deployment → Source**, choose **Deploy from a branch**.
6. Set **Branch** to `main` (or `master`) and folder to `/ (root)`, then **Save**.
7. Wait ~1 minute, refresh the Pages settings tab — your live link will appear at the top: `https://<your-username>.github.io/<repo-name>/`

**Option B — using git from the command line**

```bash
cd vigilance-test-repo
git init
git add .
git commit -m "Initial commit — The Vigilance Test"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then enable Pages the same way as steps 4–6 above.

## Sharing the link

Once Pages is live, `https://<your-username>.github.io/<repo-name>/` is your public link — safe to drop directly in a LinkedIn comment, since GitHub Pages serves it with no login wall.

## Making changes later

Edit `index.html` directly (it's a single file — search for the round text, colors in the `:root` CSS block, or the copy in the `ageCopy` / `industryCopy` / `painPoints` JS objects near the bottom). Commit and push again; GitHub Pages redeploys automatically within a minute or two.
