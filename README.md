# picomoose plugin support

The support page for all of picomoose's plugins: https://picomoose.github.io

To report a problem, use the [report form](https://github.com/picomoose/picomoose.github.io/issues/new?template=report-a-problem.yml). Reports are public, so leave out serial numbers, access codes and other private details.

## Adding a plugin

1. Put its icon in `assets/`, as a square PNG of 256 pixels.
2. In `index.html`, replace one empty key (`<li class="off"></li>`) with a link to the new plugin.
3. Copy the whole `<article id="sl3">` block, give it a new `id`, and change the text. That plugin's own help link is then `https://picomoose.github.io/#its-id`.
4. Add its name to the `plugin` list in `.github/ISSUE_TEMPLATE/report-a-problem.yml`.

Changes on `main` go live within about 10 minutes.
