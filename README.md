# honestmachines.ai

Company website for Honest Machines Inc. Static marketing site — no build step,
every file is served as-is.

    index.html            Home (the only public page)
    archive/              Retired pages, blocked from the public in _redirects

    honest-machines.css   Shared theme tokens and base styles
    support.js            Component runtime (required by every page)
    scenes.js             Animated pixel scenes, used only by the archived home page
    image-slot.js         Image placeholder helper
    videos/               Home page videos and their poster images
    assets/               Images, video, logo marks, favicon
    _ds/                  Nocturne design-system stylesheet + bundle

    _redirects            301s from the previous Squarespace URLs
    robots.txt            Allow all + sitemap pointer
    sitemap.xml           Public pages

## Brand

The site was previously RoboLeanX. The "RoboLeanX is now Honest Machines"
banner is deliberately kept on the home page only; every other reference has
been retired.

## Deploy

Any static host. Publish directory: the repository root.
