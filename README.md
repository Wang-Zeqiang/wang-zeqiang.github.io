# Zeqiang Wang — Personal Website

Source for my personal website, featuring a short biography, coursework notes, and future academic and professional work.

I’m an undergraduate at the University of Chicago studying computer science, with a focus on computer systems and machine learning.

**Website:** [wang-zeqiang.github.io](https://wang-zeqiang.github.io)

## Overview

The site uses plain HTML and CSS and is hosted through GitHub Pages. It follows a traditional academic homepage layout with serif text, blue links, simple navigation, and horizontal dividers.

Current content includes:

- A short biography and personal photo
- Coursework PDFs grouped by university (UChicago and USC)
- A linear algebra study plan
- Links to external profiles

Projects, research, and professional experience can be added as they develop.

## Project Structure

```text
.
├── index.html           # Homepage, biography, navigation, and note links
├── 404.html             # Custom page for missing URLs
├── assets/
│   ├── style.css        # Typography, colors, layout, and responsive styles
│   ├── favicon.svg      # Browser-tab icon
│   └── portrait.jpg     # Personal photo
├── guides/
│   └── linear-algebra.html  # Linear algebra study plan
├── notes/               # Coursework PDFs
├── .nojekyll            # Disables Jekyll processing on GitHub Pages
├── .gitignore           # Excludes operating-system metadata
└── README.md
```

## Local Development

Open `index.html` in a browser to preview the site. Edit the files in a text editor, save, and refresh the page.

For a local web server, run the following command from the folder containing `index.html`, with Python 3 installed:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit [http://localhost:8000](http://localhost:8000). Press **Ctrl+C** in the terminal to stop the server.

There is no package installation or build step.

The usual workflow is:

**Edit → Preview → Commit → Push → Check the published website**

## Common Updates

| Change | File or location |
| --- | --- |
| Biography, interests, and contact information | `#about` section in `index.html` |
| Page title and search description | `<title>` and description `<meta>` tag in `index.html` |
| Coursework links | `#notes` section in `index.html` |
| External links | `#links` section in `index.html` |
| Fonts, colors, spacing, and layout | `assets/style.css` |
| Personal photo | `assets/portrait.jpg` |
| Browser-tab icon | `assets/favicon.svg` |

### Update the Biography

Edit the paragraphs inside the section with `id="about"` in `index.html`.

```html
<p>
  I’m an undergraduate at the University of Chicago studying computer
  science, with a focus on computer systems and machine learning.
</p>
```

Add further paragraphs for research interests, academic background, or professional experience. Create separate sections when these topics need more space.

### Update the Photo

Replace `assets/portrait.jpg` with the new photo using the same filename.

Update the image’s `width` and `height` attributes in `index.html` to match its actual pixel dimensions:

```html
<img
  class="portrait"
  src="assets/portrait.jpg"
  alt="Zeqiang Wang"
  width="1450"
  height="968"
  decoding="async"
>
```

The CSS preserves the photo’s proportions. It appears beside the biography on larger screens and above it on screens up to 600px wide.

## Add Coursework Notes

Notes are grouped by university. Each university is an item in the list with `class="notes-groups"`, and its classes form a numbered list beneath it.

1. Save the PDF inside `notes/`, using a descriptive lowercase filename such as `csci-270-introduction-to-algorithms.pdf`.
2. Open `index.html` and find the `<ol class="notes-list">` under the matching university.
3. Add an entry inside that list:

```html
<li>
  <strong>MATH 25400</strong>: Basic Algebra.
  <a
    href="notes/math-25400-lecture-notes.pdf"
    aria-label="MATH 25400 lecture notes (PDF)"
  >[PDF]</a>
</li>
```

To add another university, copy a whole university block:

```html
<li>
  <strong>University name</strong>
  <ol class="notes-list" aria-label="University name class notes (PDFs)">
    <li>...</li>
  </ol>
</li>
```

Use lowercase filenames with hyphens. Match filenames exactly in links, since published paths are case-sensitive.

Uploading a PDF alone does not add it to the homepage. Each PDF also needs a link in `index.html`.

To update an existing note while keeping its URL, replace the PDF using the same filename.

## Add New Sections

Add new sections inside `<main>`, before the external links section.

For example, a projects section could use:

```html
<section
  class="content-section"
  id="projects"
  aria-labelledby="projects-title"
>
  <h2 id="projects-title">Projects</h2>

  <ul>
    <li>
      Project name — a brief description of the work.
    </li>
  </ul>
</section>
```

To link to the section from the navigation, add:

```html
<a href="#projects">Projects</a>
```

Each section ID must be unique, and its navigation link must match it.

The navigation currently uses four equal columns. When adding a fifth link, update the `nav` rule in `assets/style.css`:

```css
grid-template-columns: repeat(5, minmax(0, 1fr));
```

Check the navigation at a phone-sized width after adding links.

The same section structure can be used for research, professional experience, or publications.

## Styling

The site’s visual styles are defined in `assets/style.css`.

Useful selectors include:

| Selector | Purpose |
| --- | --- |
| `body` | Default font, text size, and colors |
| `.page` | Page width and outer spacing |
| `nav` | Navigation layout |
| `.biography.with-photo` | Photo and biography columns |
| `.portrait` | Displayed photo size |
| `.content-section` | Section spacing and dividers |
| `.site-footer` | Footer appearance |

If changing the photo’s displayed width, also update the first column of `.biography.with-photo`.

Keep responsive rules near the bottom of the stylesheet, and check changes at both desktop and phone widths.

## Deploy to GitHub Pages

### Initial Setup

1. Create a public repository named **`wang-zeqiang.github.io`** under **Wang-Zeqiang**.
2. Upload the website files, keeping `index.html` at the repository root and `assets/` beside it.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose **main** and **/(root)**, and save.

Once deployment finishes, the website will be available at:

**https://wang-zeqiang.github.io**

Updates can take up to 10 minutes to appear.

See [GitHub’s Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

### Publish Updates

Changes committed to `main` are automatically published by GitHub Pages.

Files can be edited or uploaded directly through GitHub. For local development with Git, clone the repository once:

```bash
git clone https://github.com/Wang-Zeqiang/wang-zeqiang.github.io.git
cd wang-zeqiang.github.io
```

After editing and previewing changes in that checkout:

```bash
git add .
git commit -m "Update biography and coursework notes"
git push origin main
```

Use a commit message that describes the changes being published.

## Review Before Publishing

- Check the layout at desktop and phone widths.
- Confirm that the photo loads and keeps its proportions.
- Open new PDF links and check their contents.
- Check navigation links and keyboard focus using the Tab key.
- Update the page description if the site’s focus changes.

## Troubleshooting

| Issue | What to check |
| --- | --- |
| Homepage shows a 404 | Repository name, Pages settings, deployment status, and `index.html` at the root |
| Styling or photo is missing | The `assets/` folder and exact filename capitalization |
| PDF link shows a 404 | The uploaded PDF’s path and its matching `href` |
| Navigation link does not work | The link’s fragment and the destination section’s ID |
| Changes have not appeared | Latest deployment under **Actions**; refresh after it completes |

## Future Development

Possible additions include:

- Organizing notes by course or academic year
- Selected projects with descriptions and source links
- Research interests and academic work
- Professional experience
- A downloadable résumé
- A public contact email

As the site grows, longer sections can move to separate pages while the homepage remains a brief introduction.
