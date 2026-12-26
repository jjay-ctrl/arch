# A.R.C. — Advanced Research Core

Stark-inspired research dashboard. The packaged Build 02 source is in `arc-build-02.zip` and is expanded by the GitHub Pages workflow.

## Deployment
1. In GitHub, open Settings → Pages and set the source to **GitHub Actions** if it is not already selected.
2. The workflow publishes the website from the archive.
3. Deploy `ARC_Research_App/worker.js` separately to Cloudflare Workers.
4. Add `GEMINI_API_KEY` as a Worker secret, then paste the Worker URL into A.R.C. → Configuration.

The document vault stores extracted text in this browser's IndexedDB; it does not upload private documents to the server.