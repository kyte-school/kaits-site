# kaits-site

The KAITS website, served at https://kaits.io by GitHub Pages. DNS in Cloudflare (kaits.io): the apex `kaits.io` and `www` are CNAMEs to `kyte-school.github.io`, DNS only. The old address kaits.maic.club is redirected to kaits.io by a Cloudflare redirect rule in the maic.club zone.

A single static page (`index.html`) with the brand mark in `assets/`. No build step: edit and push to `main`.

To show the demo button, set `CONTACT.email` near the bottom of `index.html`.
