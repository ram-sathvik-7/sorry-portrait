# Publish on GitHub Pages

Use a **new personal repo** (not Nokia `TddMacPs`). Upload only this folder’s site files.

## Files to include

| File | Required |
|------|----------|
| `index.html` | Yes |
| `photo.png` | Yes (your portrait) |
| `.nojekyll` | Yes (static site hint) |
| `package.json` | No (local `npm start` only) |
| `Sorry_Portrait_Code.pdf` | No |

## Steps

1. On GitHub, click **New repository**.
   - Name: e.g. `sorry-portrait`
   - **Public**
   - Do **not** add README (you already have one locally).

2. On your machine, from this folder:

```bash
cd /var/fpwork1/sathvik/AiPods/US6/TddMacPs/sorry-portrait

git init
git add index.html photo.png .nojekyll .gitignore README.md
git commit -m "Sorry portrait site with fixed photo"

git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/sorry-portrait.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub login.

3. Enable Pages: repo **Settings → Pages**.
   - **Source**: Deploy from branch
   - **Branch**: `main` / **/(root)**
   - Save

4. Wait 1–3 minutes. Your site:

   `https://YOUR_USERNAME.github.io/sorry-portrait/`

## Change the photo later

Replace `photo.png`, commit, push:

```bash
git add photo.png
git commit -m "Update portrait photo"
git push
```

## Privacy

`photo.png` is **public** to anyone with the link.