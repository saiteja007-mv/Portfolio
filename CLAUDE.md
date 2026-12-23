# Portfolio (saitejamothukuri.com)

Saiteja's portfolio: a Windows 95 desktop in plain HTML, CSS and JavaScript. No framework and no build step; don't add one. He is an **AI/ML Engineer**: older text in this repo that says Data Analyst is out of date.

- **Desktop:** `index.html` holds the icons and windows. `assets/js/win95-desktop.js` runs them (`WM.open(id)`, `WM.close(id)`), styled by `assets/css/win95.css` and `desktop.css`. `script.js` and `styles.css` belong to the old single-page design.
- **AI tools:** `assets/js/ai-chat.js` and `assets/js/apps/` (Text-to-SQL, Semantic Cache, Hybrid RAG). They call the Vercel functions in `api/`, which use `lib/llm.js` and `lib/openrouter.js`. Free OpenRouter models get retired without notice: if a tool returns 404, check the model lists there and in `apps/textsql.js`.
- **Cache:** script and style links carry `?v=...`. Change it when you change those files.
- **Run it:** `node dev-server.js`, then http://localhost:8099 (API keys come from `.env`).
- **Deploy:** pushing `main` publishes the live site through Vercel. Ask before pushing.
- **Contact form:** posts to AWS API Gateway, then Lambda and SES, which are not in this repo.
- `IOS - portfolio/` is a separate iOS-style version that is not deployed.
- `scripts/refresh-token-stats.ps1` updates the token widget, then commits and pushes by itself.
