# Deploying Recipe Rescue — step-by-step guide

This walks through everything from an empty terminal to a live, public URL. Written for someone new to git and deployment — every command is meant to be copy-pasted.

---

## Part 1 — Things you need before starting

1. **A GitHub account** — sign up free at [github.com](https://github.com) if you don't have one.
2. **A Vercel account** — sign up free at [vercel.com](https://vercel.com). Easiest: click "Continue with GitHub" so the two are linked automatically.
3. **An Anthropic API key** — go to [console.anthropic.com](https://console.anthropic.com), sign in, go to **Settings → API Keys → Create Key**, and copy it somewhere safe (you won't be able to see it again after closing that screen). Note: this key needs billing set up on your Anthropic Console account to actually work — API usage isn't covered by a Claude.ai subscription.
4. **Git installed on your computer** — check by opening a terminal (Mac: Terminal app; Windows: PowerShell or Git Bash) and typing:
   ```bash
   git --version
   ```
   If you get a version number, you're set. If not, download it from [git-scm.com](https://git-scm.com/downloads) and install with defaults.

---

## Part 2 — Get the project onto your computer

If you downloaded the `recipe-rescue` folder, move it somewhere easy to find, like your Desktop. Then open a terminal and navigate into it:

```bash
cd Desktop/recipe-rescue
```

(If it's somewhere else, adjust the path. On Windows, use the path shown in File Explorer's address bar.)

Confirm you're in the right place:
```bash
ls
```
You should see `index.html`, `api`, `package.json`, `README.md`, etc.

---

## Part 3 — Turn it into a git repository (local)

```bash
git init
```
This turns the folder into a git repo (creates a hidden `.git` folder).

```bash
git add .
```
This stages every file for commit (`.gitignore` already makes sure any `.env` files won't be included, even if you create one later).

```bash
git commit -m "Initial commit: Recipe Rescue"
```
This saves a snapshot. You'll need a git identity set up if this is your first time — if it errors asking for your name/email, run:
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```
then re-run the commit command.

---

## Part 4 — Create the repo on GitHub

1. Go to [github.com](https://github.com), click the **+** icon top-right → **New repository**.
2. Name it `recipe-rescue`.
3. Leave it **Public** (or Private, your choice — both work fine with Vercel).
4. **Do NOT** check "Add a README" or any other init option — you already have files locally, and starting empty avoids merge conflicts.
5. Click **Create repository**.

GitHub will show a page with commands under "…or push an existing repository from the command line." Copy the exact version GitHub shows you (the URL is unique to your account) — it looks like this:

```bash
git remote add origin https://github.com/YOUR-USERNAME/recipe-rescue.git
git branch -M main
git push -u origin main
```

Run those three lines in your terminal, inside the `recipe-rescue` folder. It may prompt you to log into GitHub (a browser window usually pops up) — follow that flow.

Refresh the GitHub page — your files should now appear in the repo.

---

## Part 5 — Deploy on Vercel

1. Go to [vercel.com/dashboard](https://vercel.com/dashboard) and click **Add New… → Project**.
2. You'll see a list of your GitHub repos — find `recipe-rescue` and click **Import**.
3. Vercel auto-detects it as a static project with a serverless function — you don't need to change any build settings. Leave everything as default.
4. Before clicking Deploy, expand **Environment Variables** and add:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** paste the key you copied from the Anthropic Console
5. Click **Deploy**.

Vercel will build and deploy — takes about 30–60 seconds. When it's done, you'll see a "Congratulations" screen with a **Visit** button.

---

## Part 6 — Test it

Click **Visit** (or go to the URL Vercel gives you, something like `https://recipe-rescue-yourname.vercel.app`). Type some ingredients, hit **Cook**, and you should get a live recipe back.

If it doesn't work:
- Open the browser dev tools (F12, or right-click → Inspect → Console tab) and check for errors.
- Most common issue: the environment variable name doesn't match exactly (`ANTHROPIC_API_KEY`) — check under your Vercel project's **Settings → Environment Variables**.
- If you change the env variable after the first deploy, you need to trigger a redeploy: **Deployments** tab → **⋯** on the latest one → **Redeploy**.

---

## Part 7 — Making future changes

Any time you edit files locally and want the live site updated:
```bash
git add .
git commit -m "describe what you changed"
git push
```
Vercel automatically redeploys within seconds of every push to `main` — no need to touch the Vercel dashboard again.

---

## Notes

- Netlify works the same way — move `api/cook.js` to `netlify/functions/cook.js` and adjust the fetch URL in `index.html` to `/.netlify/functions/cook`.
- There's no rate limiting or abuse protection on `/api/cook` — anyone with the URL can call it and consume your API credits. Add basic per-IP rate limiting before sharing the link widely.
