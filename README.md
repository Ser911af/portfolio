# Portfolio — Sergio Andrés López

Static one-page portfolio (HTML + CSS, no build step), English with a Spanish toggle.

## Update it

1. Edit `index.html` (each text has an `<span lang="en">` and an `<span lang="es">`) or `style.css`.
2. Preview locally:
   `docker run --rm -p 8090:80 -v "$PWD:/usr/share/nginx/html:ro" nginx:1.27-alpine` → http://localhost:8090
3. `git push` — Cloudflare Pages publishes `main` automatically.

## CV

`cv/` holds the public CV (no phone number). Regenerate it from the CV generator with
`CV_PUBLICO=1 node make_cv.js en|es <out.docx>` and export to PDF.

Client names and data are omitted on purpose.
