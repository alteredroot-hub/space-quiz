# Orbit — Space Quiz

Orbit is a lightweight, browser-based space exploration quiz. Answer ten questions, track your score, and replay the quiz. The page includes keyboard-accessible controls, dark-mode styling, and a motion preference toggle.

## Run locally

No build tools or dependencies are required. Open `index.html` directly in a modern web browser.

## Deploy with GitHub Pages

The GitHub Actions workflow in `.github/workflows/pages.yml` publishes `index.html` whenever changes are pushed to `main`. It also supports manual runs from the Actions tab.

For the first deployment, set the repository's **Settings → Pages → Build and deployment → Source** to **GitHub Actions**. The workflow declares the required `contents: read`, `pages: write`, and `id-token: write` permissions. Organization or repository Actions policies must allow the workflow to run and use these permissions.
