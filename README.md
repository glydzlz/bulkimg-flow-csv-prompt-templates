# BulkIMG Flow CSV Prompt Templates

![Four shortlisted creatives from the 60-row test: a weekend market, a cobalt studio setup, a travel bag and spring tulips](assets/meta-tiktok-ad-preview.webp)

See all 60 test images, including the 16 set aside during manual review, or import the CSV and try a batch online. [Full test report](https://bulkimgflow.com/blog/meta-tiktok-ad-creatives-csv) · [中文实测报告](https://bulkimgflow.com/zh/blog/meta-tiktok-ad-creatives-csv) · [Open the prompt workspace](https://bulkimgflow.com/workspace/text-to-image)

Ready-to-import prompts for social ads and ecommerce visuals. Replace the example product details with your own and keep one creative brief per row.

## Download a template

| CSV | Rows | What’s inside |
| --- | ---: | --- |
| [Meta and TikTok ad creatives](templates/meta-tiktok-ad-creatives-60.csv) | 60 | Four ad angles across square, portrait feed and vertical placements. |
| [Ecommerce product scenes](templates/ecommerce-product-scenes.csv) | 4 | Product-page images, a social post and an email banner in a consistent studio style. |

## Run your first batch

1. Download a CSV and open it in your spreadsheet editor. Keep the `prompt` header and save as UTF-8 CSV.
2. Import the file in the prompt workspace. Each populated `prompt` row creates one task. Start with a few rows and check the brief, model and output count in the preview. [BulkIMG Flow](https://bulkimgflow.com/)
3. Generate, inspect the results at the intended size, and export the finished images with their prompt manifest. Leave headlines and buttons for your design editor.

## CSV fields

| Field | Purpose |
| --- | --- |
| `prompt` | Full instruction for one image task. Required. Quote a field that contains commas or line breaks. |
| `Ratio` | Generation ratio for the row in the ad template. Choose a model that supports it. |
| `Target ratio` | Delivery ratio for placement. For the 4:5 feed images in the test, generate at 3:4 and crop after export. |
| `Article ID`, `Image type`, `Article / section`, `Visual brief` | Row ID, creative angle, scene name and short visual summary for tracking ad variants. |
| `asset_id`, `channel` | Asset ID and intended placement for an ecommerce scene. |

The four previews are `AD-10`, `AD-17`, `AD-31` and `AD-60` from the test archive. The report includes the download with all 60 images and their row-by-row review decisions.
