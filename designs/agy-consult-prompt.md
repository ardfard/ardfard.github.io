Second opinion wanted, do NOT edit any files. This is a Hakyll blog (templates/default.html, index.html, css/default.css, site.hs). You earlier wrote designs/DESIGN-SUGGESTIONS.md and the mockup designs/home-redesign.png. The homepage now has 8 projects (Kanjinomic, 文アマ, Jyosyu, Suugaku, ngoding, Tulis, Chitan, Ogre Engine), not 6, and keeps "Hello there!" as the H1 on purpose (Star Wars reference; a hover "General Kenobi!" reply and console easter egg are being added).

Claude (another agent) proposes to apply only this subset now:
A. Contrast: light --text-faint #8f887f -> #716b62; dark --text-faint #837c72 -> #948c81 in BOTH dark blocks. Leave --text-muted alone.
B. Keep "Hello there!" H1, but make the lead intro more prominent (larger, --text colour instead of muted).
C. Widen ONLY the homepage to ~56rem (not 64rem) via a body/page class, keeping intro text at 40rem measure; posts stay 40rem.
D. Project cards: 2 columns on the wide homepage (8 items -> 4 rows), bordered cards on --bg-surface, no glyph icons, no tinted full-bleed band; about page's .projects untouched.
E. "Recent posts" heading with inline "All posts →" link; tabular-nums dates.
F. Scope hyphens:auto to article prose; https Hakyll footer link.
Deferred, left for the owner: dropping Tangerine/brand tagline (it's personality), logo.svg size, active-nav state, date-left post rows, Now rail.

Please critique: what would you change, drop, or add, and why? Specifically: 2 vs 3 columns for 8 cards at 56rem; glyph icons yes/no; whether the tinted band is worth the template complexity; anything that risks regressions on other pages or dark mode. Keep the answer under 400 words, as a list.
