# Web design studio portfolio
Static site (HTML/CSS/vanilla JS). Deploy on Cloudflare Pages: no build command, output directory `/`.

- Edit brand, email, Instagram and form endpoint at the top of `script.js`.
- Serbian text lives in `index.html`; English text lives in the `EN` object in `script.js` (same keys as `data-i18n`).
- Residents SK preview: put a screenshot in `assets/` and replace the `.shot` div in the first project card with an `<img>` (comment shows how).
- Contact form: set `CONFIG.formEndpoint` to Formspree/Web3Forms/Getform, or a Cloudflare Worker that accepts JSON `{name,email,message}`. Without it, the form opens the visitor's email app.
- After deploy add canonical, `og:url` and an `og:image` (1200x630).
<<<<<<< HEAD
=======


## PAWÉ demo
- Live demo: https://tanstack-start-ts.dukydjuris.workers.dev/
- Preview image: `assets/pawe.png`
- Project card copy is available in Serbian and English.

## Language support
- Serbian is the default language and is read from `index.html`.
- Every `data-i18n` key used in the page has a corresponding English translation in `script.js`.
- The selected language is stored in `localStorage`.
- Page title, meta description, Open Graph title and Open Graph description update when the language changes.
>>>>>>> 45f851f (Add PAWE e-commerce demo and complete EN translations)
