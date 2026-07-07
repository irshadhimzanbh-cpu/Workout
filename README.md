# Six-Day Reset

Beginner Fat-Loss & Shape Program. Powered by **Irshad HimZan** © 2026.

This is a plain static site — just `index.html` + a few icon images. No build tools, no Xcode,
no npm needed. Host it free on GitHub Pages, then add it to your iPhone home screen from Safari.

## Files
```
index.html       ← the app
manifest.json    ← lets it install as a home-screen app
icon-180.png     ← home screen icon (iOS)
icon-192.png     ← icon (Android/other)
icon-512.png     ← icon (Android/other, large)
favicon-32.png   ← browser tab icon
```

## 1. Create the GitHub repo
1. Go to github.com → **New repository**
2. Name it (e.g. `six-day-reset`) → set to **Public** (required for free GitHub Pages) → **Create repository**

## 2. Upload these files
Easiest way, no git command line needed:
1. On the new repo's page, click **Add file → Upload files**
2. Drag in all the files from this folder (`index.html`, `manifest.json`, and the 4 PNGs)
3. Click **Commit changes**

(Or, if you prefer the command line, from inside this folder:)
```bash
git init
git add .
git commit -m "Six-Day Reset"
git branch -M main
git remote add origin https://github.com/<your-username>/six-day-reset.git
git push -u origin main
```

## 3. Turn on GitHub Pages
1. In the repo, go to **Settings → Pages**
2. Under **Build and deployment → Source**, choose **Deploy from a branch**
3. Branch: **main**, folder: **/ (root)** → **Save**
4. Wait 1–2 minutes, then refresh — GitHub shows your live URL, something like:
   `https://<your-username>.github.io/six-day-reset/`

## 4. Add it to your iPhone home screen
1. Open that URL in **Safari** on your iPhone
2. Tap the **Share** icon (square with an arrow) in the toolbar
3. Scroll down and tap **Add to Home Screen**
4. Confirm the name → tap **Add**

It now sits on your home screen with the custom "IH" icon, opens full-screen with no Safari
address bar, and shows the opening quote screen every time you launch it.

## Updating it later
Just edit `index.html` and re-upload it (or `git add . && git commit && git push` if using the
command line) — GitHub Pages redeploys automatically within a minute or two. No reinstall needed
on the phone.
