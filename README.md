# The Kayarkar Chronicle

Portfolio website of **Rahi Kayarkar**, a training, facilitation and program professional based in Bengaluru. It's styled as a vintage newspaper front page.

**Live site:** https://kayarkarrahi10.github.io

## What's in this repository

```
.
├── index.html        The whole site: one page, HTML and CSS, no build step
├── 404.html          "Page not found" page, in the same newspaper style
├── .nojekyll         Tells GitHub Pages to serve files as they are
├── images/           Photos for the site (see images/README.md)
└── resume/
    └── Rahi_Kayarkar_CV_2026.pdf   CV for the "Download Resume" button (no phone number)
```

## Page sections

| Section | Content |
|---|---|
| Masthead | Site title, edition line, today's date (set automatically) |
| Front Page | Lead story on the current role, "By the Numbers" box, pull quote, portrait |
| Features | One article per past role: Svatah, The Atelier, Vishakha |
| On Air & In Print | YouTube videos and playlists, plus press clippings for the Planet Alba interviews |
| Op-Ed | Short piece on teaching philosophy |
| Notices | Education and certifications |
| Classifieds | "Available for hire" box with email, LinkedIn and resume download |

## Running it locally

No tools are needed, but serve the folder rather than double-clicking `index.html`: YouTube embeds refuse to play from a `file://` page (Error 153). This also tests the 404 page and relative links the way GitHub serves them:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploying (GitHub Pages)

The repository is `kayarkarrahi10/kayarkarrahi10.github.io`, so GitHub Pages publishes it at **https://kayarkarrahi10.github.io** with no custom domain or DNS setup.

1. Push to the `main` branch.
2. **Settings → Pages → Build and deployment:** Source **Deploy from a branch**, Branch **main**, folder **/ (root)**.
3. Leave **Custom domain** empty and tick **Enforce HTTPS**. Do not add a `CNAME` file; it would redirect the site to whatever domain it names.

Every push to `main` goes live in about a minute.

## Updating content

| To change | Edit |
|---|---|
| Text of any story | `index.html`. Each section is marked with an `id`: `front`, `features`, `onair`, `notices`, `classifieds` |
| Photos | Add files to `images/` and swap the placeholders (see `images/README.md`) |
| Resume | Replace `resume/Rahi_Kayarkar_CV_2026.pdf`, keeping the same file name (or update the link in the Classifieds section of `index.html`) |
| Colours | The `:root` variables at the top of the `<style>` block in `index.html` |

### Adding a YouTube video to "On Air"

Replace one of the `<div class="photo">Video</div>` boxes with:

```html
<iframe class="photo" src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
  title="Video title" loading="lazy" allowfullscreen
  allow="accelerometer; encrypted-media; gyroscope; picture-in-picture"></iframe>
```

`VIDEO_ID` is the part after `v=`, `youtu.be/` or `shorts/` in the YouTube link (drop anything after `?`).
For a playlist, use `https://www.youtube-nocookie.com/embed/videoseries?list=PLAYLIST_ID` as the `src`.

## Privacy

The site shows email and LinkedIn only. The phone number is left off the site and off the downloadable CV on purpose.

## Credits

Fonts: UnifrakturMaguntia, Playfair Display and Libre Baskerville (SIL Open Font License), served through [Fontsource](https://fontsource.org) on jsDelivr.

© 2026 Rahi Kayarkar. All rights reserved.
