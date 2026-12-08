# agentic-commerce

This repository is a public, dated evidence archive for data posts on X by [@bcsmithx](https://x.com/bcsmithx) about agentic commerce. The posts cover AI agents that shop for people, how retail sites respond to AI crawlers, and the product data those agents read.

Each post that cites numbers has a folder here. The folder holds the data, the archived source material, the scripts used, and a record of the checks done before publishing.

The rules every folder follows are in [EVIDENCE_STANDARD.md](EVIDENCE_STANDARD.md).

## Layout

There is one folder per post, named `YYYY-MM-DD-slug/`. The date is the date the post was published. The slug is a short lowercase name with words separated by hyphens. Example: `2026-01-15-retail-robots-txt/`.

Each folder contains:

| Path | Contents |
|---|---|
| `README.md` | The claim, the method, the limits of the method, the sources, and how to reproduce the result. |
| `data/` | The cleaned data behind each number in the post, as CSV files. |
| `raw/` | Archived copies of the primary sources: raw responses, screenshots, and HTML, as retrieved. |
| `scripts/` | The code used to collect and process the data. |
| `sources.md` | A list of each source with its URL, the path of its archived copy in `raw/`, and the time it was retrieved, with time zone. |
| `review.md` | A log of the checks done on the folder: what was checked, by which reviewer (person or model), on what date, and the result. |

[`_template/`](_template/) contains an empty copy of this layout. New post folders start as a copy of it.

## Download a CSV

Open the file on GitHub and click **Raw**. Save the page that opens.

Or use the raw link directly. The pattern is:

```
https://raw.githubusercontent.com/bcsmithx/agentic-commerce/main/YYYY-MM-DD-slug/data/<file>.csv
```

Replace `YYYY-MM-DD-slug` with the folder name and `<file>` with the file name.

## Import a CSV into Google Sheets

Use either method:

- In a cell, enter the formula `=IMPORTDATA("raw-url")`, replacing `raw-url` with the raw URL of the CSV.
- Download the CSV from the raw link. Then, in Google Sheets, choose **File > Import > Upload** and select the downloaded file.

## Verify a claim

1. Open the folder for the post.
2. Read the claim and the method in its `README.md`.
3. Find the number in the CSV files in `data/`.
4. Trace the number to the archived copy of the source in `raw/`, and find the retrieval timestamp for that copy in `sources.md`.
5. Read `review.md` to see which checks were done, by whom, and with what result.

If a number cannot be traced this way, please open an issue.

## Index

A list of all post folders is kept in [`docs/index.md`](docs/index.md). When GitHub Pages is enabled for the `docs/` folder on the `main` branch, the list is published at https://bcsmithx.github.io/agentic-commerce/.

## Licenses

- Data and documentation are licensed under CC BY 4.0. See [LICENSE-DATA](LICENSE-DATA).
- Scripts are licensed under the MIT License. See [LICENSE-CODE](LICENSE-CODE).
- Archived third-party material in `raw/` folders is not covered by either license. It remains under its original owner's terms.
