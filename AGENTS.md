# Agent Guide for this website

This repository powers a personal academic website, including the
homepage (`index.html` + `stylesheet.css`) and HTML paper/project pages built
with [`tex_to_html/`](tex_to_html/AGENTS.md).

## Core Principles

1.  **Keep it simple and readable**: Plain HTML and CSS, no JavaScript on the
    homepage, no build bundlers, CSS frameworks, or giant inlined base64 blobs
    in `stylesheet.css`. The site is based on Jon Barron's template; keep the
    footer credit.
2.  **Single source of truth (`stylesheet.css`)**: `stylesheet.css` defines all
    `@font-face` rules (`Lato` + `Source Code Pro`, `font-display: block`),
    shared CSS custom properties (`:root` colors & font stacks), and antialiased
    font rendering. Paper pages (`tex_to_html/paper.css`) and interactive demos
    inherit from `../stylesheet.css` rather than loading duplicate Google Fonts
    stylesheets.
3.  **Compile papers from LaTeX**: Never hand-edit generated paper HTML; see
    [`tex_to_html/AGENTS.md`](tex_to_html/AGENTS.md) for compiling `.tex`
    sources via `tex_to_html/tex_to_html.py`.

## Color Policy

*   `#000000` (`--text`): All primary content and metadata (prose, headings,
    authors, emails, affiliations, venues, captions, tables, references, code
    body, and bold Python keywords).
*   `#555555` (`--text-muted`): **Chrome only** — `/` separators, footers,
    sidebar TOC links, margin equation numbers, hover `#` anchors, `Copy`
    buttons, and code/algorithm comments.
*   `#1772d0` (`--accent`) / `#f09228` (`--accent-hover`): **Clickable links and
    active navigation only** (never in code syntax highlighting or non-link UI).
    Exception: homepage co-author links are `--text` and turn
    `--accent-hover` only on hover/focus, so linked and unlinked names match.
*   `#ffffd0` (`--highlight-bg`): Optional highlighted homepage paper rows
    (`<article class="paper highlighted">`) and `:target` jump highlights in
    papers.

## Homepage Structure & Conventions

The homepage has a round profile photo (`images/profile.jpg`, square,
`810×810`) beside the bio, but **no paper thumbnails**: publications are
text-only.

*   **Order**: name, bio, and `/`-separated links (photo to the right; above
    on mobile) → Publications → Education → Teaching → footer.
*   **Spacing**: each `<section class="section-header">` has a large top gap
    (`40px`) and a small bottom gap (`12px`); section content (`.paper-info`,
    `.cv-list`) is indented `16px` to line up with the heading.
*   **Publication entries** (`<article class="paper">` in
    `<section class="papers">`, newest first):
    *   **Title**: `<span class="papertitle">` — plain black, never a link.
    *   **Authors**: the site owner in `<strong>`; co-authors linked to their
        own homepage when known, otherwise `<span class="author">Name</span>`.
        Link a lab people page only for the advisor or when the lab's own
        project pages link that person to it. Equal contribution as `*`
        *outside* the link/strong (`<a …>Name</a>*`). Never insert `<br>`.
    *   **Venue**: `<div class="paper-venue">` as `Venue Year` (bold via CSS),
        e.g. `ICML 2026`, `NeurIPS 2024 (Spotlight)`, `arXiv 2026`. No extra
        colors.
    *   **Links**: `<div class="paper-links">` with lowercase labels
        separated by ` | `, in the order `project page | paper | arXiv | code`
        (`paper` = publisher/DOI link, used only when there is no arXiv
        version). Omit the row if there are no links.
*   **Education / Teaching** (`.cv-list` > `.cv-item`): bold head line,
    plain detail lines; years only (`2016 – 2022`, `2022 – Present`). Teaching
    groups courses under one role + institution line, with `.cv-sub` rows like
    `Course (Fall 2024)`; repeated terms of a course share one row.

## Typography Policy

*   **Homepage (`index.html`)**: `32px` name (`h1`), `26px` section headings
    (`h2`), `17px` paper titles, **`15px` body**, `14px` section notes, and
    `13px` footer.
*   **Paper pages (`tex_to_html/paper.css`)**:
    *   `32px` title (`h1`), `22px` sections (`h2`), `18px` abstract title &
        subsections (`h3`).
    *   **`15px` regular text** (`14px` on mobile `<= 640px`, `line-height:
        1.55`) for everything that is `\normalsize` in LaTeX: body prose,
        abstract, author names, emails, affiliations, venue, top nav links,
        sidebar TOC, and margin equation numbers `(1)`.
    *   **`13px` small text** *only* for things that are `\small` /
        `\footnotesize` in LaTeX (figure & table captions/subcaptions, tables,
        bibliography, `Source Code Pro` code listings & inline `code`, algorithm
        floats, footnotes) plus small UI chrome (footer, hover popovers, `Copy`
        buttons, and demo widget controls).
    *   **KaTeX math (`1.14em`)**: Scaled to optically match Computer Modern's
        smaller x-height (`0.431em`) to Lato (`0.507em`).
