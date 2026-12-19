# Shopify Product CSV Preflight Samples & Checklist

Small, deliberately broken Shopify-style product CSV files and a pre-upload checklist for checking a product import file before you upload it. The samples use made-up product names and `example.com` image links, and each faulty row shows one specific CSV mistake, so you can practice finding problems by hand or test a CSV checker against known cases.

## Contents

| File | What it shows |
|---|---|
| [`samples/sample_5rows.csv`](samples/sample_5rows.csv) | 5 products (6 lines including the header). A missing title, a duplicate SKU, a decimal comma that splits a row, and an image URL without `https://`. |
| [`samples/roastery_catalog_broken.csv`](samples/roastery_catalog_broken.csv) | A coffee roaster catalog with four RFC 4180 edge cases left unfixed. |
| [`samples/roastery_catalog_fixed.csv`](samples/roastery_catalog_fixed.csv) | The same catalog with those four cases corrected. |

## 8-item pre-upload checklist

- [ ] **Title on the first row of each product.** Rows that share a URL handle (called `Handle` in older templates) can hold variants or extra images and may leave `Title` blank, but the first row of each product needs a title.
- [ ] **Same column count on every row.** Each row should have the same number of fields as the header row.
- [ ] **Decimal points, not decimal commas.** Write prices as `29.50`, not `29,50`. In a comma-separated file, `29,50` splits into two fields and shifts the rest of the row.
- [ ] **Quotes where the syntax needs them.** Wrap any field that contains a comma, a double quote, or a line break in double quotes, and write a literal double quote inside a field as two double quotes (`""`).
- [ ] **No repeated non-blank SKUs.** Check that no non-blank SKU appears twice. Blank SKUs do not count as duplicates.
- [ ] **Complete image URLs.** Image links should be full `https://` URLs. Open a few of them to confirm they load.
- [ ] **Header names match the template.** Older templates use `Handle`, `Variant SKU`, `Variant Price`, and `Image Src`; Shopify's current product CSV template uses `URL handle`, `SKU`, `Price`, and `Product image URL`. Compare your header row with a current Shopify CSV template.
- [ ] **UTF-8 encoding, and a backup.** Save the file as UTF-8 CSV. If Windows Excel shows garbled characters when you double-click a UTF-8 file, open it with **Data > From Text/CSV** and choose UTF-8, or save a UTF-8 copy with a BOM. Keep a copy of the original file before you edit anything.

## Sample 1: `samples/sample_5rows.csv`

5 products, 6 lines including the header:

```csv
Handle,Title,Vendor,Variant SKU,Variant Price,Image Src,Status
cotton-tee,Cotton Tee,Studio,T-001,19.90,https://example.com/tee.jpg,draft
cotton-tote,,Studio,T-002,24.00,https://example.com/tote.jpg,draft
studio-mug,Studio Mug,Studio,T-001,16.50,https://example.com/mug.jpg,draft
canvas-apron,Canvas Apron,Studio,T-003,29,50,https://example.com/apron.jpg,draft
linen-bag,Linen Bag,Studio,T-004,12.00,example.com/bag.jpg,draft
```

| Line | What is wrong |
|---|---|
| 2 | Nothing. This row is clean. |
| 3 | `Title` is blank on the first row of `cotton-tote`. |
| 4 | SKU `T-001` is already used by `cotton-tee` on line 2. |
| 5 | The price `29,50` adds a comma, so the row has 8 fields instead of 7. |
| 6 | `example.com/bag.jpg` is missing `https://`. |

### Expected validator findings

Running this file through the [ShopDataFix CSV Validator](https://shopdatafix.com/shopify-csv-validator/) gives the summary **5 records, 5 products, 5 variants, 2 errors, 3 warnings**, plus 4 separate `Fix` notes on line 1 that suggest changing the legacy header names to the current ones.

| Line | Field | Finding | Level |
|---|---|---|---|
| 3 | Title | Missing title on the first record of a product. | Error |
| 4 | SKU | SKU already used. Check before importing. | Warning |
| 5 | Record | Column count differs from header. Check separators. | Error |
| 5 | Product image URL | Check image URL syntax. Availability was not tested. | Warning |
| 6 | Product image URL | Check image URL syntax. Availability was not tested. | Warning |

Line 5 produces two findings because the decimal comma in `29,50` pushes `50` into the `Product image URL` column. The validator reports both the wrong column count and the invalid value that landed in the image URL field. Changing `29,50` to `29.50` fixes both.

The same findings are shown in the [Dev.to walkthrough](https://dev.to/114_114las_5fc1527f3b7e4b/how-to-find-shopify-product-csv-import-errors-before-you-upload-39o5).

## Sample 2: roastery catalog, broken vs. fixed

Both files have the same 6-column header, `URL handle,Title,Description,SKU,Price,Status`, and cover four RFC 4180 edge cases from the [Hashnode deep-dive](https://shopdatafix.hashnode.dev/how-commas-quotes-and-multiline-cells-break-csv-imports-and-shift-line-numbers).

| Case | Broken file | Fixed file |
|---|---|---|
| Comma inside a title | `ethiopia-guji,Ethiopia Guji, Washed 250g,...` is read as 7 fields instead of 6, and ` Washed 250g` lands in `Description`. | `ethiopia-guji,"Ethiopia Guji, Washed 250g",...` is read as one title. |
| Decimal comma in a price | `kenya-aa,...,24,90,draft` is read as 7 fields, and the columns after the price shift right. | `kenya-aa,...,24.90,draft` |
| Literal double quote in a title | `glass-carafe,12" Carafe, Borosilicate,...` is unquoted, so the comma splits the title. | `glass-carafe,"12"" Carafe, Borosilicate",...` is read back as `12" Carafe, Borosilicate`. |
| Line breaks inside a cell | `colombia-decaf` has a quoted description with two line breaks, so it spans physical lines 2–4. `espresso-blend` is spreadsheet row 3 but physical line 5. | Same content. The line breaks are valid because the cell is quoted; just remember that row numbers and physical line numbers differ. |

In the broken file, the unquoted `ethiopia-guji`, `kenya-aa`, and `glass-carafe` rows each parse into 7 fields instead of 6. In the fixed file, every row parses into 6 fields.

If a line-based error log reports a problem on "line 5", look for multiline cells in earlier rows before you inspect row 5 in your spreadsheet.

## References & tools

- Shopify product CSV documentation: <https://help.shopify.com/en/manual/products/import-export/using-csv>
- Dev.to walkthrough, finding Shopify product CSV import errors before you upload: <https://dev.to/114_114las_5fc1527f3b7e4b/how-to-find-shopify-product-csv-import-errors-before-you-upload-39o5>
- Hashnode deep-dive, how commas, quotes, and multiline cells break CSV imports: <https://shopdatafix.hashnode.dev/how-commas-quotes-and-multiline-cells-break-csv-imports-and-shift-line-numbers>
- Browser-local validator: <https://shopdatafix.com/shopify-csv-validator/>. Files stay locally in your browser, and no account or Shopify store access is required. Product export is currently in preview.

## Disclosure

ShopDataFix is an independent tool and is not affiliated with Shopify.

## License

[MIT](LICENSE)
