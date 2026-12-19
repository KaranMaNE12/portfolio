# Karan Mane | Portfolio

A responsive, single-page portfolio for **Karan Mane**, Full Stack Developer. Built with plain HTML, CSS, and JavaScript in one file, with no framework or build step.

## Features

- Responsive layout for mobile and desktop
- Animated night-sky introduction with butterflies, stars, and a growing tree
- Light and dark themes with a saved preference
- Interactive Profile, Skills, Education, and Experience screens
- Experience journey through Umbrella Computing, Frugal Innovations, and DataDynamx
- API playground with local profile endpoints and an optional live GitHub lookup
- Downloadable vCard contact file and resume download with an HTML fallback
- Keyboard command palette with `Ctrl+K` / `Cmd+K`

## Run locally

Open `index.html` in a browser, or start a local server from this folder:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Customize

Edit the `CONFIG` object in the `<script>` section of `index.html` to update profile details, skills, experience, education, projects, and contact information. Place a `resume.pdf` beside `index.html` to use a PDF download; if it is unavailable, the page creates an HTML resume from `CONFIG`.

The GitHub API lookup uses the public GitHub API when available. The rest of the portfolio works without it.
