# Self-contained HTML slide rules
Reference for HTML-mode Slides decks. Read this file BEFORE writing any `<id>.html`. Each slide is one standalone, self-contained HTML file that the Studio renders directly: apart from the approved CDN libraries listed below, anything external or relative may render blank.

## Structure
- Each slide is a **complete standalone HTML document** — never a bare markup fragment. A fragment (or utility classes without their framework loaded) renders as unstyled text. Follow this skeleton:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <!-- CDN includes ONLY on slides that use them — see the approved list below -->
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    .slide-container { width: 1280px; min-height: 720px; background: #FFFFFF; display: flex; flex-direction: column; }
    /* all other styles go here */
  </style>
</head>
<body>
  <div class="slide-container">
    <!-- slide content -->
  </div>
</body>
</html>
```

- One slide per `<id>.html` file, self-contained at **1280x720**. Default to native CSS inlined in the `<style>` tag.
- Write each page with the native file `write` tool: one call carrying the complete document per page; use the `edit` tool for later targeted fixes. NEVER produce slide HTML via shell commands or Python/Node scripts, and never emit several pages from one call — such writes bypass the Slides file-edit hook, so the deck never registers that content (a page never written through the file tools stays `edit_pending`).
- Wrap the slide content in a single `<div class="slide-container">` with `width: 1280px; min-height: 720px; box-sizing: border-box`. Do NOT put CSS on `body`, and do NOT add padding to `.slide-container`.
- The slide `id` (from the outline) is lowercase letters/digits/underscore and is used verbatim as the `<id>.html` filename.

## Approved CDN libraries (the ONLY allowed external references)
- Chart.js: `<script src="https://cdn.jsdelivr.net/npm/chart.js@3.9.1"></script>`
- D3.js: `<script src="https://d3js.org/d3.v7.min.js"></script>`
- Font Awesome icons: `<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css" rel="stylesheet">`
- Google Fonts stylesheets (`fonts.googleapis.com`) for the font families named in the design brief that exist on Google Fonts. Use any other family the brief names exactly as written, with no stylesheet and no look-alike substitute, and end its `font-family` with the matching generic family (`sans-serif`, `serif`, or `monospace`).
- Tailwind CSS: `<script src="https://cdn.tailwindcss.com"></script>` — REQUIRED on any slide that uses Tailwind classes; utility classes carry no styling without it. Native CSS remains the default choice.

Include a library only on slides that use it. Any other script or style must be inline in the slide's `<script>` / `<style>`. Local files are only for images, SVG, and fonts: reference them by absolute path inside the workspace (Slides uploads nothing else, and present rejects other local files the slide would load).

## Not allowed
- No external references beyond the approved CDN list, no inline SVG, `<deck-stage>`, `@keyframes`, animations, transitions, hover-only behavior, or placeholders.

## Layout and overflow discipline
The canvas is fixed and rendered height is measured after every write/edit. The two failure modes are overflow and a top-heavy page (content crammed at the top, large empty bottom) — guard both:
- Inner containers use `min-height` instead of fixed `height` so overflow stays visible and measurable; never use `overflow: hidden` to mask it.
- Use only `padding-top` for vertical spacing — no `padding-bottom` anywhere.
- Give images, charts, and major layout regions explicit pixel dimensions; never size images with percentages or bare flex.
- Do not use `position: absolute` for main content containers.
- Fill the canvas vertically (except in a templated deck, which keeps the template page's layout): make `.slide-container` a flex column and give the content zone below the title `flex: 1`, distributing its children with `justify-content: space-between`/`space-evenly` or stretched grid rows so actual content reaches toward the bottom edge.
- Titles take at most two lines, and the last line never holds a single word (or a single CJK character). Check before writing: a line holds about box width ÷ (0.55 × size) Latin or Arabic characters, or box width ÷ size CJK characters. If it would break badly, break it yourself at a phrase boundary (`<br>`) and keep the title box where the layout puts it, so the rule or label beside it stays attached; if a phrase is still too long, lower the size, not below the low end of the brief's display or heading range (in a templated deck, a smaller font-size on that element, no smaller than 70% of the template's; without a brief or a template, a cover title not below 40 px); next, move the part after a colon or dash into the subtitle. If it still does not fit, lower a cover title below the brief's display range, but not below 52 px; last, shorten the title. Text never runs past its box or into another element: this outranks every size rule here and the brief's ranges.
- If content is genuinely sparse (except in a templated deck, where the template rules say what a page holds and nothing is added or moved to fill it), first lay it out with structure the page already has (numbered steps, definition cards, a two-column grid) at the largest size its Text role allows, then add one useful item the outline already supports (an example, a definition, a check question) or a native visual (an icon row, a key number, a small diagram); only then center the content block vertically with equal top and bottom whitespace — never leave it sitting at the top of an empty page.
- Align containers to a grid; use grid layouts to fill the page horizontally and distribute elements evenly instead of leaving trailing whitespace. In left/right layouts both columns end at the same height; in top/bottom layouts keep left/right whitespace equal.
- Keep every element — including decorative shapes, logos, and text — fully inside the container.

## Images
Images should raise the deck's visual quality; generate on-theme ones freely with `slides/generate_fast_cheap_image` (see the Visuals section of SKILL.md). Place images where the design brief's Slide Map plans them.
- **Structural pages** (cover, section dividers, closing): use the frame the design brief's Image frames give; without one, a well-chosen full-bleed image (`object-fit: cover`) is the recommended device — pick or generate one that matches the deck's subject and palette.
- **Content pages** that carry an image: a side image taking 1/3–1/2 of the width, a full-height image column, an image band, or an illustration beside the text.
- Only reference images that actually exist locally in the sandbox (searched or generated earlier in the session), by absolute path. NEVER write a non-existent or remote image URL into a slide.
- Give every non-background image explicit pixel dimensions. Use `object-fit: contain` for photos and screenshots whose full content matters; generated illustrations may use `object-fit: cover` to fill their frame. When the design brief has an Image frames section, size each image element to its frame box exactly (left/top/width/height in px) — the image was generated at that frame's ratio, so `cover` trims almost nothing; one `<img>` per frame, never one image split across frames with `background-position`. Frame boxes take precedence over the vertical-fill rules above: never stretch or squash an image element to fill a flex or grid row — let the text and spacing absorb the leftover height. An image that shares a card with text fills the card's full height on one side (or its full width on top), and the text takes the rest — never a small image floating in an otherwise empty card.
- Overlay layouts (marked `(overlay)` in Image frames): once their images are generated and before writing those pages, `read` each overlay image (several reads in one turn are fine) and place the text block on its calm area — mirror the text box to the quiet side rather than regenerating — keeping the gradient overlay or panel the layout names; a scrim, fade or panel takes its color from the area it covers — on a dark area the palette color closest to that area's hue (or the darkest text color) at about 0.7 opacity with white text, on a light area the page background color at about 0.8 with the darkest text color — never a color the image does not have. Text over an image uses the darkest text color or white; only when the image has no calm area large enough for the text, the scrim behind it is at least 60% opaque under body or small text (under 24 px) and 45% under larger text (e.g. `rgba(255,255,255,0.6)`); never float an opaque card on a photo.
- Use high-quality, watermark-free images; never reuse the same image on two pages — except a textless carrier (speech bubble, note, ribbon, sign) or a recurring mascot pose, which may repeat.
- Do not embed diagram images rendered from Mermaid, D2, or plotting scripts — they lower deck quality. Build diagrams with HTML/CSS, charts with Chart.js/D3, and photos/illustrations from real image files.

## Data presentation
- Default to a cleanly styled HTML table when the audience needs exact values, multi-dimension comparisons, or several series — a table is often the better choice, not the fallback.
- Reach for a chart only when the *shape* of the data carries the message: trend, distribution, proportion, ranking.
- Chart rules: Chart.js v3 syntax only (no v2 idioms like `horizontalBar`); ALWAYS disable animation (`options: { animation: false }`) so screenshots and exports capture the finished chart; ALWAYS wrap each `<canvas>` in a parent div with an explicit pixel height, e.g. `<div style="height: 300px;"><canvas id="chart1"></canvas></div>`; at most one chart or image per column and never stack charts/images vertically; no radar charts; derive series colors from the deck palette. Use Chart.js for standard charts and D3.js only for custom visualizations Chart.js cannot express.
- D3 scripts must be idempotent: render into a dedicated container and clear it first (e.g. `d3.select('#viz').selectAll('*').remove()`) — the Studio editor saves the rendered DOM back into the file, so a non-idempotent script draws the chart twice on the next render.
- Chart only real data collected in this session and cite the source in small text near the chart or table. Never fabricate numbers.

## Design
- Treat each page as a presentation slide rather than a website: avoid navigation UI, border-accent boxes, and decorative shadows; cards, panels and framed images use the one corner radius set in the design brief (square corners when it sets none). Minimize card-style containers — they fragment the page — and never use cards on data-visualization pages.
- Keep a clear hierarchy, align to a grid, and use at most four main content points per slide.
- Keep the `.slide-container` background identical across all content pages (cover and closing may differ, and a category's pages may use its `cat-*` tint); maintain one consistent color system and recurring visual motifs across the deck, using at most 2-3 palette colors per slide with accents reserved for emphasis, only the brief's colors, and no separate color per card or page type.
- Text colors follow the design brief's **Color contrast** section: text under 24 px (under 19 px at font-weight 700+; card titles and subheads included) uses only colors it marks "any text" or the `-text` variants it added to the Colors table; accents marked large-text or graphics-only stay on fills, lines, charts and large numerals. Text takes its color from the brief's Text roles color column; other palette colors stay on fills, lines, icons and charts. Without a brief, keep small text at 4.5:1 or more against its background (muted gray on white no lighter than #757575, 4.6:1).
- If the deck uses fixed page elements (header, footer, page number), keep them IDENTICAL across slides — same position, same size, same font. Where one lands on an image, keep its position and switch it to the darkest text color or white, whichever reads on that part of the image — never a chip behind it; readability beats an identical color.
- Vary the composition of adjacent content slides when appropriate. Keep the title slide concise and visually distinctive — bold typography, geometric shapes, or an asymmetric split work well.
- When the user gives an explicit style request, follow it throughout the deck.
- Before writing each slide's HTML, think through the design approach, continuity with the rest of the deck, layout structure, key content, and canvas-fit checks; then write the complete document.
- Use real, verifiable information. Never fabricate data, citations, or authoritative claims.
