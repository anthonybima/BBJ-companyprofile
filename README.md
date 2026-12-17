# BBJ company profile

Company profile and product line website for CV. Bima Bearindo Jaya (Bima Bearing), Jl. Kedungdoro 48, Surabaya.

Live at https://bbj.bimabearing.cloud

- `index.html`: the whole single-page site (Indonesian by default, English switch)
- `img/`: product photos, brand logos and vehicle logos

## Deploy

The VPS container `bbj-site` (Docker project `bbj-site`) downloads this repo's `main` branch when it starts and serves it on port 8080; the Caddy proxy in the `finplan` project routes `bbj.bimabearing.cloud` to it. After pushing changes, restart the `bbj-site` project in hPanel Docker Manager to publish them.
