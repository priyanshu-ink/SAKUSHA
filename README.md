# SAKUSHA (作者) — Write · Link · Publish

A free, open-source, **offline-first** writing studio for authors, note-takers, and worldbuilders — built for mobile and desktop as a lightweight single-file web app packaged into an Android APK with **Capacitor** and **GitHub Actions**.

Created by **Priyanshu Raj**.

---

## Highlights

- **Book Writing & Publishing (Reedsy-style)**
  - Organize manuscripts with **Front Matter**, **Parts**, **Chapters**, **Back Matter**, and **About the Author**.
  - Rich formatting toolbar: Headings, Serif/Sans/Mono, alignment, lists, checklists, quotes, callouts, dividers, and image inserts (device upload with auto-resize + URL + caption).
  - Live **Typeset Preview** with editable **Book Title, Subtitle, Author, Publisher, Edition/Year, ISBN**, auto **Table of Contents**, running headers, page numbers, and **Copyright/ISBN page**.
- **Connected Notes & Graph (Obsidian-style)**
  - `[[wikilinks]]`, backlinks, tags, and an interactive force-directed **Knowledge Graph**.
  - **Projects vs Final Books** workflow with bi-directional links and chapter syncing.
- **Database Views (Notion-style)**
  - Metadata properties, **Board** and **Table** views, and quick command palette (`⌘K`).
- **Offline-First Exports**
  - Custom page sizes in `cm` (A5, 6×9 Trade, A4, Pocket, Custom).
  - Export to **PDF** (`jsPDF` + Unicode **Print PDF** via browser engine for Hindi/Devanagari & Japanese scripts), **Word (`.doc`)**, **EPUB (`.epub`)**, **HTML**, **Markdown (`.md`)**, and **JSON backup/restore**.
- **Data Safety & Reliability**
  - Local-first storage (`localStorage` + **IndexedDB** `SakushaMediaDB` for images and revision snapshots).
  - Auto-snapshot history (last 15 revisions per doc), corrupt-data recovery backup, schema validation + confirmation before restore, and honest save-error warnings.
- **Profile & Daily Word Tracker**
  - Daily word count goal, progress bar, writing streak, and 7-day activity chart.
  - Dark (obsidian & honey-gold) and Light themes.
- **Optional Online Features**
  - **Google Sign-In & Google Drive Backup/Restore** (`drive.file` scope with local pre-restore safety backup).
  - **BYOK AI Assistant** (bring your own API key for Gemini, Groq, OpenAI, OpenRouter, or custom OpenAI-compatible endpoints) for grammar fix, summary, auto-formatting, and prose polishing.

---

## Download Android APK

Download the latest **`SAKUSHA-APK`** from the **Releases** tab on this repository (or from **Actions → Build SAKUSHA Android APK (Offline) → Artifacts** if logged in to GitHub).

> **Note:** On first install, Android may ask you to allow *Install unknown apps*.

---

## Offline vs Online

- **100% Offline:** Writing, chapters, wikilinks, graph, images (IndexedDB), revision history, daily word tracker, themes, and all local exports (`.doc`, `.epub`, `.pdf`/Print PDF, `.html`, `.md`, JSON backup/restore).
- **Internet Required:** Google Sign-In / Google Drive Backup (also requires an authorized `https://` origin in Google Cloud Console) and BYOK AI API requests.

---

## Build Your Own APK (No Laptop Required)

This repository includes a self-healing **GitHub Actions** workflow (`.github/workflows/build-apk.yml`) that:

1. Downloads `lucide`, `jsPDF`, and `JSZip` into `www/vendor/`.
2. Compiles **Tailwind CSS** statically into `www/vendor/tailwind.css`.
3. Replaces CDN links in `www/index.html` with local paths so the APK works fully offline.
4. Builds the Android debug APK using **Capacitor 6** and uploads it as **`SAKUSHA-APK`**.

### Steps
1. Fork this repository (or create a new repo and copy these files).
2. Go to the **Actions** tab → **Build SAKUSHA Android APK (Offline)** → **Run workflow**.
3. Wait ~2–3 minutes for the green checkmark (✓).
4. Open the completed run → **Artifacts** → download **`SAKUSHA-APK`**.

> **SHA-256 GitHub repos:** The workflow includes `GIT_DEFAULT_HASH: sha256` under `env:` so `actions/checkout` works on both SHA-1 and SHA-256 repositories.

---

## Project Structure

```text
.
├── .github/workflows/build-apk.yml   # Automated offline APK build
├── www/
│   ├── index.html                    # Main single-file SAKUSHA app
│   ├── manifest.json                 # PWA manifest
│   └── icon.svg / icon-*.png         # App icons
├── capacitor.config.json             # Capacitor Android configuration
├── package.json                      # Capacitor dependencies
├── tailwind.config.js                # Tailwind CSS build config
├── tailwind-input.css                # Tailwind directives
└── README.md
```

---

## Privacy & Data Ownership

- **Local-First:** Your manuscripts, notes, images, and API keys stay on your device (`localStorage` and `IndexedDB`). There is no SAKUSHA backend server.
- **100% Yours:** You retain full copyright and ownership of everything you write in SAKUSHA.
- **Backups Recommended:** Always export a **JSON Backup** before uninstalling or replacing the app.

---

## Contributing

Issues, bug reports, UI improvements, and pull requests are welcome. If you want to test changes quickly:
1. Edit `www/index.html` and commit to `main`.
2. GitHub Actions will automatically rebuild a fresh offline APK for you to test.

---

## License

Free & Open Source under the **MIT License** — © **Priyanshu Raj**.

Made with focus and caffeine for writers everywhere.

