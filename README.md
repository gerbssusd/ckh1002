# The Social Contract: CKH Slide Deck

A Slidev deck for authoring a CKH classroom social contract in dual enrollment courses.
Session I (about 50 min): texts, four questions, gallery walk, drafting. Session II (about 10 min): ratification.

Before presenting, replace `[Course Name]` on the first slide in `slides.md`.

## 1. Add the images (once)

The deck uses four public-domain images from Wikimedia Commons. Run one of these from this folder:

- Mac / Linux: `bash get-images.sh`
- Windows (PowerShell): `.\get-images.ps1`

Or download them by hand, rename them as shown, and put them in `public/images/`:

| Save as | Image | Source |
|---|---|---|
| `school-of-athens.jpg` | Raphael, *The School of Athens* (1509–1511) | https://commons.wikimedia.org/wiki/File:%22The_School_of_Athens%22_by_Raffaello_Sanzio_da_Urbino.jpg |
| `rousseau-contrat-social.jpg` | Title page, *Du Contrat Social* (1762) | https://commons.wikimedia.org/wiki/File:Social_contract_rousseau_page.jpg |
| `mayflower-compact.jpg` | J. L. G. Ferris, *The Mayflower Compact, 1620* | https://commons.wikimedia.org/wiki/File:The_Mayflower_Compact_1620_cph.3g07155.jpg |
| `constitution-page1.jpg` | U.S. Constitution, page 1 (National Archives) | https://commons.wikimedia.org/wiki/File:Constitution_of_the_United_States,_page_1.jpg |

Commit the `public/images/` folder so Vercel can serve the images.

## 2. Preview locally (optional)

```
npm install
npm run dev
```

Press `P` for presenter mode with timing notes.

## 3. Deploy

1. Create a new GitHub repository and push this folder to it.
2. In Vercel, choose **Add New → Project**, import the repository, and click **Deploy**.
   `vercel.json` already sets the build command (`npm run build`) and output folder (`dist`).

To export a PDF instead: `npm run export` (first run asks to install `playwright-chromium`).
