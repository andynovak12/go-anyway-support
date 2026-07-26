# Go Anyway — Privacy & Support Site

Static GitHub Pages site for the **Go Anyway** iPhone and Apple Watch app.

> Direction, not directions.

## Files

- `index.html` — landing page
- `privacy.html` — public Privacy Policy
- `support.html` — public Support page
- `styles.css` — shared styling
- `404.html` — not-found page
- `.nojekyll` — tells GitHub Pages to serve the files directly

## Required edits before publishing

Search the repository for:

```text
goanywayapp@gmail.com
```

Replace every occurrence with a real support email address that you actively monitor.

Review the Privacy Policy against the app that you actually ship. Update it before release if you add analytics, crash-reporting SDKs, accounts, cloud storage, advertising, subscriptions, or any other data handling not currently described.

## Publish with GitHub Pages

1. Create a new **public** GitHub repository, such as `go-anyway-support`.
2. Add these files to the root of its `main` branch.
3. Open the repository’s **Settings**.
4. Select **Pages** under **Code and automation**.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
6. Select branch **main**, folder **/(root)**, then click **Save**.
7. Wait for GitHub to publish the site.
8. The default site URL will normally be:

```text
https://YOUR_GITHUB_USERNAME.github.io/go-anyway-support/
```

Use these App Store URLs:

```text
Privacy Policy URL:
https://YOUR_GITHUB_USERNAME.github.io/go-anyway-support/privacy.html

Support URL:
https://YOUR_GITHUB_USERNAME.github.io/go-anyway-support/support.html
```

## Local preview

From this directory:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```
