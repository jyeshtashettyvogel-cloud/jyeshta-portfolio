# CLAUDE.md

## Project

A personal portfolio website for a Production Technology Expert and program leader who leads large-scale transformation and engineering projects, and is writing a book on leadership practices in traditional engineering companies. See `about.md` for the full background and contact details. The site's guiding theme is **efficiency and joy**.

## File Structure

The site consists of exactly three files:

- `index.html` - all page markup
- `style.css` - all styling
- `app.js` - all behavior

Do not add other source files or split these up unless asked. `about.md` and this file are documentation only, not part of the site.

## Technical Rules

- **No frameworks or libraries.** Use plain HTML, CSS, and vanilla JavaScript only. No React, Vue, jQuery, Bootstrap, Tailwind, etc.
- **No build step.** No npm, bundlers, or transpilers. The site must work by opening `index.html` directly in a browser.
- **No external dependencies.** Avoid CDN links for scripts or CSS. If a font is wanted, prefer system font stacks.
- Link the stylesheet and script from `index.html` with relative paths (`style.css`, `app.js`). Load the script with `defer`.
- Keep CSS in `style.css` and JS in `app.js`. No inline `<style>`, `<script>` blocks, or inline event handlers.
- Use modern, widely supported JavaScript (ES6+) and CSS (custom properties, flexbox, grid).

## Code Style

- Semantic HTML (`header`, `nav`, `main`, `section`, `footer`) with a single `h1` per page.
- Accessible by default: alt text on images, sufficient color contrast, visible focus states, keyboard-friendly navigation.
- Responsive, mobile-first layout.
- Use CSS custom properties for colors, spacing, and fonts, defined in `:root`.
- Keep JavaScript small and readable, with descriptive names and comments only where the intent is not obvious.

## Content and Tone

- Professional, warm, and clear. Reflect the themes of leadership, evolution of management practice, efficiency, and joy.
- Contact is by email: jyeshtashettyvogel@gmail.com (use a `mailto:` link).
- Do not invent credentials, employers, or achievements. Ask or leave a clear placeholder when facts are missing.

## Working Notes

- To preview, open `index.html` in a browser. No server is required.
- Keep changes minimal and focused; do not restructure the site without being asked.
