# shrinidhideepa8-cmd.github.io

My personal portfolio. It lists my projects with links to the live apps and the code, plus my skills, internships, education and certificates.

**Live site:** https://shrinidhideepa8-cmd.github.io

## What's on it

- **Projects:** Finzen, BrainBuddy, SkillBridge, Dermalyze, BlueSentinel and The Final Flick, with a filter for ML, web and IoT
- **Skills:** languages, web, ML, databases, tools and embedded
- **Experience:** internships at Hitachi Systems India and CodeBind Technologies
- **Education, leadership and certificates:** a "View certificates" button opens a gallery of every certificate, with the PDF one click away
- **Contact:** email, LinkedIn and GitHub

## How it's built

One `index.html` with plain HTML, CSS and a few lines of JavaScript (project filter, menu highlight, copy-email button). No framework and no build step, so it loads fast and GitHub Pages can serve it as it is.

```
index.html          the whole page
assets/photo.jpg    profile photo
assets/favicon.svg  tab icon
certificates/       each certificate as PDF, plus a preview image and a thumbnail
```

To add a certificate: put the PDF in `certificates/`, make a preview (`pdftoppm -r 110 -jpeg -singlefile cert.pdf certificates/name`) and a small `name-thumb.jpg`, then add one `<button class="cert" ...>` line in the gallery in `index.html`.

## Run it locally

Open `index.html` in a browser, or:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Publishing

GitHub Pages serves this repo from the `main` branch. Because the repo is named `<username>.github.io`, the site goes live at that address on its own; pushing to `main` updates it within a minute or two.

## Contact

shrinidhideepa8@gmail.com · [LinkedIn](https://linkedin.com/in/shrinidhi-s-k)
