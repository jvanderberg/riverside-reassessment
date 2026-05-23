# Riverside Residential Reassessment

**Live site:** <https://jvanderberg.github.io/riverside-reassessment/>

Maps Village of Riverside, IL residential parcels and compares 2026 reassessed market values against 2025. Single-family homes, two-flats, townhomes, condos. Filter by class or neighborhood, search by address or PIN, click a legend bin to isolate properties by percentage increase.

Built from the [Civic Geo-Data Explorer Recipe](./RECIPE.md). Cook County Assessor data via Socrata; parcel polygons and the village boundary from Cook County GIS.

## Local dev

```sh
npm install
npm run extract   # rebuild static data from local SQLite cache
npm run dev       # vite dev server
npm run build     # production build into dist/
```

`npm run extract` reads from a local SQLite mirror of the Cook County Assessor Socrata datasets — see [`extract-reassessments.cjs`](./extract-reassessments.cjs). The committed `app/public/*.json` files are what the deployed site serves; CI does not re-extract.
