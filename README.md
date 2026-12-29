# picomoose plugin support

The support page for all of picomoose's plugins: https://picomoose.github.io

To report a problem, use the [report form](https://github.com/picomoose/picomoose.github.io/issues/new?template=report-a-problem.yml). Reports are public, so leave out serial numbers, access codes and other private details.

## Adding a plugin

1. Put its icon in `assets/`, cropped to the artwork, about 600 pixels wide, with a transparent background.
2. In `index.html`, copy the whole `<article id="sl3">` block, give it a new `id`, change the text, and swap the `<svg>` for an `<img>` of its icon. That plugin's own help link is then `https://picomoose.github.io/#its-id`.
3. Add its name to the `plugin` list in `.github/ISSUE_TEMPLATE/report-a-problem.yml`.

Changes on `main` go live within about 10 minutes.
