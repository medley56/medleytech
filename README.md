# Medley Technologies website

The company website: one static page plus a thank-you page, no build step. GitHub Pages serves the `docs` folder.

| File | What it is |
|---|---|
| `docs/index.html` | The whole site: content, styles and form script |
| `docs/thankyou.html` | Where the form sends people after a message goes through |
| `docs/logo.svg` | The logo for teal backgrounds |
| `docs/favicon.svg`, `favicon.png`, `apple-touch-icon.png` | Browser tab and phone icons |
| `docs/CNAME` | The custom domain |
| `docs/.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Edit

Open the repo in VS Code and choose **Reopen in Container**. The site is served at http://localhost:8000. Refresh the browser to see changes, or run **Live Preview: Show Preview** for a view that refreshes itself.

Without a container:

```sh
python3 -m http.server 8000 --directory docs
```

## Contact form

Messages go through [Web3Forms](https://web3forms.com). Its access key is in `docs/index.html`, in the hidden `access_key` field. The key is safe to publish. Keep the destination email address out of this repo.

In the Web3Forms dashboard, choose hCaptcha as the spam protection. Otherwise the check isn't enforced. hCaptcha doesn't run on localhost, so test sending on the live site.

## Publish

In **Settings > Pages**, deploy from the `main` branch and the `/docs` folder. After that, every push to `main` updates the site.
