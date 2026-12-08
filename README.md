# IBRAHIM.AMIN — Personal Developer Portfolio

A static personal portfolio for Ibrahim Amin, built with HTML, CSS and vanilla JavaScript. No Node.js, build tools or dependencies are required.

## Preview locally on Windows

1. Extract this ZIP.
2. Open `index.html` in Chrome, Edge or Firefox.
3. For a local web-server preview, open PowerShell in this folder and run `py -m http.server 8000`.
4. Visit `http://localhost:8000`.

## Publish/update with GitHub Pages

Current free address: `https://057ibrahim.github.io/`

1. Open repository `057ibrahim/057ibrahim.github.io`.
2. Open the `ibrahimamin-website` folder in this ZIP.
3. Upload the *contents* of that folder directly to the repository root, not the enclosing folder.
4. In Settings > Pages, set the source to deploy from the `main` branch (root).
5. Wait for the GitHub Pages workflow to finish successfully.

## SEO files included

- `index.html`: descriptive title and meta description, correct canonical URL, Google Search Console verification tag, social metadata and Person/ProfilePage structured data.
- `robots.txt`: allows crawling and points to the sitemap.
- `sitemap.xml`: lists the canonical homepage.

## Google Search Console

After deployment, inspect the homepage URL in Search Console, run a live test, request indexing, and submit `sitemap.xml` in the Sitemaps report. A sitemap and indexing request help Google discover the page but do not guarantee indexing or a particular ranking.

## Contact form

The contact form prepares an email using the visitor's email application. It does not send messages directly or store them on a server.

## Before sharing publicly

Keep project descriptions accurate; add genuine screenshots, demos and public source-code links as projects mature. Do not publish credentials, API keys, customer information or confidential files.


## Search identity update (December 2026)

The homepage identifies the site owner as Ibrahim Amin and includes the public aliases `ibrahim057` and `Ibrahim Amin057`, plus the GitHub handle `057ibrahim`. The structured data uses the real name as `name` and the aliases as `alternateName`, consistent with Google's ProfilePage guidance.

These terms are included naturally in visible page copy and metadata. They do not guarantee rankings. Keep public profile names and links consistent across GitHub and LinkedIn, and add genuine project case studies as they become available.


## Troubleshooting: "Sitemap could not be read" in Search Console

1. Open `https://057ibrahim.github.io/sitemap.xml` in a normal browser tab. It must show the XML, not a 404 page.
2. If it shows 404, the files were uploaded inside a folder. `index.html`, `sitemap.xml`, `robots.txt`, `.nojekyll`, `styles.css`, `script.js` and `assets/` must sit directly in the repository root.
3. In the repository, open Actions and confirm the latest Pages deployment finished successfully (green tick).
4. In Search Console, remove the failed entry and submit the full URL: `https://057ibrahim.github.io/sitemap.xml`.
5. A newly submitted sitemap can show an error for a day or two before it is read. If the URL in step 1 works, wait and resubmit once.
6. The `.nojekyll` file tells GitHub Pages to publish the files as they are, with no Jekyll processing.
