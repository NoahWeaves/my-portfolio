# noahweaves.me

A static page: `index.html`, `style.css`, and pictures/videos in `media/`. No build step.

- **Add a project:** copy an `<article class="project">` block in `index.html`. The comment above the first one lists the media snippets.
- **Restyle:** change the variables at the top of `style.css`.
- **Preview:** `python3 -m http.server`, then open http://localhost:8000.
- **Publish:** push to `main`. `.github/workflows/deploy.yml` uploads the folder to GitHub Pages; `CNAME` keeps the domain.

Keep videos small: `ffmpeg -i in.mov -vf scale=1280:-2 -c:v libx264 -crf 28 -an out.mp4`
(drop `-an` if it needs sound).
