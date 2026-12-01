# bokondo.net

CV site for Glenn Bokondo. Live at [bokondo.net](https://bokondo.net). Contact: glenn@bokondo.net.

Static HTML and one stylesheet, no build step. Vercel deploys `main` to production; other branches get preview URLs.

## Layout

```
index.html        Home: headline, what I get hired for, work shipped, how I work, background, toolbox, writing
about/index.html  About: the story in headed sections, proof points, contact
nl/               Dutch versions (nl/index.html, nl/over/index.html)
style.css         Shared stylesheet: tokens, dark scheme, print styles
vercel.json       Security headers
DESIGN-BRIEF.md   Register and structure (visual direction superseded, see its header)
```

## Gotchas

- Vercel serves `style.css` with a four-hour cache and ignores the `Cache-Control` override in `vercel.json` (the security headers do apply). After every CSS edit, bump the `?v=` on the stylesheet link in all four pages.
- Facts on the site trace to my private CV source. Keep the two consistent, and keep the EN and NL pages in step.
