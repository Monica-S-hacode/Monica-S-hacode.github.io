# Monica S — portfolio site

A plain HTML/CSS site with no build step, ready for GitHub Pages.

## Put it online (about 5 minutes)

1. On GitHub, create a new **public** repository named `<your-username>.github.io`
   (that exact name gives you the short address `https://<your-username>.github.io`).
2. Click **Add file → Upload files** and drag in *everything inside this folder*
   (`index.html`, the other `.html` pages, the `assets` folder, `.nojekyll`). Commit.
3. Go to **Settings → Pages**. Under "Build and deployment", pick **Deploy from a branch**,
   branch **main**, folder **/ (root)**, then Save.
4. Wait a minute or two, then open `https://<your-username>.github.io`. Put that link on your résumé.

## Before you share it

- **Add your résumé PDF** as `assets/Monica_S_Resume.pdf`. The "Download résumé" buttons point there.
  Use a version without your date of birth. The site is public.

## Pages

| File | What's on it |
|---|---|
| `index.html` | Hero, headline numbers, the four tracks, how I work |
| `engineering.html` | EEG/FPGA BTP, Concrete Maturity Meter, NeuroMotion, SAR ADC, R-to-V, Solar PV, drone, GenSUS |
| `industry.html` | HUL (end-of-line + manpower), CMRL, Soulsense, Gadaget |
| `ventures.html` | Relievia, Ecovate, CampusPing, Agrisphere, AirLoop, Dessert Dilemmas |
| `leadership.html` | Roles timeline, awards, extracurriculars, skills, education |

The header and footer are repeated in each page. If you change a nav link or your email,
change it in all five files (find-and-replace works).

## Adding photos (optional)

Put images in `assets/img/` (compress them to under ~300 KB each), then paste this
inside any project, e.g. just above its first `<figure class="fig">`:

```html
<figure class="photo">
  <img src="assets/img/concrete-pcb.jpg" alt="Assembled main board and sensor node">
  <figcaption>Main board and sensor node, before potting</figcaption>
</figure>
```

For two or three photos side by side, wrap them in `<div class="photo-row"> … </div>`.

## Changing colours

All colours are at the top of `assets/style.css` (`--teal`, `--ochre`, `--plum`, `--blue`, `--ink`).
