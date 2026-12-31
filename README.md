# Well-Off-Man artist website

This is the new static website for **welloffman.com**, prepared for GitHub Pages.

## Website files
- `index.html` — homepage and links to all artwork categories
- `about.html` — John Well-Off-Man biography
- `contact.html` — contact information
- `ManuelaWell-Off-Man.html` — linked from the navigation but **not included or modified** in this website build
- `etchings.html` — Etchings gallery, with the image slot for Chief Rocky Boy Etching
- `linocuts.html`, `oil-paintings.html`, `photographs.html`, `silkscreens.html`, `woodcuts.html`, `monotypes.html`, `drawings.html` — category pages
- `view.html` — enlarged artwork view
- `styles.css`, `script.js` — shared layout and image-view behavior
- `images/` — upload all artwork image files here
- `CNAME` — custom domain name

## Upload your artwork images
1. Open https://github.com/jmwelloffman/Well-Off-Man-Website.
2. Click the **images** folder.
3. Click **Add file** → **Upload files**.
4. Click **choose your files** and select the artwork photographs from your computer. You can select multiple images in one upload.
5. Wait for the upload to finish.
6. In the **Commit changes** box, enter a message such as `Upload artwork images`.
7. Click **Commit changes**.

For the Etchings page, upload the image with this exact filename: `ChiefRockyBoyEtching.JPG`. It must be placed directly inside the `images` folder, so its path is `images/ChiefRockyBoyEtching.JPG`.

## Make an uploaded image appear in a gallery
Uploading an image stores it in GitHub; the gallery page also needs an image card for it.

1. Open the category page in GitHub, for example `linocuts.html` or `etchings.html`.
2. Click the pencil icon (**Edit this file**).
3. Find the gallery card already on the Etchings page, or use the example below for an empty category page.
4. Paste a copy of the card inside the gallery area, and replace the filename, title, medium, and details.
5. Click **Commit changes**.

Copy this example and edit the details:

```html
<figure class="art-card">
  <button class="art-open"
    data-art-image="images/MyArtwork.jpg"
    data-title="My Artwork"
    data-medium="Oil on canvas"
    data-details="2025 · 20 × 24 in."
    aria-label="Enlarge My Artwork">
    <img src="images/MyArtwork.jpg" alt="My Artwork">
  </button>
  <figcaption class="art-meta">
    <h2>My Artwork</h2>
    <p>2025 · Oil on canvas · 20 × 24 in.</p>
  </figcaption>
</figure>
```

**Important:** The image filename in `data-art-image` and `src` must match the uploaded filename exactly, including capital letters and the file extension.

## Image display and navigation
Artwork images use `object-fit: contain`, which shows the complete image without cropping. Clicking an image opens a separate enlarged view. There are no next/previous arrows or image-carousel controls. Visitors use the **Back** and **Home** buttons at the bottom of the page.

## Manuela Well-Off-Man page
The navigation currently points to `ManuelaWell-Off-Man.html`. That file was not present in the repository when this site was prepared, so it has not been changed or recreated. To keep the existing page working on the new GitHub-hosted domain, upload its original HTML file (and any image/CSS assets it needs) unchanged, using this exact filename. If its actual filename on the current Turbify site differs, the navigation link should be changed to match the original filename.

## Publish with GitHub Pages and connect the domain
1. Open the repository **Settings** → **Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/(root)`, then click **Save**.
4. The `CNAME` file is already in the repository and contains `welloffman.com`.
5. At the DNS provider for `welloffman.com`, configure the DNS records required by GitHub Pages. Do not remove other existing records until the domain migration is planned.
6. Return to **Settings** → **Pages** and enable **Enforce HTTPS** when available.

The new files are committed to the repository, but the live domain will not switch to GitHub Pages until the Pages and DNS settings are configured.


## Homepage category thumbnail images
The homepage follows the original image-led layout. Upload one small representative artwork image for each category into the `images` folder using these exact filenames:
- `artist-portrait.jpg` — John’s small portrait at the top of the homepage
- `category-linocuts.jpg`
- `category-oil-paintings.jpg`
- `category-photographs.jpg`
- `category-etchings.jpg`
- `category-silkscreens.jpg`
- `category-woodcuts.jpg`
- `category-monotypes.jpg`
- `category-drawings.jpg`

These category images are only the small homepage previews. The full artwork images are uploaded separately and added to their individual category pages. All image elements use contain-style sizing, not cropping.

The original homepage screenshot showed a compact, centered three-column category layout. The refreshed homepage keeps that arrangement on phones and expands it on larger screens.

## Artwork descriptions and object information
Each artwork entry can include title, year, medium, dimensions, and a description. Clicking the image opens `view.html`, where the full artwork is displayed with its object information and description. Add these values to the artwork button's `data-title`, `data-medium`, `data-details`, and `data-description` attributes when adding the artwork card.
