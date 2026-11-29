# Scribble Museum — GitHub Pages Download Site

This folder is a self-contained static website ready for **GitHub Pages** with one-click download buttons wired to **GitHub Releases** (so your 100+ MB platform zips are hosted free on GitHub's CDN with no 100 MB git file limit).

## How to Publish (4 Steps)

1. **Create a public GitHub repository** (for example `yourname/scribble-museum`).
2. **Set your repo name once** in `index.html`:
   - Open `index.html`, find `const GITHUB_REPO = "YOUR_USERNAME/scribble-museum";`, and replace it with your real `username/repo`.
3. **Push the contents of this `site/` folder** to your repository's `main` branch (or `docs/` folder), then enable **Settings → Pages → Deploy from a branch**.
4. **Create a GitHub Release** (e.g. tag `v0.76.1`) and upload your 3 platform zips with these exact filenames:
   - `ScribbleMuseum-Windows.zip`
   - `ScribbleMuseum-macOS.zip`
   - `ScribbleMuseum-SteamFrame-LinuxARM64.zip`

Every button on the page points to `/releases/latest/download/<filename>`, so whenever you publish a new GitHub Release, the one-click download buttons automatically serve the newest version without editing `index.html`.
