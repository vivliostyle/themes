---
"@vivliostyle/theme-academic": patch
"@vivliostyle/theme-slide": patch
---

Move the height of the cover from `@page cover` to `@media print`. Style rules are not allowed in `@page` rules, and only Vivliostyle.js up to v2.47.2 applied them.
