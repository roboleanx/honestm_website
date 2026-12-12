# honestmachines.ai

Company website for Honest Machines Inc. Static marketing site — no build step,
every file is served as-is.

    index.html            Home
    about.html            About
    contact.html          Contact
    inspection-kit.html   Inspection Kit / X1 camera
    roi-calculator.html   ROI calculator

    honest-machines.css   Shared theme tokens and base styles
    support.js            Component runtime (required by every page)
    scenes.js             Animated pixel scenes on the home page
    image-slot.js         Image placeholder helper
    assets/               Images, video, logo marks, favicon
    _ds/                  Nocturne design-system stylesheet + bundle

    _redirects            301s from the previous Squarespace URLs
    robots.txt            Allow all + sitemap pointer
    sitemap.xml           Five public pages

## Brand

The site was previously RoboLeanX. The "RoboLeanX is now Honest Machines"
banner is deliberately kept on the home page only; every other reference has
been retired.

## Deploy

Any static host. Publish directory: the repository root.
