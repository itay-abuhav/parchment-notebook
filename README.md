# Parchment — Notebook

A clean, warm, minimalist notebook app. Single-file, zero build step. Notes, screenshots, tags, voice-to-task, link summarization, and an AI assistant — all running in your browser.

## Features

### Capture
- **Notes** with rich text — auto-saved to `localStorage` as you type
- **Screenshots** — capture your screen with one click (browser's native picker), or drop/upload images
- **Voice → tasks** — record via the mic, transcribed live, sentences become checkable tasks

### Organize
- **Tags** — free-form, with quick suggestions (Topic, Meeting, Idea, Task, etc.); click any tag in the sidebar to filter
- **Search** across titles, content, tags, and tasks (`⌘ / Ctrl + K`)
- **Export** any single note or your whole notebook to JSON

### AI (powered by Gemini — bring your own key)
- **Summarize a link** — paste any URL (article, blog post, PDF) and Gemini reads the full page, then saves a clean structured summary as a note with auto-suggested tags and tasks
- **Auto-detect URL paste** — paste a URL into a note and you'll be offered to summarize it inline
- **Ask your notebook** — type a question in the search bar, hit ✨ or `⌘ Enter`, and a chat assistant answers using your matching notes as context. Full conversation, follow-ups, click-through to source notes.

### Comfort
- Drag-and-drop image files anywhere in the window
- Keyboard shortcuts for everything important
- AI status dot in the Settings button (sidebar footer): gray = key not set, green = ready

## Run locally

Just open `index.html` in your browser.

> **Note:** Screen capture needs HTTPS *or* `localhost`. If you double-click the file (`file://...`) the screen-capture button won't work. Use a tiny local server:
>
> ```bash
> python3 -m http.server 8000
> # Then open http://localhost:8000
> ```

## Setting up the AI features

The link summarizer and chat assistant both use Google's Gemini API. You need a free API key.

1. Go to **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)** and sign in with a Google account.
2. Click **Create API key**. Copy it (looks like `AIzaSy...`).
3. In Parchment, click **Settings** in the sidebar footer.
4. Paste the key, leave the model on **Gemini 2.5 Flash** (recommended), and click **Save**.

The free tier is generous — for personal note-taking you almost certainly won't hit limits.

**Privacy:** your API key is stored only in your browser's `localStorage` — it never goes anywhere except direct calls from your browser to `generativelanguage.googleapis.com`. When you summarize a link, the URL is sent to Google. When you ask the AI assistant, the matching notes are sent as context. Nothing else.

## Deploy to Netlify via GitHub

### Option A — Drag-and-drop (fastest)

1. Go to [app.netlify.com](https://app.netlify.com) and log in.
2. Drag the folder containing `index.html` onto the Netlify dashboard.
3. Done. You get a `*.netlify.app` URL immediately.

### Option B — GitHub-connected (auto-deploy on every push)

1. **Create a new GitHub repo** (private or public). Name it whatever you like, e.g. `parchment-notebook`.

2. **Push this file:**
   ```bash
   git init
   git add index.html README.md
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/parchment-notebook.git
   git push -u origin main
   ```

3. **In Netlify:**
   - Click **Add new site → Import an existing project**.
   - Choose **GitHub** and authorize if needed.
   - Pick the repo you just created.
   - Build settings: **leave everything blank**. (No build command, no publish directory.)
   - Click **Deploy**.

4. Every `git push` to `main` will now auto-deploy.

### Custom domain (optional)

In Netlify: **Domain settings → Add custom domain**. Free HTTPS via Let's Encrypt is automatic.

## Keyboard shortcuts

| Action | Shortcut |
|---|---|
| New note | `⌘ / Ctrl + N` |
| Search | `⌘ / Ctrl + K` |
| Ask AI (from search) | `⌘ / Ctrl + Enter` |
| Capture screen | `⌘ / Ctrl + Shift + S` |
| Record voice | `⌘ / Ctrl + Shift + R` |
| Summarize a link | `⌘ / Ctrl + Shift + L` |
| Close / go back | `Esc` |

## Storage notes

- All your data lives in your browser's `localStorage`, scoped to the domain.
- Limit is roughly **5–10 MB** depending on browser. Screenshots are auto-scaled to 1600px wide and saved as JPEG (~85% quality), but if you store hundreds of screenshots you may hit the cap.
- **Back up regularly:** click **Export all** in the sidebar to download a JSON snapshot.
- Notes do **not** sync across devices or browsers in Phase 1.

## Browser support

| Feature | Chrome | Edge | Safari | Firefox |
|---|---|---|---|---|
| Notes, tags, image upload | ✅ | ✅ | ✅ | ✅ |
| Screen capture | ✅ | ✅ | ✅ | ✅ |
| Voice → tasks | ✅ | ✅ | ✅ | ❌ (no Web Speech API) |
| Link summarizer (AI) | ✅ | ✅ | ✅ | ✅ |
| Chat assistant (AI) | ✅ | ✅ | ✅ | ✅ |

## Phase 2 — Email & Calendar (when you're ready)

Gmail and Google Calendar integrations need a Google Cloud OAuth client ID tied to your deployed Netlify domain.

1. [Google Cloud Console](https://console.cloud.google.com/) → create a new project.
2. **APIs & Services → Library** → enable **Gmail API** and **Google Calendar API**.
3. **Credentials → Create Credentials → OAuth client ID** → type **Web application**.
4. Add your Netlify URL (e.g. `https://your-site.netlify.app`) to **Authorized JavaScript origins**.
5. Copy the **Client ID** and share it back — I'll wire up the integration: read recent emails into an "Inbox" panel, push tasks/notes to Calendar as events.

No client secret is needed — the integration uses Google Identity Services in the browser (PKCE flow).

## File structure

```
.
├── index.html    # the entire app (HTML + CSS + JS in one file, ~3,150 lines)
└── README.md     # this file
```

That's the whole project. No `node_modules`, no build artifacts, no config files.
