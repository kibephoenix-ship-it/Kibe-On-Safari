# Kibe on Safari

The site uses a small Node.js server to keep the Groq API key out of the browser. It has no third-party Node dependencies and requires Node.js 22.5 or newer (for built-in SQLite support).
Safari gallery photos and the transparent brand mark are stored locally in `assets/images`.

## Run locally

If you shared an API key in chat, revoke it and create a fresh **Groq API key** at [Groq Console](https://console.groq.com/keys). Never paste keys into chat or source code.

1. Create or open the `.env` file in this folder.
2. Set `GROQ_API_KEY` to your Groq key and `GOOGLE_CLIENT_ID` to your Google OAuth Web client ID. Keep credentials in `.env`; do not paste them into chat or commit them.
3. In Google Cloud Console, add the exact local site origin (for example, `http://127.0.0.1:3194`) to the OAuth client's **Authorized JavaScript origins**. The server defaults to port 3000; use the host and port printed when it starts. Add your production HTTPS origin when the site is deployed.
4. In the VS Code terminal, stop any old server with Ctrl+C, then run:

```powershell
node .\server.js
```

The `.env` file is ignored by Git so it won't be committed, but it stores the key as plain text on your computer. Keep it private. Open the server URL printed in the terminal (by default, [http://127.0.0.1:3000](http://127.0.0.1:3000)). Do not open `index.html` directly; the assistant needs the local server.

Google sign-in is verified by the server before creating a session. Signed-in users can save, reload, and delete trip briefs; they can also delete their account and saved briefs from **Settings**. The SQLite database and hashed sign-in sessions are stored in the ignored `data` folder locally. For production, keep this directory on persistent storage, serve over HTTPS, and set `COOKIE_SECURE=true`.

The default model is `openai/gpt-oss-20b`; set `GROQ_MODEL` in `.env` to select another model available to your account. Groq limits and prices depend on the model and account. Check [current model pricing and availability](https://console.groq.com/docs/models) before use; don't assume the default model is free.

Zuri can answer general questions about Africa and questions grounded in the website. It has no live web browsing, so users should verify changing details such as visa rules, travel advisories, park conditions, and prices with official or local sources. The inquiry form prepares a WhatsApp draft; the visitor must review and send it themselves. Availability and prices are confirmed directly with the team.

The theme can be set to light, dark, or follow the device. It is saved in this browser and, when signed in, to the local account database.

The page's Open Graph and Twitter preview images use the local elephant photo. Once the site has a public domain, set both `og:image` and `twitter:image` in `index.html` to its absolute HTTPS image URL so social platforms can reliably load the preview.

## Deploy on Render

The root [render.yaml](./render.yaml) is a Render Blueprint for this Node web service. It sets the required `PORT`-aware server, binds publicly on `0.0.0.0`, checks `/health`, and stores SQLite data under `/var/data` on a persistent disk. The Blueprint uses a paid `0.5c-512mb` web-service plan and a 1 GB disk; Render's Free web services cannot attach persistent disks, so saved accounts and trips would otherwise be lost on restart or spin-down. SQLite with this disk is a single-instance setup; use a shared database before scaling to multiple instances.

1. Push this project to a GitHub repository. Do not upload `.env` or the local `data` folder; both are ignored by Git.
2. In Render, choose **New → Blueprint**, connect that repository, and deploy the detected `render.yaml`.
3. Enter `GROQ_API_KEY` and `GOOGLE_CLIENT_ID` when Render prompts for the unsynced environment variables. Never put either value in this file or commit them.
4. After the first deploy, copy the service's HTTPS `onrender.com` URL and add that exact origin (for example, `https://kibe-on-safari.onrender.com`) to the Google OAuth client's **Authorized JavaScript origins**. Save the OAuth change and redeploy/restart the service if needed.
5. Open the Render URL and confirm `/health` returns `{"status":"ok"}`. Test Zuri and Google sign-in from the site.

The Blueprint pins Node.js 24.22.1 and uses `npm ci` / `npm start`. Render's persistent disk preserves the database across deploys and restarts. Its attached disk is not available during the build step, so the app initializes SQLite when the service starts.
