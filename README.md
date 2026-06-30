# Sanjay Singh — Portfolio

A simple, clean, single-page portfolio website built with plain HTML, CSS, and JavaScript. No build step required.

## Files
- `index.html` — page content & structure
- `styles.css` — styling
- `script.js` — mobile nav + scroll animations

## Run locally
Just open `index.html` in your browser, or serve it:
```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a repository named **`<your-username>.github.io`** (for the root URL) or any name (for a project URL).
2. Push these files to the repo:
   ```bash
   git init
   git add .
   git commit -m "Portfolio website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` branch and `/ (root)` folder, then **Save**.
5. Your site will be live at:
   - `https://<your-username>.github.io/` (if repo is named `<your-username>.github.io`)
   - `https://<your-username>.github.io/<repo-name>/` (otherwise)

## Customize
- Update the **GitHub** and **LeetCode** links in `index.html` (search for `github.com/` and `leetcode.com/`) with your actual profile URLs.
- Edit any text directly in `index.html`.
