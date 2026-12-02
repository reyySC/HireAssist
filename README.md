# Milacron People Hub

A static new-hire portal for Milacron employees — orientation slides, Dayforce setup guides, HR contact info, and an onboarding checklist. Hosted free on GitHub Pages.

**Live site:** `https://reyySC.github.io/milacron-peoplehub/`
*(update this once you deploy)*

---

## Tech stack

| Layer | Tool |
|---|---|
| Markup | HTML5 |
| Styles | Vanilla CSS (no frameworks) |
| Scripts | Vanilla JavaScript (no frameworks, no build step) |
| Hosting | GitHub Pages (free, forever) |
| Deployment | `git push` → auto-publishes in ~60 seconds |
| Data | Content lives in `js/config.js` as a plain JavaScript object |
| Slides | Stored as `.jpg` files in `assets/slides/`, metadata in `assets/slides-meta.json` |

**Why no backend?** Everything on this site is public information or stored per-user in each browser's local storage. There is no server, no database, no login. This makes it free to host, impossible to break, and easy to understand.

---

## Project structure

```
milacron-peoplehub/
├── index.html              # Dashboard (landing page) — checklist + HR contact
├── orientation.html        # 24-slide orientation deck
├── dayforce.html           # Step-by-step Dayforce setup guides
├── payroll-setup.html      # Payroll info (points to Dayforce)
├── hr-team.html            # HR contact page
│
├── css/
│   └── styles.css          # All styles (shared across every page)
│
├── js/
│   ├── config.js           # ← EDIT THIS to update HR info, checklist, guides
│   ├── app.js              # Topbar + sidebar + shared helpers
│   ├── orientation.js      # Slide grid + fullscreen presentation mode
│   └── dayforce.js         # Dayforce guide list + content panel
│
├── assets/
│   ├── slides-meta.json    # List of slides (number, title, category, filename)
│   └── slides/
│       ├── slide-01.jpg
│       ├── slide-02.jpg
│       └── ... (24 total)
│
└── README.md               # This file
```

---

## Hosting it on GitHub Pages — step by step

### First-time setup (do this once)

1. **Create a GitHub account** at [github.com](https://github.com) if you don't have one.

2. **Create a new repository.** Click the `+` in the top right of GitHub → **New repository**.
   - Name: `milacron-peoplehub` (or any name you like)
   - Visibility: **Public** (required for free GitHub Pages)
   - Check **Add a README file** (you'll replace it)
   - Click **Create repository**

3. **Upload all the files from this folder.**
   - On the repo page, click **Add file → Upload files**
   - Drag the entire contents of this folder (not the folder itself — the files INSIDE it)
   - Scroll to the bottom and click **Commit changes**

4. **Turn on GitHub Pages.**
   - Click **Settings** at the top of the repo
   - In the left sidebar, click **Pages**
   - Under "Source", choose **Deploy from a branch**
   - Branch: `main`, folder: `/ (root)`
   - Click **Save**

5. **Wait about 60 seconds.** Refresh the Pages settings page. You'll see a green box with your live URL: `https://YOUR-USERNAME.github.io/milacron-peoplehub/`

6. **Share the URL** with Milacron employees. It works on any phone, laptop, or tablet.

### You're done. The site is hosted independently — forever, free.

---

## Updating the site (after it's live)

To update content, you edit files directly on GitHub in your browser:

### To update HR contact info
1. Open `js/config.js` on GitHub
2. Click the pencil icon (top-right of the file view)
3. Change the values inside `hrContact: { ... }`
4. Scroll down, click **Commit changes**
5. Wait ~60 seconds — the live site updates automatically

### To add/remove a checklist item
1. Open `js/config.js`
2. Edit the `checklist: [ ... ]` array
3. Commit

### To replace a slide
1. Rasterize your new slide as a `.jpg` named `slide-05.jpg` (or whatever number)
2. In the repo, go to `assets/slides/`
3. Click **Add file → Upload files**
4. Upload the new file (it will replace the old one if names match)
5. Commit

### To change a Dayforce guide
1. Open `js/config.js`
2. Find the matching `dayforceGuides` entry
3. Edit the `steps`, `callout`, `title`, etc.
4. Commit

---

## Running the site locally (for testing changes before committing)

You need Python installed (it comes with Mac and most Linux systems; Windows users can install it from [python.org](https://python.org)).

```bash
cd milacron-peoplehub
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

(You can't just double-click `index.html` because browsers block the slide images from loading when opened from the file system. The tiny local web server above fixes that.)

---

## Who to contact

- **Technical issues with the site:** The person who set this up for you.
- **Content updates (HR info, checklist, guides):** Anyone with repo access can edit `js/config.js` on GitHub directly.
- **Milacron HR questions:** Jaida Mason (contact info on the site).

---

## License

Internal use only — © Milacron.
