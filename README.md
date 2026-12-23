# Cat's Eye notices

Notices, banners and the bug report setting that Cat's Eye shows. They are changed from the admin window of the app, not by hand. Supporters are also added by a workflow.

- `banners.json`: banners and notices; the format is described at the top of `app/promo.js` in [CatsEye-EVE/CatsEye](https://github.com/CatsEye-EVE/CatsEye)
- `gifts.json`: what the supporter workflow (`.github/workflows/gifts.yml`) keeps between its runs; no names and no amounts
- `assets/banners/`: banner pictures, 1200 × 200
- `admin.json`: the write token of the admin window, encrypted with the admin password (AES-256-GCM, key from PBKDF2-SHA256)

Banner requests: evecatseye@gmail.com

© Enso Mighty. All rights reserved.
