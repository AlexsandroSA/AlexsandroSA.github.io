# Post page improvements: plan

Status (2026-12-18):
- PR 1 (items 1, 2, 4, 5, 6, 7): implemented and committed on `feat/post-page-improvements`.
- PR 2 (items 8–13): implemented, waiting for review (uncommitted).
- Item 3 (giscus ids): needs the site owner. Items 14, 15: optional, not done.

## What I found

- **The page just stops.** After the last paragraph there's nothing: no author, no link back to the list, no previous/next post, no footer. Comments are switched off because giscus has no `repo_id` set yet, so in practice the page ends on blank space.
- **The header doesn't stand out.** The description under the title uses the same style as body paragraphs, and the date is small and alone. There's no reading time, and the author only shows on 1 of the 6 posts.
- **The quote that opens every post looks like a plain block.** All 6 posts start with a quote, with the attribution typed inline ("… - Aristóteles"), so it isn't styled as a quote's source.
- **Some styles don't apply.** `.post-content > p:first-of-type` was meant to make the opening paragraph bigger, but plain `p` sets its own font size, so the result looks like any other paragraph. The `font-size` on `.post-content` is overridden the same way.
- **Images have no captions.** Only one has a title.
- **There's no syntax highlighting.** No post has code blocks yet, but it's a developer blog, so the first one will look plain.
- **The page doesn't respect the "reduce motion" system setting.** The fade-in plays even when the visitor has it turned on.
- **Shared links have no preview image.** Posts have no `image:` in their front matter, so LinkedIn and Twitter cards appear without a picture.

## Suggestions, by priority

### P1: Finish the page (highest value)

1. **Post footer.** Add a short author box (photo, one line from `strings.yml`, LinkedIn/GitHub links) and a "← Voltar para os posts" link.
2. **Previous/next navigation.** Two cards showing the titles of the older and newer posts. Jekyll provides `page.previous` and `page.next`, so this needs no plugin.
3. **Turn on comments.** Fill in `giscus.repo_id` and `category_id` in `_config.yml`. Only the site owner can do this, from giscus.app.
4. **Site footer.** A small footer on every page with © year, RSS and social links, so pages don't end on empty space.

### P2: Better reading

5. **Header improvements:** style the description as a muted subtitle; put date, reading time and author on one meta line (reading time is computed in Liquid from the word count, e.g. "4 min de leitura"); default the author for every post in `_config.yml` instead of setting it per post.
6. **Opening quote.** Style the first blockquote as an epigraph: centered or indented, larger italic text, with the author on its own muted line. Posts would mark the author with `<cite>` or the kramdown `{: .epigraph}` syntax, which means small edits to the 6 posts.
7. **Fix the typography scale.** Remove the `font-size` from plain `p` so `.post-content` controls body size, which also makes the opening-paragraph style work. Limit line length to about 68 characters (`max-width: 68ch`) for easier reading.
8. **Link icons on headings.** A "#" appears on hover next to each `h2`/`h3` so readers can link to a section. Kramdown already generates the IDs; this only needs a small Liquid include plus CSS, no JavaScript.
9. **Image captions.** A post would write `{: .caption}` below an image, styled to match the existing `figcaption` style.

### P3: Polish and housekeeping

10. **Code highlighting.** Add a dark Rouge theme in a new `_sass/components/_syntax.scss` that uses the existing color tokens.
11. **Reduced motion.** Turn off the fade-in when the visitor's system asks for less motion (`prefers-reduced-motion`).
12. **Preview images.** Add `image:` to each post's front matter, plus a default in `_config.yml`, so jekyll-seo-tag outputs og:image.
13. **Print styles.** A small `@media print` block: hide the header, footer and comments, use black text on white, and print link URLs.
14. **Reading progress bar (optional).** A thin yellow bar under the header. Modern browsers can do this in CSS alone (`animation-timeline: scroll()`); older ones just won't show it.
15. **Content pass (optional).** Fix typos in the old posts (e.g. "alcancar", "conseqüentemente") and the "Hoje, dia 23 de abril" line in a post dated May 23.

### What to skip

- **Table of contents.** The posts are 240 to 970 words, which is too short to need one.
- **Share buttons.** They add clutter; people copy links or use the share option on their phones.
- **Web fonts.** For a more editorial feel, a system serif stack (Charter, Georgia) for body text would do it at no download cost. Optional.

## How to split the work

- **PR 1 (P1 + 5–7):** post layout, author box, previous/next, site footer, header meta, epigraph and type fixes. New files: `_includes/post-footer.html`, `_includes/post-nav.html`, `_includes/footer.html`, `_sass/components/_post-nav.scss`, `_sass/components/_author.scss`, `_sass/layout/_footer.scss`.
- **PR 2 (8–13):** heading links, captions, syntax highlighting, reduced motion, preview images, print styles.
- Start after the CSS refactor pull request (`chore/css-structure`) is merged, so these build on the `_sass/` structure.

## Open questions

1. Which items to do? Recommendation: all of P1 and P2.
2. Author box: use `assets/img/brand.png` or a personal photo? A photo would need to be added.
3. Opening quote: OK to edit the 6 posts so the quote author is marked up separately?
4. Serif body font, or keep sans-serif?
