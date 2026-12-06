# Hapag food catalog

The bundled SQLite pack contains 26 foods. The 15 entries in the recovered Hapag catalog come from `DiaryKt`. Eleven reference entries were selected from USDA Standard Reference Release 28. The canned items describe generic reference products with the preparation and drained status stated under Food details. The reference values do not identify a Filipino brand or a specific product barcode.

The additional rows use the USDA `FOOD_DES.txt`, `NUT_DATA.txt`, and `WEIGHT.txt` tables, from the [pinned SR28 file mirror](https://github.com/alyssaq/usda-sqlite/tree/1e457b599af101ce463a195867574eba16c81acb/data). ID codes retain their leading zeros. Nutrient codes 208, 203, 205, 204, 307, 291, and 269 are kcal, protein, carbohydrate, fat, sodium, fiber, and sugar per 100 g. Serving weights and amounts come from WEIGHT. The preparation, display names and aliases were curated in Hapag. USDA federal data is public domain. Credit the USDA Agricultural Research Service, National Nutrient Database for Standard Reference, Release 28, and keep the record IDs. The input has no website scraper.

## Import

Edit the three CSVs and run `python3 tools/build-food-catalog.py --version 1` from the repo root. The packaging script regenerates the SQLite asset from the same CSVs. Increment the pack version when publishing an update. Serving kcal and macros are computed by the same `Portion` calculation that stores diary entries. Sodium uses mg. Fiber and sugar use grams. Empty fields mean the source did not supply a value.

The master catalog is read-only. Hapag’s existing diary remains the source for saved foods, user edits, recipes and immutable meal snapshots. A separate SQLite file holds the favorites and usage projection, the last cost of a single-food meal, recent searches and pending reports. A multi-food meal’s cost cannot be attributed to one ingredient. An update validates and atomically replaces only the downloaded catalog. The APK always includes the bundled catalog.

## Datasets still needed

- **DOST–FNRI Philippine Food Composition Tables / PhilFCT.** Obtain a machine-readable release and written redistribution terms before bundling it. Retain the FNRI publication, version, food code and required attribution. The terms for an offline redistributed pack are unconfirmed.
- **Filipino branded canned products and GTINs.** Obtain manufacturer-provided labels and permission to redistribute the supplied data. Retain brand, variant, barcode, manufacturer, label date, serving basis and provenance. A reference USDA product cannot establish a branded value or GTIN.
- **Optional Open Food Facts pack.** Database reuse requires Open Database License 1.0 attribution and compliance with its share-alike terms. Review those terms before mixing it with other catalogs. Product images have separate licensing and the current app does not bundle them.

The generic plantain entry can be found with “saba,” but the variety is unspecified. “Tuyo” is a fish-category shortcut pending a sourced dried-fish entry. The eight canned results are generic SR28 items. No branded barcode is seeded.
