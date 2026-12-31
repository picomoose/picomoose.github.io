# picomoose plugin support

The support page for all of picomoose's plugins: https://picomoose.github.io

To report a problem, use the [report form](https://github.com/picomoose/picomoose.github.io/issues/new?template=report-a-problem.yml). Reports are public, so leave out serial numbers, access codes and other private details.

## Adding a plugin

1. Put its icon in `assets/`, cropped to the artwork, about 600 pixels wide, with a transparent background.
2. In `index.html`, copy the whole `<article id="sl3">` block, give it a new `id`, change the text, and swap the `<svg>` for an `<img>` of its icon. That plugin's own help link is then `https://picomoose.github.io/#its-id`.
3. Add its name to the `plugin` list in `.github/ISSUE_TEMPLATE/report-a-problem.yml`.

The picture and text shown when someone shares a link to the page come from the `og:` tags at the top of `index.html` and `assets/sl3-preview.png` (1200 by 630 pixels). There is one preview for the whole page, so make it cover every plugin once there is more than one.

The page title and description at the top of `index.html` are what Google can show in search results. They cover the whole page too. `sitemap.xml` lists the page for search engines, and `robots.txt` tells them where to find it. If you add another page, add its address to `sitemap.xml`.

Changes on `main` go live within about 10 minutes.

Cloudflare Web Analytics counts the visits, through the script at the end of `index.html`. The numbers are in the Cloudflare dashboard, under Web Analytics.
