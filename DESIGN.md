# Design system

## Direction

The public developer page is a one-screen silkscreen colophon, not an app catalogue. Its layered print plates give “Jeszcze Raz” a visual echo without suggesting an application or a feature that was not provided.

## Color and material

- Stock: `#EEECE5` (`--stock`), a light uncoated-paper ground.
- Ink: `#171615` (`--ink`) for primary text and controls.
- Pink plate: `#DF2868` (`--pink`) for overprint and registration.
- Signal yellow: `#F0DF38` (`--yellow`) for small, dark-backed marks and plate shapes.
- Yellow overprint ink: `#947F00` (`--yellow-ink`) for the offset wordmark layer on stock.
- Muted text: `#4F4B46` (`--muted`), kept at accessible contrast on the stock.

Use flat color, halftone dots, crop marks, and slightly misregistered plate edges. Avoid gradients, glass, generic game imagery, and card-based page structure.

## Type

- Display: `Impact`, `Haettenschweiler`, `Arial Narrow Bold`, then sans-serif. Keep the brand’s exact mixed casing in visible copy.
- Interface text: system sans-serif (`Segoe UI`, then Arial).
- Use strong scale contrast and tight display leading; retain generous line-height for supporting copy.

## Layout and interaction

- Keep the home page to one clear identity statement and one GitHub action; do not add invented app, contact, or privacy content.
- The footer carries one quiet text link to the privacy policy page. That page reuses the header, footer, stock and ink, uses an overprinted Impact title and a single readable text column, and shows its placeholder sections with a pink “Do uzupełnienia” tag until the real policy text is provided.
- Use a compact identity stamp, a large wordmark, and an abstract overprinted JRG plate. The plate is decorative and hidden from assistive technology.
- On narrow screens, stack the wordmark and action before the print artwork; do not force horizontal scrolling.
- Keep keyboard focus visible. The GitHub link is a native anchor and remains in the same tab.
- The plate-registration entrance is brief and decorative. Disable it for reduced-motion preferences.
