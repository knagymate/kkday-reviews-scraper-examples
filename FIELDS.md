# Output fields of the KKday Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `pageUrl` | string | Page URL | `https://www.kkday.com/en-us/product/2312-universal-studios-s…` |
| `pageId` | string | Page ID | `23270` |
| `reviewId` | string | Review ID | **personal** |
| `needTranslate` | boolean | Need Translate | `false` |
| `images` | array | Images | **personal** |
| `originalTitle` | string | Original Title | `With my ride or die crew` |
| `translatedTitle` | string | Translated Title | `Universal Studios Singapore really isn't Universal Studios…` |
| `originalBody` | string | Original Body | `Although most of the ride is close it totally worth it…` |
| `translatedBody` | string | Translated Body | `A compact park, you won't need 'Kyusoku Jikan' foot patches…` |
| `rating` | integer | Rating | `5` |
| `helpfulCount` | integer | Helpful Count |  |
| `travelDate` | string | Travel Date | `2026-12-17 00:00:00` |
| `postDate` | string | Post Date | `2026-12-19 01:13:05` |
