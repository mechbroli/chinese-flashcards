# 中文卡片 — Deploy to GitHub Pages
### Your flashcard app will live at: `https://YOUR-USERNAME.github.io/chinese-flashcards`

---

## What's in this folder

```
index.html      ← the app itself
sw.js           ← makes it work offline (service worker)
manifest.json   ← makes it installable as an Android app
.nojekyll       ← tells GitHub Pages to serve files as-is
README.md       ← this guide
```

---

## Step-by-step: GitHub → Live App → Android Install

### Step 1 — Create a GitHub account (if you don't have one)
Go to **github.com** and sign up. Free account is fine.

---

### Step 2 — Create a new repository
1. Click the **＋** button (top right) → **New repository**
2. Name it: `chinese-flashcards`
3. Make sure it's set to **Public** ✅
4. Leave everything else as default
5. Click **Create repository**

---

### Step 3 — Upload these files
1. On your new repo page, click **"uploading an existing file"** (or drag files in)
2. Drag ALL 5 files from this folder into the upload area:
   - `index.html`
   - `sw.js`
   - `manifest.json`
   - `.nojekyll`
   - `README.md` (optional)
3. Scroll down, click **Commit changes**

> ⚠️ Make sure `.nojekyll` uploads too — it might be hidden on Mac/Windows.
> On Mac: press Cmd+Shift+. to show hidden files before dragging.
> On Windows: tick "Show hidden items" in File Explorer.

---

### Step 4 — Enable GitHub Pages
1. Go to your repo → click **Settings** (top tab)
2. In the left sidebar → click **Pages**
3. Under "Branch", select **main** and folder **/ (root)**
4. Click **Save**

GitHub will say: *"Your site is being published"*

---

### Step 5 — Wait ~2 minutes, then visit your app
Your app will be live at:
```
https://YOUR-USERNAME.github.io/chinese-flashcards
```
(Replace YOUR-USERNAME with your actual GitHub username)

---

### Step 6 — Install on Android as an app 📱
1. Open **Chrome** on your Android phone
2. Go to your URL above
3. Chrome will show a banner at the bottom: **"Add to Home Screen"** — tap it
4. OR tap the 3-dot menu → **"Install app"** / **"Add to Home Screen"**
5. Tap **Install** → it appears on your home screen like a real app!

✅ Works offline after first load
✅ No browser bar — fullscreen like a native app
✅ Your cards save locally on your phone

---

## Updating the app in future

If you ever get an updated version of the app:
1. Go to your GitHub repo
2. Click on `index.html` → click the pencil ✏️ icon → paste new content → commit
3. Or re-upload the file (GitHub will replace it)
4. Changes go live in ~1 minute

---

## Your app URL
Write it here so you don't forget:

`https://_______________________.github.io/chinese-flashcards`
