# Heather Day recreation

A static, no-backend recreation inspired by the public Heather Day experience.

## Run locally
Open `index.html` in a modern browser, or serve this folder with any static web server.

## Deploy free with GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html` to the repository root.
3. Open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select `main` and `/ (root)`, then Save.
6. GitHub will provide your public URL.

## Music
The sender pastes a YouTube URL into the gift editor. The link is saved with the gift. The recipient taps "Play the song they picked" after opening the gift. Browsers generally prevent audible autoplay without a user gesture, and some YouTube videos disallow embedding.

## Data and privacy
Gift data is encoded in the share URL fragment. There is no server-side database or account system in this starter build. Anyone with the full gift link can view its contents. The local sweater collection is stored in that browser's localStorage.

## Notes
This is an independent implementation inspired by the described workflow and public page, not the original site's source code or assets. It does not include the original site's account/sync backend.
