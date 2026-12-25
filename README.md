# card-hover-interaction

Open [index.html](index.html) for the standalone CSS demo.

## Preserve accessible photo captions when changing the markup

Each root [index.html](index.html) figure places the landscape title and photographer name in a `figcaption`; the image URL itself is declared as an inline CSS variable rather than an `img` with an alt attribute. Keep the semantic figure/caption relationship when styling the cards. If an image carries information beyond its caption, add a meaningful alternative when implementing the visual layer.
