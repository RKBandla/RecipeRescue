# Recipe Rescue

A chalkboard-menu chatbot: type the ingredients you've got, hit **Cook**, and Claude writes back a short-order recipe. Powered live by the Anthropic API.

See `recipe-rescue-analysis.md` for a full write-up of the design and code.

## Project structure

```
recipe-rescue/
├── index.html          the app (static HTML/CSS/JS, no build step)
├── api/
│   └── cook.js          serverless function that proxies to the Anthropic API
├── package.json
├── .env.example         copy to .env.local and fill in your key (local dev only)
└── .gitignore
```

## Why there's a proxy

`index.html` never talks to `api.anthropic.com` directly, and never contains an API key. It calls `/api/cook`, a serverless function that holds the real key server-side (in an environment variable) and forwards the request. This keeps the key out of the browser, where anyone could otherwise open dev tools and steal it.

## Deploy on Vercel

1. Push this folder to a GitHub repo.
2. Go to [vercel.com](https://vercel.com) → **Add New Project** → import that repo.
3. In the project's **Settings → Environment Variables**, add:
   - `ANTHROPIC_API_KEY` = your Anthropic API key
4. Deploy. Vercel serves `index.html` as the site and `api/cook.js` as a serverless function automatically — no other config needed.
5. Your public URL will look like `https://recipe-rescue-yourname.vercel.app`.

## Local development

```bash
npm install -g vercel   # if you don't have it
cp .env.example .env.local
# edit .env.local and add your real key
vercel dev
```

`vercel dev` serves `index.html` and runs `api/cook.js` locally on the same port, so the fetch to `/api/cook` works exactly as it will in production.

## Notes

- Netlify works the same way — move `api/cook.js` to `netlify/functions/cook.js` and adjust the fetch URL in `index.html` to `/.netlify/functions/cook`.
- There's no rate limiting or abuse protection on `/api/cook` — anyone with the URL can call it and consume your API credits. Add basic rate limiting (e.g. by IP) before sharing the link widely.
