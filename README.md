# payanam-site

The product page for Payanam, served at <https://payanam.332321.xyz/>.

App source stays in [Aravinth-Earth/Payanam](https://github.com/Aravinth-Earth/Payanam).

## What is here

| Path | Purpose |
| --- | --- |
| `index.html` | The whole page: markup, styles and the theme toggle in one file |
| `assets/` | App icon and three screenshots, downscaled from the app repository |
| `CNAME` | The custom domain Pages serves |
| `.github/workflows/pages.yml` | Deploys the repository root to GitHub Pages on every push to `main` |

No build step, no dependencies, no external fonts or scripts. The only measurement is one first-party, same-origin page-view counter: no cookie, no identifier, aggregate counts only.

## Deploying

1. Repository settings → Pages → Source: **GitHub Actions**.
2. Push to `main`; the workflow publishes the root.
3. DNS: a `CNAME` record for `payanam` pointing at `aravinth-earth.github.io`. If the zone is proxied through Cloudflare, set the record to **DNS only** until GitHub issues the certificate, then proxy it if you want.
4. Settings → Pages → Custom domain: `payanam.332321.xyz`, then enable **Enforce HTTPS**.

## Updating the screenshots

They are copies from `Payanam/docs/images/screenshots/en/`, resized to 720 px wide at quality 82:

```bash
convert 1_habits_list.jpg -resize 720x -quality 82 -strip assets/shot-habits.jpg
convert 3_time_timeline.jpg -resize 720x -quality 82 -strip assets/shot-time.jpg
convert 4_dimension_insights.jpg -resize 720x -quality 82 -strip assets/shot-insights.jpg
```

---

## License

Copyright (C) 2026 Aravinth Shanmugam ([@Aravinth-Earth](https://github.com/Aravinth-Earth))

This program is free software: you can redistribute it and/or modify it under the
terms of the GNU Affero General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE. See the GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License along
with this program. If not, see <https://www.gnu.org/licenses/>.

Full text: [LICENSE](LICENSE).
