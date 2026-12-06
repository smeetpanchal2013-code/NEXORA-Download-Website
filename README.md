# NEXORA Download Website

A lightweight, responsive static download page for the NEXORA Android app. It uses the NEXORA mascot assets and has no build step or external JavaScript dependencies.

## Current download target

The two Android download buttons point to:

`https://github.com/smeetpanchal2013-code/NEXORA-Android/releases/latest/download/NEXORA-signed.apk`

For this link to work for the public, publish a GitHub Release in `smeetpanchal2013-code/NEXORA-Android`, attach the verified **signed** APK with the exact filename `NEXORA-signed.apk`, and make the repository/release publicly accessible. A Draft release is not downloadable by the public.

If the repository or filename changes, update the two APK links and the release links in `index.html`.

## Publish free with GitHub Pages

1. Create a **new public** GitHub repository, for example `NEXORA-Download-Website`.
2. Upload `index.html`, `README.md`, and the `assets` folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then save.
6. GitHub will show the published Pages URL in the same section. It can take a short time for the first publish to appear.

Keep the Android app repository separate from this website repository. The website is public, so do not upload API keys, Worker secrets, signing keystores, passwords, or private source files here.

## Ads later

There is no live ad code in this first version. After an adult account holder has applied and been approved by an advertising provider, insert the provider's official ad code in the footer area marked `Future ad placement`. Keep ads clearly labeled and away from download buttons or other controls.

## Before announcing the site

- Publish and verify the signed APK release.
- Test both download buttons on a phone and desktop.
- Check the Pages URL on mobile.
- Add a real privacy/contact page before applying to an advertising network.
