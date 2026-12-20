# Personal website

Three static pages, no build step and no dependencies.

    index.html          photo and biography
    research.html       research summary
    publications.html   publication list, journal names linked
    style.css           shared stylesheet (all colours are at the top)
    assets/photo.jpg    portrait

## Putting it on GitHub Pages

1. Create a repository named `<your-username>.github.io` (this exact name
   makes the site appear at `https://<your-username>.github.io`).
2. Upload these files to the root of the repository, keeping the
   `assets/` folder as a folder.
3. Settings -> Pages -> Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Wait a minute, then open `https://<your-username>.github.io`.

From the command line instead:

    git init
    git add .
    git commit -m "personal website"
    git branch -M main
    git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
    git push -u origin main

## Editing later

- Text: open the .html file and edit between the tags. Nothing is generated.
- A new paper: copy one `<div class="pub">...</div>` block and change the fields.
- Colours: the `:root` block at the top of style.css. Dark mode uses the
  second block and follows the reader's system setting.
- Scholar / ORCID links: uncomment the lines near the bottom of index.html.
