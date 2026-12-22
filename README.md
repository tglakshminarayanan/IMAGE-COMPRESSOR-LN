# LN Image Tools

A lightweight image compressor and converter that runs in the browser.

## Features
- Batch image selection and drag-and-drop
- Export as WebP, JPEG, or PNG
- Quality control for lossy formats
- Optional custom dimensions and maximum-dimension resizing
- Download individual outputs or a ZIP archive

## Privacy
Image decoding, resizing, and encoding happen locally in the browser using the Canvas API. Image files are not uploaded to an LN backend. Export may remove embedded metadata. ZIP downloads use JSZip from jsDelivr CDN.

## Run locally
Open `index.html` in a modern browser, or serve this folder with any static web server.

## Deployment
This is a static site. The production site can be hosted on Vercel without a database or server-side image processing.
