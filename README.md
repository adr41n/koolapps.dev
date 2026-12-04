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

Pushing this repository does not deploy the page or configure DNS/HTTPS.
There is currently no automated deployment workflow.
