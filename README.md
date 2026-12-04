# koolapps.dev

A simple, responsive “Coming soon” holding page for **koolapps.dev**, with a
blue background and yellow text.

## Files

- `index.html` — page content and metadata.
- `styles.css` — colours, typography and responsive layout.

The site uses plain HTML and CSS. No JavaScript, external fonts, dependencies
or build step are required.

## Preview locally

Open `index.html` in a browser, or serve the repository with Python 3:

```sh
cd ~/koolapps.dev
python3 -m http.server 8080 --bind 127.0.0.1
```

Visit <http://127.0.0.1:8080/>. Press Ctrl+C to stop the preview server.
The loopback binding makes this preview available only on your computer.

## Customise

Edit the wording and metadata in `index.html`. Change the background and text
colours in the `:root` rule in `styles.css`:

- Blue background: `#0644a5`
- Yellow text: `#ffeb3b`

The page includes a mobile viewport, responsive text sizing and system fonts.

## Deploy

Upload `index.html` and `styles.css` together to a static web host, keeping
both files in the same directory and using `index.html` as the entry point.
No build command is needed.

Configure the host for `koolapps.dev`, update DNS as instructed by the hosting
provider, and enable a valid HTTPS certificate. The `.dev` top-level domain
is HSTS-preloaded, so browsers require HTTPS for the public site.

### GitHub Pages deployment

The workflow in `.github/workflows/deploy-pages.yml` deploys on pushes to
`main`, or manually from the Actions tab. It publishes only `index.html`
and `styles.css`, not the README or other repository files. Official GitHub
Actions are pinned to commit hashes, with Pages and OIDC permissions limited
to the deployment job.

**Activation is currently blocked:** GitHub rejected Pages setup on
2026-12-04 because the current account plan does not support Pages for this
private repository. The repository has not been made public.

To activate:

1. Use a GitHub plan that supports Pages for private repositories, or
   explicitly choose to make this repository public. A private source
   repository does not imply that its published Pages site will be private.
2. In the repository's **Settings → Pages → Build and deployment**, select
   **GitHub Actions** as the source.
3. Commit and push the workflow to `main`, or, once it is present on GitHub,
   open **Actions → Deploy to GitHub Pages → Run workflow**, selecting `main`.
4. Check that the deployment succeeds and open the URL reported by the
   `github-pages` environment. Without a custom domain, the expected URL is
   <https://adr41n.github.io/koolapps.dev/>.

For `koolapps.dev`, configure the custom domain in the repository's Pages
settings, configure the provider's DNS records as instructed by GitHub, and
enable **Enforce HTTPS** after certificate provisioning. Neither this
workflow nor a Git push changes DNS or sets the custom domain automatically.
