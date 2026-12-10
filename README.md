# Prince pdps — Netlify + Vercel + Hyperbeam

This version is structured for real public hosting:
- Netlify serves the static frontend.
- Vercel hosts serverless API routes.
- Hyperbeam supplies the remote Chromium sessions.

## Repository layout
- `frontend/` — static site to publish on Netlify
- `api/sessions.js` — create a Hyperbeam session on Vercel
- `api/sessions/[id].js` — join or end a session on Vercel

## Before publishing
You need:
1. A GitHub account and a repository for this project.
2. A Netlify account.
3. A Vercel account.
4. A Hyperbeam developer account and API key.

Hyperbeam usage may be paid or limited by your account. Review its pricing/limits before making the site public. This starter lets visitors create sessions, so protect the API and set sensible usage limits before sharing widely.

## Part A — Deploy the API to Vercel
1. Upload/push the entire project folder to a GitHub repository.
2. In Vercel, choose **Add New → Project**, import that repository.
3. Keep the project root as the repository root (do not set Root Directory to `frontend`).
4. Deploy. Vercel detects the `/api` functions automatically.
5. In Vercel → Project → Settings → Environment Variables, add:
   - `HB_API_KEY` = your private Hyperbeam API key
   - `FRONTEND_ORIGIN` = your Netlify production URL, e.g. `https://your-site-name.netlify.app`
6. Redeploy the Vercel project after adding variables.
7. Copy your Vercel production URL, e.g. `https://prince-pdps-api.vercel.app`.

## Part B — Connect the frontend to Vercel
1. Open `frontend/config.js`.
2. Replace `https://YOUR-VERCEL-PROJECT.vercel.app` with your actual Vercel URL.
3. Save the file and push the change to GitHub.

## Part C — Deploy the frontend to Netlify
1. In Netlify, choose **Add new project → Import an existing project**.
2. Select the same GitHub repository.
3. Set **Base directory** to `frontend`.
4. Leave **Build command** empty.
5. Set **Publish directory** to `.` (the frontend folder itself).
6. Deploy the site.
7. Copy the Netlify production URL.
8. Go back to Vercel and set `FRONTEND_ORIGIN` to that exact Netlify URL, then redeploy Vercel.

## Part D — Test the live website
1. Open your Netlify URL.
2. Click **Launch browser**.
3. Wait for the remote browser to appear.
4. Enter a URL and click GO.
5. Click Invite and open the copied link in another browser to test joining.
6. Click End to close the cloud session.

## Important security notes
- Never put `HB_API_KEY` in `frontend/` or commit it to GitHub.
- The invite URL is a bearer-style room invitation: anyone who has it may be able to join that active session. Share it only with trusted people.
- This starter does not implement user accounts, private room ownership, per-user roles, persistent rate limiting, or payment controls. Add these before treating it as a public commercial service.
- The browser session itself is provided by Hyperbeam; this is not a proxy server hosted by Netlify or Vercel.
- If the browser fails to load, check the Vercel Function logs, the exact `FRONTEND_ORIGIN`, the `HB_API_KEY`, and your Hyperbeam account status.

## Official documentation
- Hyperbeam getting started: https://docs.hyperbeam.com/
- Hyperbeam session API: https://next.hyperbeam.com/docs/rest-api/dispatch/starting-a-session/
- Vercel Functions: https://vercel.com/docs/functions
- Netlify build configuration: https://docs.netlify.com/build/configure-builds/overview/
