# farhanfuadabir.github.io

Personal site for Farhan Fuad Abir, live at <https://farhanfuadabir.github.io/>.

Hand-written static pages. No build step, no framework, no dependencies.

## Layout

```
index.html          home: intro, domains, skills, featured work, experience, updates
publications.html   every publication, with a one-line summary each
projects.html       research and hardware projects
cv.html             CV as a web page, with the PDF linked
offline.html        teaching, community, competitions (linked from page footers)
blog/index.html     list of posts
blog/*.html         plain-language write-ups of papers and projects
llms.txt            plain-text profile for AI tools and recruiters' parsers
assets/style.css    every page except blog posts (also used by blog/index.html)
assets/blog.css     blog posts
assets/img/blog/    figures used by posts
assets/cv.pdf       CV PDF, linked from cv.html
assets/img/         profile photo
.nojekyll           serve raw HTML instead of running Jekyll
robots.txt
sitemap.xml
```

## Editing

Open the page you want and edit it. The home page is split up with HTML comments
(`<!-- INTRO -->`, `<!-- DOMAINS -->`, `<!-- SKILLS -->`, `<!-- FEATURED WORK -->`,
`<!-- EXPERIENCE -->`, `<!-- UPDATES -->`, `<!-- CONTACT -->`).

### Changing a skill

Skills appear in four places. Change them together:

1. the Skills section in `index.html`
2. the `knowsAbout` list in the JSON-LD block in the head of `index.html`
3. the Skills section in `cv.html`
4. `llms.txt`

### Adding an update

Copy a row in the `<!-- UPDATES -->` section of `index.html`. Newest goes on top.

### Adding a paper

Add an `<article class="pub">` to `publications.html`, an entry to the JSON-LD list in its
head (raise `numberOfItems` too), and a line to `llms.txt`.

### Adding a post

Copy an existing file in `blog/`, add a card to `blog/index.html`, and add the URL to
`sitemap.xml`. Full posts are for work I led; other papers get a summary on the
publications page.

### Preview locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Deploy

Push to `main`. GitHub Pages serves this repo from `main` at the root;
the live site refreshes about a minute later.

## Design

White page, near-black text `#202124`, one blue accent `#1a73e8`. Type is Google Sans Flex
(headings) and Google Sans Text (body), loaded from Google Fonts. Colors are set in the
`:root` block at the top of each stylesheet.

Older versions of this site remain in the git history.
