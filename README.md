# EU TARIC Tariff Measures - 162k duties by HS code

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/eu-taric-tariff-measures) ![Licence](https://img.shields.io/badge/licence-CC_BY_4.0-blue) ![Records](https://img.shields.io/badge/records-162%2C582-green)

Search 162,582 EU TARIC customs measures (duties, preferences, quotas, anti-dumping, controls) by HS code, origin country and measure type. Embedded official data, pay per record.

## What you get
- **162,582 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [EU TARIC Tariff Measures - 162k duties by HS code on Apify](https://apify.com/phonic_lily/eu-taric-tariff-measures).

## One record
```json
{
  "taric_code": "0100000000",
  "hs2": "01",
  "hs4": "0100",
  "hs6": "010000",
  "direction": "import",
  "origin": "United Kingdom",
  "origin_code": "GB",
  "measure_type": "Tariff preference",
  "legal_base": "Decision 2253/20",
  "duty": "0.000 %",
  "start_date": "01-01-2021",
  "end_date": null
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/eu-taric-tariff-measures').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~eu-taric-tariff-measures/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `taric_code` | 10-digit TARIC goods code. |
| `hs2` | HS chapter (first 2 digits), derived from the code. |
| `hs4` | HS heading (first 4 digits), derived from the code. |
| `hs6` | HS subheading (6 digits), derived. |
| `direction` | import or export. |
| `origin` | Origin country or group. |
| `origin_code` | ISO2 or TARIC geographical code. |
| `measure_type` | Measure type. |
| `legal_base` | Legal base. |
| `duty` | Duty as published (text, may be conditional). |
| `start_date` | Start date as published (DD-MM-YYYY). |
| `end_date` | End date as published; null = open-ended. |
| `start_date_iso` | Start date ISO, derived. |
| `end_date_iso` | End date ISO, derived; null = open-ended. |

## Data, licence and attribution
Integrated Tariff of the European Union (TARIC), DG TAXUD, published under CC BY 4.0 (Commission Decision 2011/833/EU: credit the source and indicate changes). Changes: spreadsheet rows converted to JSON, derived columns hs2/hs4/hs6/start_date_iso/end_date_iso added, trailing whitespace trimmed. Duty text is the source's own and is not always a plain percentage. Informational only; the Official Journal and TARIC prevail. Null means the source gives no value; it is never 0.

**Licence:** CC BY 4.0 (Commission Decision 2011/833/EU)

**Attribution:** Source: European Commission, DG TAXUD, TARIC (CC BY 4.0, Decision 2011/833/EU). Changes made: rows reformatted from the Duties Import/Export spreadsheets; hs2/hs4/hs6 and ISO date columns derived from the code and dates; trailing spaces trimmed; measures otherwise unchanged.

Snapshot date: 2026-07. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/eu-taric-tariff-measures.html](https://adminglobalcostdata.github.io/datasets/eu-taric-tariff-measures.html).

Same theme:
- [UK Tariff Quotas 2026 - 779 quotas with volumes](https://github.com/adminglobalcostdata/uk-trade-tariff-quotas)
- [US HTS Tariff - 14,300 codes with duty rates](https://github.com/adminglobalcostdata/us-hts-tariff)
- [Canada Customs Tariff: 12,463 Items & Rates](https://github.com/adminglobalcostdata/ca-customs-tariff)
- [Australia Working Tariff: 5,735 Codes & Rates](https://github.com/adminglobalcostdata/au-working-tariff)
- [HS Code Concordance - US, EU, Canada, Australia](https://github.com/adminglobalcostdata/customs-hs-code-concordance)
- [HS Code Duties and Trade Flows: US EU CA AU](https://github.com/adminglobalcostdata/hs-code-duties-and-trade-flows)
