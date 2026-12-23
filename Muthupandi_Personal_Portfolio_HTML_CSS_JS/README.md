# Muthupandi B — Personal Portfolio

A responsive personal portfolio built with plain HTML, CSS and vanilla JavaScript. It uses the supplied Astro 3D template as visual direction (dark navy palette, layered panels, technical typography and subtle hover treatments), without retaining unrelated template demo content.

## Project files

All project files are in the root directory. There are no asset folders.

- `index.html` — portfolio content and semantic page structure
- `style.css` — responsive styling and reduced-motion support
- `main.js` — mobile navigation and contact form behavior
- `portrait.png` — portrait extracted from the supplied resume PDF
- `resume.pdf` — original supplied resume, unchanged

## Run locally

Open `index.html` in a browser, or serve this directory with a local static server. For example, with Python installed:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

No build step or package installation is required.

## Contact form

The form validates its required fields and email address, then opens the visitor's default email application with a pre-filled message addressed to the email listed in the resume. It does not submit to a server. A backend or email service is required for direct website submissions.

## Deployment

Deploy the project root as a static site. For Vercel, use the project root as the deployment root and no build command; the output directory can be left as the root (`.`). The resume is available at `/resume.pdf`.

## Personal information source

Portfolio facts and contact information are taken from the supplied two-page resume. No GitHub URL was present in that resume, so none has been invented or displayed.
