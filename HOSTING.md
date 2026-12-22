# Host your Sorry portrait (fixed photo)

The site is **static**: `index.html`, `photo.jpg`, and optional `package.json` for local preview only.

Your portrait is **`photo.jpg`** in this folder. Replace that file (same name) to change the hosted picture. Visitors get the portrait on load; **Choose a photo** still overrides locally in the browser only.

Random “sorry” phrases appear every few seconds (not tied to the mouse). Hover still adds colour on the portrait.

---

## Option A — GitHub Pages (free, public URL)

1. Create a **new GitHub repo** (e.g. `sorry-portrait`) — do not use the Nokia `TddMacPs` repo for personal hosting.
2. Copy everything in this folder into the repo root:
   - `index.html`
   - `photo.jpg`
   - `README.md` (optional)
3. Commit and push.
4. On GitHub: **Settings → Pages → Build and deployment → Source**: Deploy from branch **main**, folder **/ (root)**.
5. After a minute, open `https://<your-username>.github.io/sorry-portrait/`

**Custom photo via URL** (if you add another image to the repo):

`https://<your-username>.github.io/sorry-portrait/?photo=other.jpg`

---

## Option B — Netlify Drop (fastest, no git)

1. Zip this folder (`index.html` + `photo.jpg`).
2. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop) and drag the zip.
3. Netlify gives you a URL like `https://random-name.netlify.app`.

---

## Option C — Cloudflare Pages

1. Connect a GitHub repo (same contents as Option A), or upload via Wrangler/Pages dashboard.
2. **Build command**: leave empty. **Output directory**: `/` (root).

---

## Local preview (before hosting)

```bash
cd sorry-portrait
npm start
```

Open [http://localhost:5173](http://localhost:5173).

---

## Privacy note

`photo.jpg` will be **public** on any of these hosts. Use a photo you are comfortable sharing on the internet.