# Barnes & Noble Locations

A static JSON dataset of all Barnes & Noble bookstore locations in the United States, refreshed monthly and served via GitHub Pages.

**Live data:** https://mission-mischief.github.io/barnes-and-noble/data/barnes-noble.json

## Data

Each record includes name, address, city, state, zip, lat/lng coordinates, phone, and website.

The dataset is queried from the [Overture Maps Foundation](https://overturemaps.org/) places dataset via AWS Athena and committed back to this repo automatically on the 1st of each month.

## Credit

Location data sourced from [Overture Maps Foundation](https://overturemaps.org/) under the [CDLA Permissive 2.0](https://cdla.dev/permissive-2-0/) license.
