# Snapplanet MVP

Snapplanet MVP is a static web demo for compositing a cut-out person photo onto Korean tourist backgrounds. This GitHub Pages version is designed for trying the visual composition flow with a transparent PNG person image.

## GitHub Pages Demo

Demo URL:

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/
```

Replace the URL after enabling GitHub Pages for your repository.

## Main Features

- Tourist background selection
- Seoul / Busan background tabs
- Recommended / caution / not recommended background labels
- Transparent PNG person upload
- Automatic placement and tone/shadow blending
- Size / left-right / up-down fine adjustment
- Final PNG download

## Recommended Test Flow

1. Open remove.bg in your browser.
2. Remove the background from a person photo.
3. Download the transparent PNG.
4. Open the Snapplanet GitHub Pages link.
5. Upload the transparent PNG.
6. Select a tourist background.
7. Adjust size, left-right, and up-down if needed.
8. Download the final PNG.

## Limitations

- GitHub Pages is static hosting, so automatic remove.bg API integration is not available in this build.
- If you upload an original JPG/PNG photo, the browser fallback removal mode may be used and quality can be limited.
- Commercial-level automatic compositing needs the server-based remove.bg v10 flow or a dedicated image-processing engine.

## Future Direction

- v10 remove.bg API server integration
- More precise background-specific placement presets
- Better manual fine-adjustment UX
- More advanced scene-aware shadow and color matching

## Deployment Notes

`index.html` must stay in the repository root. The `assets/backgrounds` folder must also be uploaded with the same relative paths so background thumbnails and final compositing can load correctly.
