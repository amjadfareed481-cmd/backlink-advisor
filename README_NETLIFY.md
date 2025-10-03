NETLIFY DEPLOY GUIDE (simple, step-by-step)
---------------------------------------------
This project is a Vite + React app scaffold. For non-coders the easiest flow is:

1) Create a GitHub account (if you don't have one): https://github.com
2) Create a NEW repository (name it `backlink-advisor`).
3) Use GitHub's web UI to add files: click "Add file" -> "Create new file". Create each file below:
   - package.json (paste content)
   - index.html
   - src/main.jsx
   - src/App.jsx
   - src/index.css
   Commit each file.

4) Create a Netlify account: https://app.netlify.com (Sign up with GitHub for easiest flow).
5) In Netlify: "Add new site" -> "Import from Git" -> choose GitHub and select your repository.
6) Build settings:
   - Build command: npm run build
   - Publish directory: dist
7) Click "Deploy site". Netlify will install dependencies and run the build. When finished it gives you a URL like `https://your-site-name.netlify.app`

8) Embed on Elementor:
   - In Elementor add an HTML widget and paste:
     <iframe src="https://your-site-name.netlify.app" style="width:100%; height:900px; border:none;"></iframe>

Notes & Tips
- Your app uses a Google Sheets CSV URL; make sure the sheet is published to the web (File -> Share -> Publish to web) so Netlify-served site can fetch it.
- The app attempts to call Gemini (LLM) — it requires an API key to work. Without a key, the app will fallback to URL-based niche detection (still works).
- If you prefer, you can share the ZIP with your developer and ask them to push it to GitHub for you.
