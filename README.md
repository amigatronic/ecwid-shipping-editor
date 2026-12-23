# Ecwid shipping editor

A single-file, offline tool to view and edit the shipping fields of an Ecwid catalog CSV export and save a CSV ready to be imported back into Ecwid.

It keeps only the rows with `type = product` and lets you edit, inline:

- `product_shipping_type`
- `product_shipping_black_list`
- `product_shipping_white_list`

![Editor screenshot](docs/images/04_edit.png)

## Features

- Product thumbnail, `product_internal_id`, SKU and name for every product
- Inline editing of the shipping type and of both lists
- Real shipping method names instead of opaque IDs (typed by hand, or imported from the Ecwid API response)
- Search by ID, SKU, name or shipping method name; filter by shipping type; "changed only" view
- Bulk editing of the selected rows
- Save only the changed products (recommended for import) or the full catalog
- Untouched cells are written back exactly as loaded
- No installation, no server, no network access except the optional thumbnails

## Requirements

Windows 10 or later and a modern Chromium-based browser (Google Chrome, Microsoft Edge).

## Usage

1. In the Ecwid admin go to **Catalog > Data Import & Export** and click **Export Catalog**. Keep a backup copy of the file.
2. Double-click `ecwid_shipping_editor.htm`.
3. Click **Choose File** and select the exported CSV.
4. (Optional) Click **Shipping method names** and name your shipping method IDs.
5. Edit the table, then click **Save changes only (for import)**.
6. In Ecwid go to **Catalog > Data Import & Export**, click **Import File** and choose the saved CSV.

The complete instructions, with screenshots, are in [docs/Ecwid_Shipping_Editor_Manual.pdf](docs/Ecwid_Shipping_Editor_Manual.pdf).

## Important notes

- Ecwid ignores empty cells in the black list and white list columns on import, so a list cannot be emptied through the CSV.
- It is not documented whether an imported list replaces or extends the existing one: test with a single product first.
- The lists are meant to be used with the `SELECTED_METHODS` shipping type.
- Never commit your catalog export: `.gitignore` already excludes `catalog_*.csv` and the generated files.

## Repository content

| Path | Content |
| --- | --- |
| `ecwid_shipping_editor.htm` | The tool |
| `docs/Ecwid_Shipping_Editor_Manual.pdf` | User manual |
| `docs/images/` | Screenshots used in the manual |
| `examples/sample_catalog.csv` | Small fictitious catalog to try the tool |
| `examples/sample_method_names.json` | Example names file (ID to name) |
| `examples/shipping_options_api_response.json` | Example Ecwid API response accepted by *Import names...* |

## License

Copyright 2026 Arky - amigatronic.com. Licensed under the [Apache License 2.0](LICENSE).

This project is not affiliated with or endorsed by Ecwid or Lightspeed.
