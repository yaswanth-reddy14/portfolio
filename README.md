# Yaswanth Reddy Portfolio

A static portfolio with featured projects, a résumé download, theme and project
filters, and a Formspree contact form. The site uses HTML, CSS, and browser
JavaScript. It needs no database, build command, or server-side environment
variables.

Run `python -m http.server 8000` in the repository root and open
`http://localhost:8000`. The live site uses jsPDF for the generated résumé and
also includes a PDF that works when the CDN is unavailable.

On Vercel, use the Other framework preset, the repository root, and no build
command. On Render, use a Static Site with the repository root as the publish
directory and no application build step. Publish `index.html`, `style.css`,
and the `assets` directory together.

If a hosted page loses its styles or résumé download, verify that the deployed
files retain their exact names and paths. If the contact form fails, verify the
form action and the allowed site origin in Formspree. The contact section also
contains the direct email link.
