---
"@vivliostyle/theme-academic": minor
"@vivliostyle/theme-bunko": minor
"@vivliostyle/theme-gutenberg": minor
"@vivliostyle/theme-slide": minor
"@vivliostyle/theme-techbook": minor
---

Set the default page size of each theme with `--vs-page--size`: A4 for `theme-academic`, A5 for `theme-bunko` and `theme-gutenberg`, A5 landscape (`210mm 148mm`) for `theme-slide`, and `182mm 257mm` for `theme-techbook`. Books that do not specify a page size are now laid out in these sizes instead of the default size of the viewer. To use another size, set `size` in `vivliostyle.config.js` or override `--vs-page--size` in your CSS.
