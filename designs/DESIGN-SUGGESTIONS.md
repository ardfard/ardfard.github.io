# Homepage Redesign Review & Concrete Suggestions

**Mockup reference:** [`designs/home-redesign.png`](./home-redesign.png) ([source `.pen` file](./home-redesign.pen))  
**Scope reviewed:** [`templates/default.html`](../templates/default.html), [`index.html`](../index.html), [`templates/post-list.html`](../templates/post-list.html), [`css/default.css`](../css/default.css), [`site.hs`](../site.hs), [`about.markdown`](../about.markdown), and post frontmatter under `posts/`.

---

## 1. Current Strengths & Mockup Alignment ("Adopt vs. Adapt")

The current stylesheet ([`css/default.css`](../css/default.css)) already gets the core reading experience right: a restful warm-paper ground (`--bg: #fbf9f5`, `--text: #26231f`), zero-JS dark mode synchronized across `:root[data-theme="dark"]` and `@media (prefers-color-scheme: dark)` (lines 60–114), a well-tuned reading measure (`--measure: 40rem`, line 48), zero-specificity `:where()` prose resets (lines 336–343), and Pandoc/Skylighting syntax tokens.

Meanwhile, [`index.html`](../index.html) currently renders `title: Hello there!`, a `<p class="lead">` intro mentioning Doitpay, a `<div class="projects">` grid reused from `about.markdown` (currently listing 5 entries: Kanjinomic, 文アマ at `xn--8pv.ngublag.com`, Suugaku at `suugaku.ngublag.com`, ngoding at `code.ngublag.com`, and Chitan, with Tulis yet to be added), and `<ul class="post-list">` via `templates/post-list.html`.

The generated mockup ([`designs/home-redesign.png`](./home-redesign.png)) shows how to elevate that structure into an intentional front door for Ardin's engineering work and side tools:

| Aspect | What `home-redesign.png` does | Recommendation for `ngublag.com` |
| --- | --- | --- |
| **Page architecture** | Full-bleed bands: Hero + "Now" rail → tinted `3×2` Projects showcase → Recent writing → Footer | **Adopt structure**, breaking the homepage layout out of `--measure: 40rem` while keeping post prose at `40rem`. |
| **Palette & dark mode** | Pure `#FFFFFF` ground, `#F4F4F2` band, `#C8361D` vermilion accent, `#14161A` ink (light-only mockup) | **Adapt to existing tokens**: preserve warm paper (`--bg: #fbf9f5` / `#171614`) and `--accent: #2e6288` / `#8ab6da` for links; use existing `--bg-subtle` (`#f2eee6` / `#24231f`) for the Projects band and `--fig-amber` (`#9c5620` / `#e0a06a`) sparingly for eyebrows/glyph marks. |
| **Typography** | `Instrument Serif` + `Inter` + `JetBrains Mono` + `Noto Serif JP` | **Adapt**: keep `Source Serif 4` + `--font-ui` + `--font-mono` (`css/default.css` lines 42–46) so the homepage matches articles and avoids 3 extra webfont payloads; add a clean CJK fallback stack for `漢` and `文`. |
| **Header & branding** | `ngublag /ŋu·blag/` + 5 nav links (`Writing`, `Projects`, `Courses`, `About`, `RSS`), no avatar or theme toggle | **Adapt**: keep existing routes (`Home`, `Posts`, `Courses`, `About`), `images/logo.svg`, and `#themeToggle`; drop/replace the cursive `Tangerine` `.brand-tag` and add active nav states. |
| **Copy & metadata** | Placeholder "Now" bullets, invented project tags (`Extension`, `macOS`, `Writing`), post excerpts + `#tag` | **Replace placeholders** with Ardin's real copy and links (`doitpay.co`, `kanjinomic.com`, `suugaku.ngublag.com`, `code.ngublag.com`, `xn--8pv.ngublag.com` / `文.ngublag.com`, `Chitan`, `Tulis`) and metadata Hakyll actually produces today. |

---

## 2. Prioritized Concrete Design Improvements

### P0 — Core Homepage Structure & High Impact

#### P0.1 Replace the generic `"Hello there!"` `<h1 class="page-title">` with a purpose-built Hero + Intro
- **Where:**
  - [`templates/default.html`](../templates/default.html#L7) (`<title>$title$ &middot; ngublag</title>`) and line 65 (`<h1 class="page-title">$title$</h1>`)
  - [`index.html`](../index.html#L1-L5) (`title: Hello there!` and `<p class="lead">`)
  - [`css/default.css`](../css/default.css#L157-L162) (`.wrap`), lines 310–317 (`.page-title`), lines 796–799 (`p.lead`)
- **What to change:**
  1. In [`templates/default.html`](../templates/default.html), allow the homepage to override `<title>` and suppress the default `<h1 class="page-title">` wrapper:
     ```html
     <title>$if(pageTitle)$$pageTitle$$else$$title$ &middot; ngublag$endif$</title>
     ```
     and around line 65:
     ```html
     <main class="page$if(pageClass)$ $pageClass$$endif$" id="main">
         <div class="wrap$if(wideLayout)$ wrap--wide$endif$">
             $if(hidePageTitle)$$else$<h1 class="page-title">$title$</h1>$endif$
             <div class="content">
                 $body$
             </div>
         </div>
     </main>
     ```
     *(If using a full-bleed tinted band for Projects as in [`designs/home-redesign.png`](./home-redesign.png), optionally support `$if(rawLayout)$$body$$else$<div class="wrap">...</div>$endif$` so each homepage band can wrap its own `.wrap--wide` inner container.)*
  2. In [`index.html`](../index.html), replace `title: Hello there!` with `pageTitle: "ngublag · Ardin Fardiansyah"`, `hidePageTitle: true`, and structure a dedicated `.home-hero` block:
     - **Eyebrow** (`<p class="hero-eyebrow">`): `"Ardin Fardiansyah · Principal Engineer at Doitpay"` (tracked uppercase `--font-ui` or `--font-mono`, tinted with `--fig-amber` like the mockup's `HI, I'M ARDIN` eyebrow).
     - **Display `<h1>`** (`class="hero-title"`): `"Principal Engineer at Doitpay, building payment infrastructure for Indonesia."` (in `Source Serif 4`, `font-size: clamp(2rem, 1.5rem + 2.4vw, 3.25rem)`, `line-height: 1.08`, `letter-spacing: -0.022em`, `text-wrap: balance`).
     - **Lead bio** (`class="hero-lead"`): keep the existing concise framing about building small learning tools outside work and writing in public, constrained to `max-width: var(--measure)`.
     - **Optional right rail (`.hero-now`)**: inspired by the mockup's `300px` `"NOW"` rail (`2px solid var(--fig-amber)` or `var(--accent)` left border), placed in a two-column desktop grid (`grid-template-columns: minmax(0, 1fr) 17rem; gap: 3rem; align-items: end;`) above `52em` and stacked below on smaller viewports. Keep it to 2–3 real items (Doitpay payments, Kanjinomic / 文アマ, technical writing) so the hero stays compact above the fold.
- **Why:** `index.html` currently renders `"Hello there!"` as the page's primary `<h1>` and browser `<title>`, which wastes the strongest typographic slot on a generic greeting. The mockup's asymmetric display headline immediately establishes Ardin's role and domain while keeping the warm serif voice intact.
- **Caveats:** Keep `hidePageTitle` opt-in on `index.html` so `posts/*`, `posts.html`, `courses.html`, and `about.markdown` continue rendering `<h1 class="page-title">$title$</h1>` unchanged.

---

#### P0.2 Introduce a wider homepage container (`.wrap--wide`) without widening article prose
- **Where:**
  - [`css/default.css`](../css/default.css#L48-L50) (`--measure: 40rem;`), lines 157–162 (`.wrap`)
  - [`templates/default.html`](../templates/default.html#L33), line 64, line 73
- **What to change:**
  - Add `--measure-wide: 64rem;` (`1024px`) in `:root`.
  - Add `.wrap--wide { max-width: calc(var(--measure-wide) + 2 * var(--gutter)); }` (applying it consistently across `.header-inner`, homepage sections, and `.footer-inner` when `$wideLayout$` is set so all page edges align vertically, matching [`designs/home-redesign.png`](./home-redesign.png)).
  - Constrain long-form prose and intro copy inside `.wrap--wide` (`article`, `p.lead`, `.hero-lead`) to `max-width: var(--measure)` (`40rem`).
- **Why:** The mockup uses a `1280px` canvas (`1088px` inner width) so the Hero + Now rail and the `3×2` Projects grid have room to breathe. Inside the current `40rem` (`640px`) `.wrap`, a 3-column grid yields `~195px` cards, forcing cramped multi-line wrapping; even the current 2-column `.projects` list in `index.html` feels tight when titles, stack tags, and 2-line descriptions compete for horizontal space.
- **Caveats:** Because [`css/default.css`](../css/default.css#L340-L343) uses `.content > * + * { margin-top: 1.4em; }` and `.content :where(...) { margin: 0; }`, either keep homepage bands outside `.content` or give `.home-hero`, `.project-band`, and `.home-posts` explicit margins/paddings so flow spacing does not collapse or double up.

---

#### P0.3 Upgrade the homepage `.projects` list into a dedicated 6-card typographic `.project-grid`
- **Where:**
  - [`index.html`](../index.html#L7-L40) (currently reusing `.projects` from `about.markdown`)
  - [`css/default.css`](../css/default.css#L1015-L1062) (About's `.projects`), lines 1066–1121 (About's `.portfolio`)
- **What to change:**
  Right now `index.html` reuses `.projects` (a plain two-column border-bottom list designed for `about.markdown`'s 8 GitHub links) and has 5 items, leaving an empty bottom-right cell. Instead of stretching `.projects` or using heavy screenshot `.portfolio-card` thumbnails, add a dedicated `.project-band` + `.project-grid` for the 6 homepage projects (`Kanjinomic`, `Suugaku`, `ngoding` at `code.ngublag.com`, `文` / `文アマ` at `文.ngublag.com`, `Chitan`, and `Tulis`):
  1. **Tinted band separation:** Wrap the section in a subtle surface band (`background: var(--bg-subtle); border-block: 1px solid var(--rule); padding-block: 3.5rem;`), echoing the `#F4F4F2` band in [`designs/home-redesign.png`](./home-redesign.png) while working seamlessly in dark mode (`#24231f`).
  2. **Symmetric `3 → 2 → 1` responsive grid:**
     ```css
     .project-grid {
         display: grid;
         grid-template-columns: repeat(3, minmax(0, 1fr));
         gap: 1.25rem;
         margin: 1.5rem 0 0;
     }
     @media (max-width: 56em) {
         .project-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
     }
     @media (max-width: 34em) {
         .project-grid { grid-template-columns: 1fr; }
     }
     ```
     Once `Tulis` is added alongside the 5 projects already in `index.html`, all 6 cards fill a balanced `3×2` desktop grid and `2×3` tablet grid with zero orphan cells.
  3. **Typographic glyph cards (`.project-card`):**
     - Surface: `background: var(--bg-surface); border: 1px solid var(--rule); border-radius: var(--radius); padding: 1.35rem 1.4rem; display: flex; flex-direction: column; height: 100%; text-decoration: none; color: var(--text); transition: border-color 0.15s ease, transform 0.15s ease;`
     - Hover/focus state: `border-color: var(--accent); transform: translateY(-1px);` (preserving the existing `prefers-reduced-motion` override at line 129).
     - **Top row (`.project-card-top`)**: distinctive typographic mark/glyph on the left (`font-size: 1.75rem; line-height: 1; color: var(--fig-amber);` — e.g., `漢` for Kanjinomic, `∑` for Suugaku, `</>` in `--font-mono` for ngoding, `文` for 文/文アマ, `◐` for Chitan, `✎` for Tulis) paired with a right-aligned **stack or domain cue + `↗`** (`kanjinomic.com ↗`, `suugaku.ngublag.com ↗`, `code.ngublag.com ↗`, `文.ngublag.com ↗`, etc., in `--font-mono` / `--font-ui` at `0.72rem`). That keeps the mockup's clean top-row metadata slot while replacing its placeholder labels (`Extension`, `macOS`, `Writing`) with real destinations or tech stacks.
     - **Title (`.project-card-title`)**: `font-size: 1.125rem; font-weight: 600; color: var(--text); margin: 0.9rem 0 0.35rem;`.
     - **Description (`.project-card-desc`)**: `font-family: var(--font-ui); font-size: 0.875rem; line-height: 1.55; color: var(--text-muted); margin: 0;`.
  4. **Explicit CJK font handling for `漢` and `文`:**
     - Add `--font-cjk: "Hiragino Mincho ProN", "Yu Mincho", "Noto Serif CJK JP", "Noto Serif JP", serif;` (or `lang="ja"` on the Japanese glyphs/titles `漢` and `文アマ`) so `文` renders with crisp, consistent stroke weight across macOS, Linux, and Windows instead of falling back to mismatched system sans fonts.
- **Why:** Reusing `about.markdown`'s bare `.projects` list on the homepage treats flagship side products the same as small archival GitHub repos, lacks visual separation from the post list right below it, and leaves an unstyled 5th-cell gap. Typographic glyph cards match [`designs/home-redesign.png`](./home-redesign.png)'s scannable card hierarchy without adding heavy screenshot images.
- **Caveats:**
  - Leave `.projects` and `.portfolio` untouched in `css/default.css` so `about.markdown` does not regress.
  - Because `.content a` (`css/default.css` lines 370–377) applies `color: var(--accent)` and underline rules, ensure `.project-card` either sits outside `.content` or overrides `.content a.project-card` cleanly.

---

### P1 — Visual Hierarchy, Accessibility & Component Polish

#### P1.1 Fix WCAG AA contrast failures on `--text-faint` in both Light and Dark themes
- **Where:** [`css/default.css`](../css/default.css#L16-L17), lines 66–67 (`:root[data-theme="dark"]`), lines 94–95 (`@media (prefers-color-scheme: dark)`), and callers including `.post-list-date` (line 783), `h2.section-heading` (line 807), `.project-lang` (line 1048), `.footer-note` / `.site-footer` (line 1152), and `p.post-meta` (line 324).
- **What to change:**
  Update `--text-faint` (and adjust `--text-muted` slightly in light mode to maintain tonal separation):
  - **Light theme (`:root`, lines 16–17):**
    - `--text-muted`: `#6d675f` → `#5c574f` (`6.81:1` on `--bg`, `6.19:1` on `--bg-subtle`)
    - `--text-faint`: `#8f887f` → `#716b62` (`5.02:1` on `--bg`, `4.56:1` on `--bg-subtle`)
  - **Dark theme (BOTH `:root[data-theme="dark"]` lines 66–67 AND `@media (prefers-color-scheme: dark)` lines 94–95):**
    - `--text-faint`: `#837c72` → `#948c81` (`5.45:1` on `--bg`, `5.08:1` on `--bg-surface`, `4.74:1` on `--bg-subtle`)
    - Optionally raise `--text-muted` slightly from `#a29a8e` to `#b2aa9e` to keep clear hierarchy above `#948c81`.
- **Why:** Computed WCAG contrast checks confirm the current light `--text-faint` (`#8f887f`) is only **3.33:1** on `#fbf9f5` and **3.03:1** on `#f2eee6` — well below the **4.5:1** AA threshold for small text (`0.7rem` `.project-lang`, `0.75rem` `.post-list-date`, `0.8125rem` section headings and footer notes). Current dark `--text-faint` (`#837c72`) is **4.38:1** on `#171614`, also below `4.5:1`. Fixing these tokens upgrades every metadata label site-wide at once.
- **Caveats:** As warned in `css/default.css` lines 53–59, **every** dark token edit must be duplicated identically in both `:root[data-theme="dark"]` and `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) { ... } }`.

---

#### P1.2 Pair the Recent Posts heading with `"All posts →"` and refine `ul.post-list` scannability
- **Where:**
  - [`index.html`](../index.html#L42-L46)
  - [`templates/post-list.html`](../templates/post-list.html#L1-L10)
  - [`css/default.css`](../css/default.css#L739-L816)
  - [`site.hs`](../site.hs#L74-L76), [`site.hs`](../site.hs#L90-L93), and `posts/` frontmatter
- **What to change:**
  1. **Header + Archive link pairing:** Replace the standalone `<h2 class="section-heading">Recent posts</h2>` + trailing `<p class="more-link">…or browse the <a href="/posts.html">full archive</a>.</p>` in `index.html` with a flex `.section-head` row mirroring the mockup's `Posts Head` (`Recent writing` + `All posts →`):
     ```html
     <div class="section-head">
         <h2 class="section-heading">Recent posts</h2>
         <a class="section-more" href="/posts.html">All posts &rarr;</a>
     </div>
     ```
     Style `.section-head` with `display: flex; align-items: baseline; justify-content: space-between; gap: 1rem; margin-bottom: 0.75rem;` and zero out `.content > h2.section-heading`'s hardcoded `margin-top: 3.5em` (line 808) when nested inside `.section-head`.
  2. **Post row alignment & hover cues (`css/default.css` lines 739–792):**
     - Add `font-variant-numeric: tabular-nums;` to `.post-list-date` so numbers align cleanly across rows.
     - Consider switching homepage post rows to the mockup's **date-left grid** (`grid-template-columns: 8.5rem minmax(0, 1fr)` on desktop, stacking cleanly below `34em`) so dates form a crisp vertical rail on wider screens instead of sitting far away at the right edge of a `1024px` container.
     - Consider formatting homepage dates slightly more compactly (`"%b %e, %Y"` or `"%b %Y"`, compared to `"%B %e, %Y"` in `site.hs` line 92) and tuning `take 6` (`site.hs` line 76) to `take 4` or `take 5` to balance vertical weight with the 6-card Projects section.
  3. **Excerpts & tags (`description:` / `tags:` in `posts/`):**
     - The mockup displays a 1-line excerpt and `#tag` per post row. Currently **only 2 of the 14 posts** (`2026-02-01-stream-processing.markdown` and `2026-08-18-postgres-isolation-levels.markdown`) include `description:` in frontmatter, and `tags:` is a raw comma-separated string (`"locks, synchronization, concurrency"`).
     - **Action:** Keep `templates/post-list.html` focused on title + date for `/posts.html`, and only add `$if(description)$<span class="post-list-desc">$description$</span>$endif$` on a dedicated homepage post-list partial once `description:` is backfilled for the latest 4–6 posts.
- **Caveats:** `templates/post-list.html` is shared by both `index.html` and `templates/posts.html`. Scoping excerpts or date-left styling via a homepage wrapper class (`.home-posts .post-list`) or separate partial keeps the full 14-post archive compact.

---

#### P1.3 Refine Header branding, add active-nav styling, and drop the `Tangerine` webfont
- **Where:**
  - [`templates/default.html`](../templates/default.html#L25), lines 32–61 (`.site-header`)
  - [`css/default.css`](../css/default.css#L188-L301)
- **What to change:**
  1. **Replace `.brand-tag` / drop `Tangerine` (`templates/default.html` lines 25 & 38, `css/default.css` lines 233–237 & 299):**
     - The site loads `Tangerine:wght@700` solely for `.brand-tag` (`"Brothel for Slaking Intellectual Lusts"`), which is already hidden on narrow viewports (`max-width: 34em`) and clashes tonally with a Principal Engineer / payment-infrastructure homepage.
     - **Recommendation:** Adopt the mockup's understated brand treatment (`ngublag` + `/ŋu·blag/` in `--font-mono` at `0.75rem`, or a concise engineering subtitle in `--font-ui`) and remove `Tangerine` from the Google Fonts request on line 25 of `templates/default.html`. That saves an entire font family download and keeps mobile and desktop headers consistent.
  2. **Add active-page state on `.site-nav a`:**
     - `.site-nav a` (`css/default.css` lines 247–259) defines `:hover` and `:focus-visible`, but has **no active route styling**. Add:
       ```css
       .site-nav a[aria-current="page"] {
           color: var(--text);
           background: var(--bg-subtle);
           font-weight: 600;
       }
       ```
       backed by simple context flags (`activeHome`, `activePosts`, `activeCourses`, `activeAbout`) in `site.hs`.
  3. **Tighten header/hero transition & touch target:**
     - Keep `#themeToggle` (`templates/default.html` lines 47–58) and bump its dimensions slightly from `2rem` to `2.25rem` (`36px`) for better touch ergonomics.
     - Remove `.site-header`'s `margin-bottom: 3rem` (`css/default.css` line 191) on the homepage (`body.is-home .site-header { margin-bottom: 0; }`) so the hero section can govern its own top padding cleanly below the header border.
- **Caveats:** `images/logo.svg` currently wraps a `1280×960` embedded JPEG inside an SVG container (`~140 KB`), rendered at `40×40`. Replacing it with a compact vector SVG or appropriately sized raster image is a quick bandwidth win alongside dropping `Tangerine`.

---

### P2 — Micro-Typography, CSS Hygiene & Cleanup

#### P2.1 Scope `hyphens: auto` to article prose only
- **Where:** [`css/default.css`](../css/default.css#L345-L347)
- **What to change:** Change `.content p { hyphens: auto; }` to `.content article p { hyphens: auto; }` (or explicitly set `hyphens: none;` on `.hero-lead`, `.hero-eyebrow`, `.project-card`, and `p.lead`).
- **Why:** Auto-hyphenation helps narrow multi-paragraph article prose, but breaks short 1–2 line hero intros and project card descriptions mid-word.

#### P2.2 Decouple bespoke homepage sections from `.content` flow rules
- **Where:** [`templates/default.html`](../templates/default.html#L64-L69), [`css/default.css`](../css/default.css#L336-L368)
- **What to change:**
  Lines 336–368 apply zero-margin `:where(...)` resets, `.content > * + * { margin-top: 1.4em; }`, and `.content h2 { margin: 2.75em 0 0; }`. Adding `$if(rawLayout)$$body$$else$<div class="wrap">...<div class="content">$body$</div></div>$endif$` in `templates/default.html` lets `index.html` compose full-width bands (`.home-hero`, `.project-band`, `.home-posts`) without fighting prose flow spacing or `.content a` link underlines.

#### P2.3 Footer HTTPS fix & hover/focus consistency
- **Where:** [`templates/default.html`](../templates/default.html#L80), [`css/default.css`](../css/default.css#L1147-L1182)
- **What to change:**
  1. Update `http://jaspervdj.be/hakyll` on line 80 of `templates/default.html` to `https://jaspervdj.be/hakyll`.
  2. Apply matching `.wrap--wide` alignment on `.footer-inner` when `$wideLayout$` is active so the footer aligns with the header and 3-column project grid.

---

## 3. Suggested Implementation Order (When Ready to Code)

1. **Tokens & accessibility baseline (`css/default.css`)**: Upgrade `--text-faint` / `--text-muted` in light + both dark-mode blocks, add `--measure-wide` and `--font-cjk`, scope `hyphens: auto` to `article p`, and add `[aria-current="page"]` nav styling.
2. **Template & Hakyll hooks (`templates/default.html`, `site.hs`)**: Support `$pageTitle$`, `$hidePageTitle$`, `$wideLayout$` / `$rawLayout$`, active nav indicators, drop `Tangerine` from Google Fonts, switch the Hakyll footer link to HTTPS, and optionally format homepage dates concisely.
3. **Homepage sections (`index.html`, `css/default.css`)**: Implement `.home-hero` (with optional `.hero-now`), `.project-band` + `.project-grid` (6 cards covering `Kanjinomic`, `Suugaku`, `ngoding`, `文` / `文アマ`, `Chitan`, and `Tulis`), and the paired `.section-head` + `ul.post-list` polish.
4. **Content polish (`posts/*.markdown`)**: Optionally backfill `description:` frontmatter on the newest 4–6 posts if you choose to surface 1-line post excerpts on the homepage.
