# card-hover-interaction

Open [index.html](index.html) for the standalone CSS demo.

## Check the local stylesheet before troubleshooting hover

The root [`index.html`](index.html) references [`main.css`](main.css), but that stylesheet is empty at the inspected revision. The four figures still declare their `--image-src` properties inline. A property declaration alone does not paint a background: a stylesheet needs to consume it. If a raw preview shows only text, first confirm CSS content was supplied rather than changing the photo URLs.
