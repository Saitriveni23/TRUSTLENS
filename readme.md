# TrustLens

AI-powered real-time deepfake & misinformation detection — interactive web demo.

This is a single-page demo of the TrustLens concept: paste a claim, headline, or URL, watch it move through a simulated detection pipeline (Claim Extraction → AI Content Detection → Evidence Retrieval → Contradiction Analysis → Trust Score Engine), and get back an explainable trust score out of 100.

**Live note:** This demo was originally built to call the Anthropic API directly from the browser, which only works inside the Claude.ai artifact sandbox. Outside that sandbox (i.e. running this file locally or hosting it yourself, including on GitHub Pages), there is no API key wired in, so every scan automatically falls back to a local offline heuristic estimate. This is expected behavior, not a bug — see [Connecting a real backend](#connecting-a-real-backend) below if you want live model scoring.

---

## Project structure

```
trustlens/
├── index.html      # the entire app (HTML + CSS + JS, single file)
└── README.md
```

---

## Running locally

You need any local static file server — opening `index.html` directly with `file://` will work for basic viewing, but some browsers restrict `fetch()` calls from `file://` pages, so a local server is recommended.

### Option A — VS Code Live Server (easiest)

1. Install the **Live Server** extension (by Ritwick Dey) from the Extensions panel in VS Code.
2. Right-click `index.html` → **Open with Live Server**.
3. It opens automatically at `http://127.0.0.1:5500/index.html`.

### Option B — Python (no installs needed if Python is already on your machine)

```bash
cd trustlens
python3 -m http.server 5500
```

Then open: [http://127.0.0.1:5500](http://127.0.0.1:5500)

### Option C — Node.js

```bash
npx serve trustlens -l 5500
```

Then open: [http://127.0.0.1:5500](http://127.0.0.1:5500)

---

## Deploying to GitHub Pages

1. Push this folder to a GitHub repository (see commands below).
2. In your repo on GitHub: **Settings → Pages**.
3. Under **Source**, select the branch (usually `main`) and root folder `/ (root)`.
4. Save. GitHub will publish your site at:
   `https://<your-username>.github.io/<repo-name>/`
5. It can take a minute or two for the first deploy to go live.

```bash
git init
git add .
git commit -m "Initial commit: TrustLens demo"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then enable Pages as described above.

---

## Connecting a real backend

To get live AI scoring (instead of the offline heuristic fallback) once this is hosted outside the Claude.ai sandbox, you need a small backend that holds your Anthropic API key and proxies the request — never put an API key directly in client-side JavaScript.

Minimal example using Node/Express:

```js
// server.js
import express from "express";
import fetch from "node-fetch";

const app = express();
app.use(express.json());
app.use(express.static("trustlens")); // serves index.html

app.post("/api/analyze", async (req, res) => {
  const response = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": process.env.ANTHROPIC_API_KEY,
      "anthropic-version": "2023-06-01"
    },
    body: JSON.stringify(req.body)
  });
  const data = await response.json();
  res.json(data);
});

app.listen(3000, () => console.log("Running on http://localhost:3000"));
```

Then update the `fetch()` call inside `index.html` to point at `/api/analyze` instead of `https://api.anthropic.com/v1/messages` directly. Set `ANTHROPIC_API_KEY` as an environment variable (never commit it to the repo).

---

## Tech

Vanilla HTML/CSS/JS, no build step or dependencies. Designed to run anywhere a static file can be served.# TRUSTLENS
