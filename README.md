# Discrete Math Studio — GitHub Edition

Created by Hafiza Bushra Batool.

## Project files

- `index.html` — website structure and content.
- `styles.css` — extracted CSS styling.
- `script.js` — extracted JavaScript functionality and interactive laboratories.
- `sql/` — companion SQL examples and database schema.
- `TEST_REPORT.md` — available project test report.

## Run locally

Keep `index.html`, `styles.css`, and `script.js` in the same folder. Open `index.html` in a modern browser. The SQL workbench loads the SQL.js browser library from a public CDN, so an internet connection is needed for that part. Other website features are local.

## Publish with GitHub Pages

1. Create a GitHub repository, for example `discrete-math-studio`.
2. Upload the contents of this folder to the repository root (not the ZIP file itself).
3. Ensure `index.html`, `styles.css`, and `script.js` are all in the repository root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Choose branch `main` and folder `/ (root)`, then save.
7. Wait for GitHub Pages to publish and open the URL shown in Settings → Pages.

## Important notes

- The project uses JavaScript, not Java. JavaScript is the browser programming language that powers the interactive tools.
- CSS and JavaScript were originally embedded inside the single HTML file. This GitHub edition separates them into `styles.css` and `script.js` and links them from `index.html`.
- The SQL workbench uses SQLite through SQL.js in the browser. It is not a live PostgreSQL server. The PostgreSQL `.sql` file is a separate schema script for use in a PostgreSQL environment.
- Do not upload database passwords, API keys, or private credentials to a public repository.
