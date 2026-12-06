# ImgCraft

ImgCraft is a static, browser based toolkit for everyday image and PDF tasks. It does not require an application server or account. Image and PDF bytes are handled in the browser; the page loads its JavaScript libraries from public CDNs.

## Tools

- Crop, resize, adjust, convert, and compress JPG, PNG, WebP, HEIC, and HEIF images.
- Reorder and remove images before batch export.
- Merge PDFs and reorder or remove files from the merge queue.
- Organize PDF pages, rotate them, extract selected pages, or remove pages from an output copy.
- Create a lossy, image based compressed PDF. This can shrink scanned documents, but makes text unselectable and may increase the size of vector documents.
- Add a drawn signature image to a chosen page and set its size and position. This is not a cryptographic digital signature.

## Run locally

Open `index.html` in a modern browser with an internet connection so the CDN libraries can load. For deployment, configure the Vercel project root to the folder containing this file. No build step is required.

## Deploying and advertising

The AdSense publisher and slot IDs in `index.html` are placeholders. Replace them only with values from the approved AdSense account, and publish a complete privacy policy and the consent experience required for your audience before enabling ads. Keep advertisements visibly separate from navigation and download controls.

The HEIC converter, Cropper.js, jsPDF, JSZip, PDF.js, and pdf-lib load from CDNs. File processing is client side, but visitors need network access to load these libraries.
