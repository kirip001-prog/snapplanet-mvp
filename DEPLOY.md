# GitHub Pages Deployment

## Prepare Repository

Make sure these paths exist at the repository root:

- `index.html`
- `assets/backgrounds/seoul`
- `assets/backgrounds/busan`
- `README.md`

## Enable GitHub Pages

1. Open the GitHub repository.
2. Click **Settings**.
3. Click **Pages**.
4. In **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Set **Branch** to `main`.
6. Set **Folder** to `/root`.
7. Click **Save**.
8. Wait for GitHub to publish the site.

The URL will look like:

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/
```

## Static Demo Behavior

This GitHub Pages build does not run a backend server.

- Automatic remove.bg API calls are disabled.
- Uploading a transparent PNG is the recommended flow.
- Original photo uploads can fall back to browser-based MediaPipe removal, but quality is limited.

## Server v10 Later

For server-based remove.bg integration later, restore/add:

- `server.js`
- `package.json`
- `.env.example`
- `.env` locally only
- `/api/remove-bg` frontend integration

Do not commit API keys.
