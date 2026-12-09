# Kibe on Safari

The site uses a small Node.js server to keep the Groq API key out of the browser. It has no third-party Node dependencies and requires Node.js 18 or newer.
Safari gallery photos and the transparent brand mark are stored locally in `assets/images`.

## Run locally

If you shared an API key in chat, revoke it and create a fresh **Groq API key** at [Groq Console](https://console.groq.com/keys). Never paste keys into chat or source code.

1. Open the `.env` file in this folder.
2. Replace the old `GEMINI_API_KEY=...` line with `GROQ_API_KEY=`, paste the new key after `=`, and save.
3. In the VS Code terminal, stop any old server with Ctrl+C, then run:

```powershell
node .\server.js
```

The `.env` file is ignored by Git so it won't be committed, but it stores the key as plain text on your computer. Keep it private. Open [http://localhost:3000](http://localhost:3000). Do not open `index.html` directly; the assistant needs the local server.

The default model is `openai/gpt-oss-20b`; set `GROQ_MODEL` in `.env` to select another model available to your account. Groq limits and prices depend on the model and account. Check [current model pricing and availability](https://console.groq.com/docs/models) before use; don't assume the default model is free.

Zuri can answer general questions about Africa and questions grounded in the website. It has no live web browsing, so users should verify changing details such as visa rules, travel advisories, park conditions, and prices with official or local sources. The inquiry form prepares a WhatsApp draft; the visitor must review and send it themselves. Availability and prices are confirmed directly with the team.

The page's Open Graph and Twitter preview images use the local elephant photo. Once the site has a public domain, set both `og:image` and `twitter:image` in `index.html` to its absolute HTTPS image URL so social platforms can reliably load the preview.
