# InAmigos Foundation Website

A responsive, static website for **InAmigos Foundation**, built with HTML and CSS.

## Project structure

```text
inamigos-foundation-website/
├── index.html
├── style1.css
├── README.md
└── .gitignore
```

## Run locally

No build tools, package manager, or server-side runtime are required.

1. Download or clone this repository.
2. Open `index.html` in a browser.

For a local development server, you can use the VS Code **Live Server** extension, or run:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish with GitHub Pages

1. Create a GitHub repository (for example, `inamigos-foundation-website`).
2. Upload the contents of this folder to the repository's root.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder, then save.
6. GitHub Pages will publish the site and show its URL in the Pages settings.

The homepage entry point is `index.html`, so it is ready for a root-level GitHub Pages deployment.

## Customization

- Edit page content and links in `index.html`.
- Edit colors, typography, layout, and responsive breakpoints in `style1.css`.
- The page currently loads its logo, photographs, project images, and web fonts from external URLs. Those assets therefore depend on the source hosts remaining available. To make the site fully self-contained, download assets you have permission to use, place them in an `assets/` directory, and update the corresponding URLs.

## Notes

- This is a static front-end project; it does not include a backend, database, or form-processing service.
- Donation and volunteer actions link to the external services already specified in the page.
- Review all organization details, contact information, external links, and image usage rights before publishing.
