You are reviewing the design of a personal blog (Hakyll static site) in this repo: templates/default.html, index.html, css/default.css, posts/.
The homepage is being changed to: a short intro ("Principal Engineer at Doitpay, building payment infrastructure for Indonesia"), a "Projects" showcase of 6 side projects (Kanjinomic, Suugaku, ngoding at code.ngublag.com, 文 at 文.ngublag.com, Chitan, Tulis), then recent posts.

Do this:
1. Read the templates and CSS to understand the current look (warm paper palette, Source Serif 4, reading-first).
2. Use the pen.dev CLI (`pen`, already installed and logged in) to create a homepage redesign mockup:
   pen --out designs/home-redesign.pen --prompt "Homepage redesign for ngublag, the personal blog of Ardin, a principal engineer at Doitpay building Indonesian payments. It has a short intro, a showcase of side projects (Kanjinomic, Suugaku, ngoding, 文, Chitan, Tulis), and recent posts." --export designs/home-redesign.png --export-scale 2
   Use a 600000ms+ timeout; it takes several minutes.
3. Write designs/DESIGN-SUGGESTIONS.md: a prioritized list of concrete design improvements for the existing CSS/templates (with what to change and why), referencing the mockup. Do NOT edit any file outside designs/.
