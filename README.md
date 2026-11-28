# SubMatch

SubMatch is a Manifest V3 Chrome extension for saving and reviewing vocabulary from video subtitles. The repository also contains the React web dashboard in `web/`.

## Extension package

The extension source is in `extension/`. Changes to the extension or web dashboard run `.github/workflows/publish-extension.yml` (promotional store assets do not), which:

1. Tests and builds the web app and validates the extension scripts.
2. Copies the fresh web dashboard build into the extension and increments the patch version to the next unused GitHub Release version.
3. Pushes the version/build changes to `main`, creates a GitHub Release with a downloadable extension ZIP, and stores the ZIP as a workflow artifact.

The workflow does **not** upload or publish to the Chrome Web Store. To update the store listing, upload the promotional images from `store-screenshots/` and `store-banners/` manually in the Developer Dashboard. To update the extension package, download the ZIP from the GitHub Release and submit it manually; Google review is still required.

The workflow can also be started manually from the repository's **Actions** tab. Promotional asset-only commits do not create a new extension version or release.

## Web dashboard

```bash
cd web
npm ci
npm run dev
npm test
npm run build
```
