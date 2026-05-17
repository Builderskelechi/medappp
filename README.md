# MedFlow Dashboard

This folder contains a static React demo app served from `index.html`.

## Local preview

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the local server:
   ```bash
   npm run start
   ```
3. Open http://127.0.0.1:8000 in your browser.

> Local preview is only reachable from your machine. If you want others to access it, you must deploy it to a public host.

## Deploy with GitHub Pages

1. Create a GitHub repository and push this folder to it.
2. Update `package.json` with the correct `homepage` if desired (for example, `https://<username>.github.io/<repo-name>`).
3. Install dependencies:
   ```bash
   npm install
   ```
4. Deploy:
   ```bash
   npm run deploy
   ```

After deployment, share the GitHub Pages URL with others.

## Alternative public hosts

You can also deploy this static site with:
- Vercel
- Netlify
- Surge
- Firebase Hosting

Each of those services can publish the current folder and make the site publicly available.
