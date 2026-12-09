# La Vie Beauty Salon — GitHub Pages site

A static, mobile-first multi-page website built with plain HTML, CSS and JavaScript. No framework, build step or backend is required. Shared salon content lives in `config.js`; all six pages read from this one configuration.

## Before publishing: replace or confirm these placeholders

1. Replace the tagline in `config.js` with wording approved by the owner.
2. Replace `aboutText` with the owner's real salon story.
3. Confirm the listed hours with the salon. The current schedule is from a public Fresha page and is labelled for confirmation.
4. Confirm the exact service names and availability. The current services are listed on the salon's public Facebook page; eyebrow tinting and eyebrow wax also appear on its public Fresha listing.
5. Add confirmed durations and prices to each service object in `config.js`. All are currently `null`, so the site displays “Price on request” and does not include unconfirmed prices in the WhatsApp total.
6. Replace the nine Unsplash stock photos in `galleryImages` with the salon's own approved work if available. Current photos are illustrative stock imagery, not photos of this salon.
7. Reconfirm the 4.8 Google rating and 56-review count before launch, and ensure the Maps search link lands on the correct listing.
8. Verify the address, phone, WhatsApp number and Google Maps pin with the owner.
9. Have native Sepedi and Xitsonga speakers review the short interface translations before promoting those language options.
10. Confirm the requested footer credit, “Website by Kasi Sites · 066 424 0595,” with the owner.

The public Facebook page checked for this build lists gel nails/toes, pedicures, lash extensions, lash lift, permanent makeup, Nu-tan, facials and piercings. A public Fresha page shows the address, eyebrow tinting/eyebrow wax, and hours of Monday–Friday 08:00–17:00 and Saturday–Sunday 08:00–12:00; its listing says it is not affiliated with the business. No service prices or durations were added.

## Publish on GitHub Pages in three steps

1. Create a new GitHub repository and upload all files in this folder to its root (keep the six HTML files, `config.js`, `script.js`, `style.css` and `favicon.svg` together).
2. In the repository, open **Settings → Pages**. Choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
3. Wait for GitHub Pages to finish publishing, then open the URL shown in the Pages settings. The home page is `index.html`.

## Files

- `index.html`, `services.html`, `book.html`, `gallery.html`, `about.html`, `contact.html`
- `config.js` — the single editable `CONFIG` object
- `style.css`, `script.js`, `favicon.svg`
