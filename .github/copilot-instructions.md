# Copilot Instructions for AI Agents

## Project Overview
This is a static HTML/CSS project for a multi-section website. The project structure is simple, with all HTML in `index.html`, styles in `css/style.css`, and images in the `images/` directory. There is no JavaScript, build system, or external dependencies.

## Key Files and Structure
- `index.html`: Main HTML file containing all markup. Organized into semantic sections (e.g., header, main, footer, feature blocks, team, etc.).
- `css/style.css`: Contains all custom styles. Follows a flat structure, with class-based selectors. No CSS preprocessor is used.
- `images/`: Contains all static image assets referenced in the HTML.

## Conventions and Patterns
- Use semantic HTML5 elements (`<header>`, `<main>`, `<section>`, `<footer>`, etc.)
- BEM-like class naming is sometimes used, but not strictly enforced.
- Responsive design is implemented using media queries in `style.css`.
- All styles are written in plain CSS; avoid using SCSS, LESS, or CSS-in-JS.
- No JavaScript or dynamic behavior is present or expected.

## Developer Workflow
- Open `index.html` directly in a browser to preview changes.
- Edit `css/style.css` for all style changes.
- Add new images to the `images/` directory and reference them with relative paths in HTML/CSS.
- No build, test, or deployment scripts are present or required.

## Examples
- To add a new team member, duplicate an existing team block in `index.html` and update the image and text. Add the new image to `images/`.
- To adjust layout for mobile, add or modify media queries in `css/style.css`.

## Do/Don't
- **Do**: Keep markup and styles clean and consistent with existing patterns.
- **Do**: Use relative paths for all asset references.
- **Don't**: Add JavaScript, frameworks, or build tools.
- **Don't**: Change file/folder structure without clear reason.

## References
- See `README.md` for project name and context.
- All project logic is in `index.html` and `css/style.css`.

---
_Last updated: 2025-09-15_
