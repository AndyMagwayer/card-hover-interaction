# Scenery Card Hover Interaction

An interactive card layout with Hills, Forest, Desert and Ocean themes, plus an overlay for details and icon links.

**Open the demo.** Open [`index.html`](index.html) in a browser. Keep the sibling styles, scripts and assets with the page.

**What to try.** Move between the four cards to compare their image and overlay states.

**Project files.** [`main.css`](main.css).

## Image and caption editing

Each `figure.card` in [`index.html`](index.html) sets a `--image-src` and has a separate `figcaption` with `.info` and `.links`. If swapping an image, update its caption and attribution link together. If the remote photo does not load, check the URL before altering the hover styles.
