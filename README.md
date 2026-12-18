# Multipage Academic Website

A responsive, multipage personal academic website built with plain HTML, CSS,
and JavaScript for GitHub Pages.

## Pages

- `index.html` — homepage and short introduction
- `about.html` — academic and personal background
- `research.html` — research interests and projects
- `teaching.html` — teaching experience and materials
- `notes.html` — expository notes and writing
- `cv.html` — CV page and academic summary
- `contact.html` — email and academic profiles
- `styles.css` — shared site design
- `script.js` — mobile navigation and current year
- `assets/` — CV, portrait, and downloadable PDFs

## Customize

Search the HTML files for `Your Name`, `University Name`, placeholder text,
example email addresses, and example profile links. Replace them with your own
information. Delete entries or whole sections that do not apply.

Put your CV at `assets/cv.pdf`. For notes, you can add PDFs to `assets/` and
replace the placeholder `href="#"` links with paths such as
`assets/geometry-notes.pdf`.

The Google Fonts import at the top of `styles.css` is optional. Remove it to
use local system font fallbacks instead.

## Preview locally

Run this command from the project directory:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish with GitHub Pages

1. Create a GitHub repository. For a personal user site, name it
   `YOUR-USERNAME.github.io`. For a project site, use any repository name.
2. Upload the contents of this folder to the repository root and push to GitHub.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub will show the published URL after deployment.

For a project repository, the URL is generally
`https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

All internal navigation uses relative links, so the same files work both as a
user site and as a project site hosted under a repository path.
