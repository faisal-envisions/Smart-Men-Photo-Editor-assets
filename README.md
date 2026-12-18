# Men Suit Photo Editor – remote assets

Pictures and fonts the Android app downloads at run time instead of bundling them in the APK.

- `suits/<category>/<id>.webp`, `accessories/<type>/<id>.webp`, `stickers/<pack>/<id>.webp`
- `backgrounds/<id>.webp`
- `pip/<name>/fg.webp`, `mask_<i>.webp`, `slots.json`
- `fonts/<id>.ttf` (text tool fonts; OFL / Apache licensed)

The app reads each link from Firebase Remote Config (`suit_urls`, `accessory_urls`, `sticker_urls`,
`background_urls`, `pip_urls`, `font_urls`). Without a link it uses
`https://cdn.jsdelivr.net/gh/faisal-envisions/Smart-Men-Photo-Editor-assets@<tag>/<path>`, then raw GitHub.

Files are written by `tools/split_remote_assets.py` in the app project. jsDelivr caches a tag: after
changing a file, push and create a new tag (v2, v3...) and run the script with `--tag`.
