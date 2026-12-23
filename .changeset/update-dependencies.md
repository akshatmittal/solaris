---
"solariskit": patch
---

Update `@stylexjs/stylex` to 0.19.2. Media-query and pseudo-element selectors in `styles.css` now have lower specificity. The components look the same, but if your CSS overrides these Solaris styles, check that the result is still what you want.
