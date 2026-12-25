# 4:6 Portrait Cropper & Compressor

A barebones, zero-build web page that lets a user upload any photo, auto-crops it to a **4:6 portrait aspect ratio**, compresses it **under 2 MB**, and downloads it as a JPEG.

## Features
- Client-side processing (photos never leave the browser)
- Drag-and-drop or file picker upload (`JPEG`, `PNG`, `WebP`, `HEIC`/`HEIF`)
- Automatic EXIF orientation handling via `createImageBitmap(..., { imageOrientation: 'from-image' })`
- Lazy-loaded HEIC fallback (`heic2any`) for browsers without native HEIC decoding (Chrome/Firefox)
- Center crop to exact `4:6` (`2:3`) portrait ratio, capped at `2400×3600`
- Binary-search JPEG quality compression with fallback downscaling to guarantee `< 2 MB`

## Handling a 10 MB Sideways HEIC Upload
1. **Decoding HEIC:** Only Safari decodes HEIC natively. On Chrome/Firefox, this app lazy-loads `heic2any` (WASM) only when a HEIC/HEIF file is detected so normal uploads stay fast. In production at scale, I would move decoding server-side (`sharp`/`libvips` + `libheif` or an image CDN) via presigned object storage uploads to avoid heavy client CPU/RAM usage.
2. **Fixing Sideways Rotation:** iPhones store pixels sideways and encode rotation in the EXIF Orientation tag (`6`/`8`). Decoding with `imageOrientation: 'from-image'` (or `sharp().rotate()` on the server) normalizes pixels *before* cropping, and canvas export bakes the orientation into the pixel grid while stripping the EXIF tag so viewers never double-rotate.
3. **Managing a 10 MB Payload:** A 10 MB HEIC often decodes to 24–48 MP (~100–200 MB uncompressed RGBA in memory). Capping output dimensions early (`2400×3600`), releasing `ImageBitmap`/object URLs, and binary-searching JPEG quality (downscaling iteratively if still `> 2 MB`) keeps memory safe and output reliably under the limit.
