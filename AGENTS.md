# AGENTS.md

Stable maintenance rules for this repository. Read this before changing anything.

## What this is

- A personal **academic homepage** built with **Jekyll + GitHub Pages**. Static only.
- Never migrate to React / Vue / Next.js or any other frontend framework.
- Never add Tailwind, Bootstrap, a UI framework, a font CDN, analytics, or a visitor counter.
- Pages: **About** (`index.md`), **Experience** (`experience.md`), **Publications** (`publication.md`), **Blog** (`blog.md`).

## Where things live

| Concern | File |
|---|---|
| Site config, nav, profile contact details | `_config.yml` |
| Header / sticky nav | `_includes/header.html` + `_sass/_header.scss` |
| About profile sidebar | `_includes/profile.html` + `_sass/_profile.scss` |
| Footer | `_includes/footer.html` + `_sass/_footer.scss` |
| One publication item | `_includes/publication-item.html` + `_sass/_publications.scss` |
| Publication data | `_data/publications.yml` |
| Global typography, colour, container width | `_sass/_variables.scss` + `_sass/_base.scss` |
| Page/post/blog/CV components | `_sass/_pages.scss` |
| Sass entry point | `assets/css/main.scss` (compiles to `assets/css/main.css`) |

Each component has exactly one SCSS owner. Do not create a second rule set for an
existing component and do not fix styling by appending overrides or `!important`;
edit the owning partial instead.

## Content conventions

- **All page content is written in English.** Any new or edited entry (awards, news,
  experience, publications, posts) must be in English, using the official English name
  of a contest or institution where one exists.
- Where the visible text of each page lives:

| Page / text | File |
|---|---|
| About body, AWARD, NEWS | `index.md` |
| Experience entries | `experience.md` |
| Publication entries | `_data/publications.yml` |
| Blog list page | `blog.md` (list is generated from `_posts/`) |
| A single blog post | `_posts/YYYY-MM-DD-slug.md` |
| Name, Email, GitHub | `_config.yml` → `profile:` |
| Navigation labels | `_config.yml` → `header.pages` |
| Browser tab title | each page's front matter `title:` |

- Edit the Markdown body directly. Leave the `---` front matter block alone unless the
  layout or the URL has to change.

## Design principles

- Minimal, academic, readable. White / neutral background, limited decoration.
- Keep the existing **serif** stack (`Charter, Georgia, ...`). Do not switch to a sans-serif system.
- Desktop main container is ~1200px via `max-width` in `_base.scss`; header, body and footer share the same `.wrapper`.
- Header is a **sticky, translucent** bar (`rgba` white + `backdrop-filter: blur`), with only a hairline bottom border. No top border, no heavy shadow.
- About page: body text left, profile sidebar right; the sidebar holds avatar, name, Email and GitHub only. It stacks above the text on narrow screens.
- Footer is a single copyright line only. No contact columns, no social links.
- No gradients, no glassmorphism beyond the header, no large cards, no emoji, no scroll/hover animations, no JavaScript-driven layout. The site ships no JavaScript at all; keep it that way.
- Keep every page responsive down to small phones; reuse the existing `media-query` mixin and the existing breakpoints instead of adding new ones.

## Personal style (owner's standing preferences)

- All running text is black (`$text-color`). No grey text anywhere; grey survives only
  as a hairline border colour.
- The only horizontal lines on the site are the header's bottom border and the footer's
  top border. Never add divider rules between sections, list rows or CV entries.
- No bold in page content. Hierarchy comes from headings, spacing and the right-aligned
  date column. The single exception is the automatic `<strong>` on the owner's name in
  publication author lists.
- Body text is justified site-wide (`text-align: justify` on `body`, with
  `hyphens: auto`).
- Headings stay small and flat: body/nav 16px, page title 23px, section headings 21px,
  site title 21px (see `_variables.scss`). They have been tuned down repeatedly; do not
  enlarge them again.
- Blog posts use a single heading level (`###`), few lists and no bold.
- Tab titles: home is `Haoyang Chen: Homepage`, every other page is
  `<Page title> | Haoyang Chen`, computed in `_includes/head.html`. Quote any front
  matter `title:` that contains a colon, or the whole front matter silently breaks.
- The footer stays in normal document flow with tight padding; never make it sticky.
- The About prose is the owner's own voice: never paraphrase, tidy or regenerate it.

## Content rules

- Do not rewrite the personal prose in `index.md` or invent awards, internships,
  experiences or publications. An empty section is omitted rather than filled with
  placeholder text; internship and activity entries record the organisational
  hierarchy, not job duties.
- To add a publication, append one entry to `_data/publications.yml` only.
  Fields: `title`, `authors`, `year`, `venue`, `type`, `image`, `description`,
  `paper`, `arxiv`, `code`, `project`, `openreview`. Omitted links are not rendered.
  The author name matching `author` in `_config.yml` is bolded automatically.
- To change Email / GitHub / affiliation, edit the `profile:` block in `_config.yml`.
- Banned forever: Zhihu links and icons, Busuanzi or any page-view / visitor counter.

## Build & verify

- Local: `jekyll serve`, then open http://127.0.0.1:4000. `Gemfile.lock` is gitignored;
  GitHub Pages resolves the Gemfile itself.
- After any change run a build and confirm: no Liquid errors, no Sass errors, all four
  pages plus the blog post are generated in `_site/`, and an empty
  `_data/publications.yml` still builds.
