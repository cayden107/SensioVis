# Sensio · Vis 感緒蓄能

A mobile-friendly dashboard concept for the kinetic-energy boxing-ball proposal.
It visualizes hit count, relative impact intensity, cadence, estimated harvested
energy, and non-clinical movement-pattern observations.

## Run locally

Open `index.html` in a browser. No build step or dependencies are required.

The page currently runs in demo mode: use **記錄一次擊打** to add a sample hit,
**開始練習** to simulate a live session, and the switch beside LED status to
preview the LED control. Readings are simulated and are not supplied by a
connected sensor. The energy values are illustrative estimates, not calibrated
measurements.

## GitHub Pages custom domain

The `CNAME` file configures this site to use `sensiovis.com`. To publish it,
enable GitHub Pages for this repository and set `sensiovis.com` as the custom
domain in **Settings → Pages**. At your DNS provider, point the apex domain to
GitHub Pages using its published A/AAAA records. Once DNS has propagated,
enable **Enforce HTTPS** in the Pages settings.