# Portfolio

My personal portfolio website, hosted on GitHub Pages.

Built with plain HTML, CSS and JavaScript. No build step needed.

## Features
- Responsive layout (mobile menu included)
- Light/dark mode that remembers your choice
- Sections: Hero, About, Skills, Projects, Experience, Contact
- Scroll-reveal animations and active-link highlighting

## Customize
1. In `index.html`, replace **Your Name**, the intro text, projects, experience and links.
2. Change colors in the `:root` block at the top of `style.css`.
3. Optionally add a `resume.pdf` to the repo root.
4. To use a photo, replace the `.avatar` div with `<img class="avatar" src="me.jpg" alt="Your Name">`.

## Deploy to GitHub Pages
1. Create a new public repo on GitHub named **`<your-username>.github.io`**.
2. Push this folder to it:
   ```bash
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git branch -M main
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`.
4. Your site will be live at `https://<your-username>.github.io` within a minute or two.

## Run locally
Open `index.html` in a browser, or run:
```bash
python -m http.server 8000
```
