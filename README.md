# Image Cleaner

Image Cleaner is a free, open-source (MIT) web tool that compresses, resizes, watermarks and renames images in bulk and removes their metadata. It runs entirely in the browser, so photos are never uploaded.

**Live app:** https://imgcleaner.vercel.app

## Features
- Bulk compression (JPG, PNG, WebP)
- Resize and crop presets, manual adjust
- Removes EXIF, XMP, IPTC and C2PA metadata
- Keyword renaming, text watermark, color enhancement
- ZIP download, installable and works offline

## Run locally
No build step. Serve the folder with any static server, for example `npx serve`.

## Deploy
Import the repository in Vercel with the framework preset **Other**.

## Third-party code
[UPNG.js](https://github.com/photopea/UPNG.js) (MIT) and [pako](https://github.com/nodeca/pako) (MIT and Zlib) are bundled in `index.html`.

## License
MIT, see `LICENSE`.
