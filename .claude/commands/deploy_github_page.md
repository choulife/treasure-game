Deploy this project to GitHub Pages automatically. Follow these steps precisely:

## Step 1 — Check prerequisites

Run the following checks in parallel:
- `git remote -v` to see if a GitHub remote already exists
- `git status` to check the current git state
- Check if `gh-pages` is installed: `npm list gh-pages --depth=0 2>/dev/null || echo "not installed"`

## Step 2 — Gather repo info

If no remote exists, ask the user:
> "What is your GitHub repository name? (format: username/repo-name)"

If a remote exists, extract the repo name from the remote URL to derive the base path.

## Step 3 — Install gh-pages if needed

If `gh-pages` is not in devDependencies, install it:
```bash
npm install --save-dev gh-pages
```

## Step 4 — Update vite.config.ts base path

GitHub Pages serves from `/<repo-name>/`, so Vite's `base` must be set accordingly.

Read `vite.config.ts` and update (or add) the `base` field inside `defineConfig`:
```ts
base: '/<repo-name>/',
```
Replace `<repo-name>` with the actual repository name (the part after the `/` in `username/repo-name`).

## Step 5 — Add deploy script to package.json

Read `package.json` and add this script if not already present:
```json
"deploy": "npm run build && npx gh-pages -d build"
```

## Step 6 — Initialize git if needed

If there is no git repo yet:
```bash
git init
git add .
git commit -m "Initial commit"
```

## Step 7 — Set up GitHub remote if needed

If no remote named `origin` exists, add it:
```bash
git remote add origin https://github.com/<username>/<repo-name>.git
```

Make sure the main branch is pushed:
```bash
git add -A
git commit -m "Configure for GitHub Pages deployment" 2>/dev/null || true
git branch -M main
git push -u origin main
```

## Step 8 — Deploy to GitHub Pages

```bash
npm run deploy
```

This builds the project and pushes the `build/` folder to the `gh-pages` branch on GitHub.

## Step 9 — Enable GitHub Pages in repo settings

After deploying, remind the user to:
1. Go to the GitHub repo → **Settings** → **Pages**
2. Under **Branch**, select `gh-pages` and folder `/ (root)`
3. Click **Save**

The site will be live at: `https://<username>.github.io/<repo-name>/`

## Step 10 — Confirm success

Print a summary:
- The deployed URL
- Any errors encountered
- A reminder to enable Pages in GitHub settings if it's the first deploy
