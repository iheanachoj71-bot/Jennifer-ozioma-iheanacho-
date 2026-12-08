# Ozioma Studio — Static Portfolio Website

This is a plain HTML, CSS and JavaScript website. It has no build step and can be deployed directly to Vercel as a static site.

## Files
- `index.html` — page structure, content, SEO and social metadata
- `styles.css` — responsive styling and editable brand variables
- `script.js` — mobile menu, scroll reveal, year and email-form fallback
- `favicon.svg` — simple editable favicon placeholder

## Run locally
Open `index.html` in a browser. For a more realistic local preview, use VS Code Live Server or any static file server.

## Deploy to Vercel
1. Put these files in a Git repository or upload the folder to a repository.
2. Import the repository in Vercel.
3. Choose **Other** as the framework preset if asked.
4. Leave build command and output directory empty/default (the site is static).
5. Deploy.

## Before publishing
- Replace the three portfolio concept tiles in `index.html` with your own project thumbnails or videos. The current visuals are illustrative placeholders, not client work.
- Replace the portrait-style abstract artwork in the About section with your own approved portrait if you want a personal image.
- Update the canonical URL, Open Graph URL and image URL in the `<head>` after you have a domain and social preview image.
- Connect the form to Formspree or another form service if you want submissions without relying on the visitor's email app. See the comment above the form in `index.html`.
- Confirm the WhatsApp number and email address.
- Replace the favicon with your logo if available.

## Contact form
The current form validates required fields and opens a pre-filled email to `iheanach.oj71@gmail.com`. To use Formspree, add your own endpoint to the form `action`, set `method="POST"`, and adjust the submit handler in `script.js` to submit with `fetch` or remove the mailto fallback. No backend is included by design.

## Brand variables
Edit the variables at the top of `styles.css`. Current palette is based on the supplied Ozioma Studio design system:
- Purple `#5100B2`
- Bright purple `#6D12E5`
- Neon accent `#8E4EFF`
- Cream `#FCF9F4`
- Off-white `#F6F3EE`
- Champagne `#78592B` / `#FED39A`

Fonts: Playfair Display, Cormorant Garamond and Source Code Pro (loaded from Google Fonts; system fallbacks are included).
