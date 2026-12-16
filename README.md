# Phone Align

Wheel alignment with a Samsung Galaxy S24 Ultra and a 3D-printed jig. Measures toe (main use), camber and caster.

Files in this folder are the whole app. Host them on any https static host (GitHub Pages works and is free), open the page in Chrome on the phone, then "Add to Home screen".

- index.html: the app
- manifest.webmanifest, sw.js, icon-*.png: make it installable and usable offline
- .nojekyll: tells GitHub Pages to serve files as they are

If you change any file, also change VERSION at the top of sw.js so phones pick up the new version.
