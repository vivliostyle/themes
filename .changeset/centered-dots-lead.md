---
"@vivliostyle/theme-bunko": patch
"@vivliostyle/theme-vertical-numbered-heading-graph": patch
---

Use an ellipsis instead of a period for the leader in the table of contents, so that the dots are in the middle of the line in vertical text. The space after the leader is also removed. To change the leader, override `--vs-toc--page-leader-content` in your CSS.

In `theme-bunko`, the page numbers in the table of contents are now set horizontally (`text-combine-upright: all`). If you changed them to kanji numerals, add `:is([id='toc'], [role='doc-toc']) li > a::after { text-combine-upright: none }` to your CSS.
