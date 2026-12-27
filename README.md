# Personal website

Plain HTML and CSS. No build step, no JavaScript, no external dependencies.

## Put it online with GitHub Pages

1. Create a public repository named `YOUR-USERNAME.github.io` (use your own GitHub username).
2. Upload everything in this folder to the top level of the repository, so that `index.html` is not inside another folder.
3. In the repository, open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`, and save.
4. After a minute or two the site is at `https://YOUR-USERNAME.github.io`.

Any other repository name also works; the address is then `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | Home page: links, research, contact, recent papers and talks, teaching, science communication |
| `publications.html` | Full publication list by topic, and citation metrics |
| `talks.html` | Seminars and posters |
| `css/style.css` | All styling; the colours are at the top |
| `images/` | Portrait, word cloud, browser-tab icon |
| `fonts/` | Source Serif 4 and IBM Plex Sans, with their licences |

## Common edits

- **Add a paper:** copy one `<li>...</li>` block in `publications.html` and change the text and link.
- **Show the newer papers:** in `publications.html`, delete the two lines that contain "NEWER PAPERS".
- **Change the portrait:** replace `images/portrait.jpg` (about 700 x 850 pixels).
- **Host your CV here:** add `cv.pdf` to this folder and change the "Curriculum vitae" link in `index.html` to `cv.pdf`.
