# DVD Vault

A static app catalog and OTA manifest for GitHub Pages.

## Enable GitHub Pages

In **Settings → Pages**, choose **Deploy from a branch**, select `main` and the `/ (root)` folder, then save. The site URL is:

`https://samirboss1512-sudo.github.io/dvd-vault/`

## Publish an installable release

1. Build and sign `DVDPanelDemo` with an Apple distribution signing identity and a provisioning profile suitable for the target devices. For Ad Hoc distribution, the devices must be included in that profile.
2. Create a GitHub Release in `samirboss1512-sudo/dvdxpanel.ipa` and attach the **signed** IPA using the exact asset name `DVDPanelDemo.ipa`.
3. Keep `dvd-studio.plist`'s bundle identifier (`dev.samirboss1512.DVDPanelDemo`), bundle version (`1`), and release asset URL aligned with the signed app.
4. Open this site in Safari on the iOS device and choose **Instalează OTA**.

The `dvdxpanel.ipa` Actions workflow currently produces an **unsigned** IPA artifact; it cannot be installed over the air. Do not commit `.p12` certificates or `.mobileprovision` profiles. Keep signing material out of Git and attach only the signed app to the Release.
