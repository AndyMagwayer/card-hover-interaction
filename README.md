# card-hover-interaction

Open [index.html](index.html) for the standalone CSS demo.

## Use an appropriate caption wrapper

Each `figcaption` in [index.html](index.html) wraps an `h3` inside a `span.info`. A span is intended for phrasing content, not headings. For a reusable layout, keep the `figcaption` and its heading together but change the info wrapper to a div, then apply the layout through the class. This makes the HTML content model explicit without changing the attribution.
