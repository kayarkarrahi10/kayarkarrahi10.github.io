# Images

Put the site's photos in this folder. Use JPG or WebP, and keep each file under about 500 KB so the page stays fast. The site shows them in black and white automatically.

| File name | Where it appears | Suggested size |
|---|---|---|
| `lead.jpg` | Lead story, the large photo at the top | 1600 × 900 (landscape) |
| `portrait.jpg` | Right column, under "By the Numbers" | 800 × 1000 (portrait) |
| `onair-1.jpg` … `onair-4.jpg` | Thumbnails in the "On Air" row (optional if you embed YouTube) | 1280 × 720 |

Only use photos where everyone visible has agreed to be shown, or where students can't be identified.

## Swapping a placeholder for a photo

In `index.html`, replace a gray placeholder box such as:

```html
<div class="photo">Photo: Rahi in a communication class</div>
```

with:

```html
<img class="photo" src="images/lead.jpg" alt="Rahi leading a communication class">
```

For the portrait, keep the `tall` class:

```html
<img class="photo tall" src="images/portrait.jpg" alt="Portrait of Rahi Kayarkar">
```
