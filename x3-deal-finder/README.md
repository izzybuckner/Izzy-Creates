# X3 30e Deal Finder

Static site (no build step). Open `index.html`, or serve the folder with GitHub Pages.

- `index.html` : X3 xDrive30e deal finder. The fair-price model now has a CarMax term (about +$2,359 +/- $551 from 10 CarMax cars).
  The same page has a second section (`#x5`) with 20 CarMax X5 plug-in asking prices (from app screenshots, Nov 11 2026) and a CarMax-only price model.
- The `#x5-23` section is a 2023 X5 xDrive45e deal finder across all sellers (65 cars from TrueCar, Edmunds, CarGurus and Cars.com, Dec 3 2026) with its own fair-price model (miles, CarMax, BMW certified).
- X3 prices were re-checked on Dec 3 2026: the `DEC3` map overrides the Oct 29 price by CarGurus listing id, and new listings carry their source in the last field.
- `style.css` : shared styles.

Data lives in the `RAW` arrays at the top of each page's script.
