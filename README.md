# KKday Reviews Scraper: Python & JavaScript examples

Download reviews of KKday tours, tickets and activities as JSON, CSV or Excel, with the original text next to the translation.

These examples use the [KKday Reviews Scraper](https://apify.com/knagymate/kkday-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by KKday.

## What you get

- Rating out of 5, title and text
- Original and translated title and text side by side, useful for the many reviews written in Chinese
- Date of the review and date of the trip
- Four sort orders: newest, highest rating, lowest rating and most helpful
- Links to the photos of a review

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 40 real rows. Names, IDs, profile links and reply texts of people are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Attractions and tour operators:** follow new visitor reviews of your own tickets and tours
- **Product managers at ticket sellers:** see what visitors complain about before you change a ticket, an entry slot or a meeting point
- **Competitor monitoring:** compare what visitors praise and criticise at similar attractions
- **Academic NLP and sentiment research:** collect review texts with ratings and dates as labels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "startUrl": "https://www.kkday.com/en-us/product/2312-universal-studios-singapore-ticket",
    "maxReviews": 50
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/kkday-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("postDate"), item.get("rating"), item.get("translatedBody"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  startUrl: "https://www.kkday.com/en-us/product/2312-universal-studios-singapore-ticket",
  maxReviews: 50
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/kkday-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.postDate, item.rating, item.translatedBody);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $5.02 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.27 | $0.15 |
| 1,000 reviews | $5.02 | $3.00 |
| 10,000 reviews | $50.02 | $30.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/kkday-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Monitor new reviews | Reviews since a date. Move the date forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/kkday-reviews-scraper) |
| Find complaints | Lowest ratings first, to see what goes wrong most often. | [find-complaints.json](examples/find-complaints.json) | [Run it](https://apify.com/knagymate/kkday-reviews-scraper) |
| Translate reviews | The translation into Japanese next to the original text. Change `language` for another one. | [translate-to-japanese.json](examples/translate-to-japanese.json) | [Run it](https://apify.com/knagymate/kkday-reviews-scraper) |
| Most helpful reviews | Sorted by helpful votes, as KKday orders them. | [most-helpful.json](examples/most-helpful.json) | [Run it](https://apify.com/knagymate/kkday-reviews-scraper) |

## FAQ

**What are the limits?** One KKday product per run. The Actor returns 100 reviews by default; `maxReviews` changes that.

**Does `language` filter the reviews?** No. It sets the language of the translation, one of 17 languages and regional variants. Reviews in all languages are returned, with the original text in `originalBody`.

**Can I sort and set a date at the same time?** With `cutoffDate` the Actor always reads the newest reviews first, so `sortBy` is ignored.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of KKday and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [Klook Reviews Scraper](https://apify.com/knagymate/klook-reviews-scraper): activity and hotel reviews from Klook, with original and translated text and photos.
- [Klook Activities Scraper](https://apify.com/knagymate/klook-activities-scraper): prices, ratings and booking counts of tours, tickets and experiences on Klook.
- [WAUG Reviews Scraper](https://apify.com/knagymate/waug-reviews-scraper): reviews of tours, attractions and activities on WAUG, with photos and merchant replies.
- [MyRealTrip Tours & Tickets Scraper](https://apify.com/knagymate/my-real-trip-tours-scraper): prices, discounts and ratings of tours, tickets and activities on MyRealTrip (마이리얼트립).
- [Traveloka Reviews Scraper](https://apify.com/knagymate/traveloka-reviews-scraper): hotel and activity reviews from Traveloka, with original and translated text and business replies.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
