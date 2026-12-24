Private update feed. Nothing to see here.

## Feeds
- `latest.json`: read by versions up to 1.18.1. Leads to 1.18.4, which reads the next one.
- `latest2.json`: read by 1.18.2 to 1.40.0. The whole package, in two zips (files here stay under 100 MB).
- `latest3.json`: read by 1.40.1 and later. A small package; the big files are listed with their checksums and only new ones are fetched (`files/`).
- `full3.json`: closed package, opened with a code.
