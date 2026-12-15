# Icon swap handoff for HivemindHoney/hivemind-honey-app

Prepared 15 December 2026 from the approved "Final Hivemind Logo" pack. This swaps the saltire icons on branch cursor/beachlannair-bee-keepers-26c3 (base cd7dbba2) for the final Hivemind Honey artwork.

## Why the images are stored as .b64

The GitHub connector that writes to this repo stores file content as text, so it cannot commit raw PNG/ICO bytes. Each image is therefore stored here as base64 text with a `.b64` suffix. Decode each one and drop the suffix:

    base64 -d assets/icon.png.b64 > assets/icon.png

Do not copy a `.b64` file into the app as-is.

## Where each file goes (same relative path in the app repo)

| staged file (decode first)            | destination in app repo              | source in brand pack                                   | sha256 of decoded file |
|---------------------------------------|--------------------------------------|--------------------------------------------------------|------------------------|
| assets/icon.png.b64                   | assets/icon.png                      | app-icons/ios/hivemind-honey-ios-1024x1024.png         | f3b1a8656c7b280116f59768aaed0138d255797cd874b5ac5a72dba13dd1a364 |
| assets/android-icon-foreground.png.b64| assets/android-icon-foreground.png   | app-icons/android/hivemind-honey-adaptive-foreground-432x432.png | a579f562aef830bde7d3c46dfe0dbb8b8ed4758afd1f797a1a83f869b95df5aa |
| assets/android-icon-background.png.b64| assets/android-icon-background.png   | app-icons/android/hivemind-honey-adaptive-background-432x432.png | d3c12ed19b7074dc1f6f687799b9cb8172b84228d54cf658c81017b1bcf00381 |
| assets/splash-icon.png.b64            | assets/splash-icon.png (new)         | app-icons/pwa-web/hivemind-honey-splash-1284x2778.png  | d61eec248c18a9e95498dcfac05e60a8d9c66babf0a6a0f0cc5513d14afa200e |
| assets/favicon.png.b64                | assets/favicon.png                   | website/hivemind-honey-icon-64x64.png                  | 4fc70ff27522d07ff439f8578d51316e26a713ace40c83c231120102cfac57de |
| assets/brand-icon.png.b64             | assets/brand-icon.png (new)          | website/hivemind-honey-icon-256x256.png                | 6349ad38dd3631e6cd5abfbfc6d2cf2f8048b31c5132ad3f5eb50416b1c2b638 |
| public/icon-192.png.b64               | public/icon-192.png                  | app-icons/pwa-web/hivemind-honey-pwa-192x192.png       | 82e86f6d0cc4f3dcb4c4e8c4169ca53d70b3246b3b8bbf35f394feee167a6dc7 |
| public/icon-512.png.b64               | public/icon-512.png                  | app-icons/pwa-web/hivemind-honey-pwa-512x512.png       | 109979b756ea8eab167fcc57bf05c098d1e6b2267e7e62dca65a79e58420a6a5 |
| public/icon-maskable.png.b64          | public/icon-maskable.png             | app-icons/pwa-web/hivemind-honey-maskable-512x512.png  | b1dd63b718a3f9f400b0d46a3e3b8b8f6ae70de799f9af3ada34b0088de147f8 |
| public/apple-touch-icon.png.b64       | public/apple-touch-icon.png (new)    | app-icons/pwa-web/apple-touch-icon-180x180.png         | 53635f08d21fe926977bde33805c7c8634c348b8e9f0edb2897ac80a61d9976c |
| public/favicon.ico.b64                | public/favicon.ico (new)             | app-icons/pwa-web/favicon.ico                          | c79bcca2b8434e58a9eafd6ff09566c3df3259ec3e2a0c949901e4f91baa6836 |

All images were copied from the brand pack without re-encoding, so the embedded copyright metadata is kept. After decoding, check with `sha256sum`.

Not included: assets/android-icon-monochrome.png. The brand pack has no monochrome icon, so the existing file stays as it is.

## Text changes

`changes.patch` is a git diff of app.json, scripts/finalize-web-export.mjs, src/app/+html.tsx and src/components/Logo.tsx against cd7dbba2. Apply it from the app repo root:

    git apply --check handoff/changes.patch && git apply handoff/changes.patch

What it does:
- app.json: adds a splash (splash-icon.png, contain, background #EDCE93 Parchment) and sets android.adaptiveIcon.backgroundColor to #EDCE93.
- scripts/finalize-web-export.mjs: also copies apple-touch-icon.png and favicon.ico into dist, adds a rel="icon" link to favicon.ico, and points apple-touch-icon at apple-touch-icon.png.
- src/app/+html.tsx: same head-tag changes.
- src/components/Logo.tsx: the SVG saltire is replaced by assets/brand-icon.png. Logo only appears on the sign-in screen.

UI colours, including the PWA theme colour #0B5DA8, are unchanged.

Suggested commit message: "Swap in final Hivemind Honey brand icons and splash"
