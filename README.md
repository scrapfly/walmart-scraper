<p align="center">
  <a href="https://scrapfly.io/scrapers/walmart"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Walmart Scraper for Python. Product listings and search." width="100%">
  </picture></a>
</p>

# Walmart Scraper for Python

Use `scrape_search` to find items by name. When you already have a list of item URLs, send it directly to `scrape_products`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-walmartcom) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/walmart-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [walmart.py](walmart.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_products` | `urls` | None |
| `scrape_search` | None | `query`, `sort`, `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"query": "QUERY", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": ["string", "null"]},
      "usItemId": {"type": ["string", "null"]},
      "name": {"type": ["string", "null"]},
      "type": {"type": ["string", "null"]},
      "imageInfo": {
        "type": "object",
        "properties": {
          "id": {"type": ["string", "null"]},
          "name": {"type": ["string", "null"]},
          "thumbnailUrl": {"type": ["string", "null"]},
          "size": {"type": ["string", "null"]}
        }
      },
      "canonicalUrl": {"type": ["string", "null"]},
      "classType": {"type": ["string", "null"]},
      "averageRating": {"type": ["number", "null"]},
      "numberOfReviews": {"type": ["integer", "null"]},
      "salesUnitType": {"type": ["string", "null"]},
      "sellerId": {"type": ["string", "null"]},
      "sellerName": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_products</code> · product, reviews</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "product": {
        "type": "object",
        "properties": {
          "availabilityStatus": {"type": "string"},
          "averageRating": {"type": "number"},
          "brand": {"type": "string"},
          "shortDescription": {"type": "string"},
          "id": {"type": "string"},
          "name": {"type": "string"},
          "orderLimit": {"type": "integer"},
          "type": {"type": "string"}
        }
      },
      "reviews": {
        "type": "object",
        "properties": {
          "averageOverallRating": {"type": "number"},
          "customerReviews": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "reviewId": {"type": "string"},
                "rating": {"type": "number"},
                "reviewSubmissionTime": {"type": "string"},
                "reviewText": {"type": "string"},
                "reviewTitle": {"type": ["string", "null"]}
              }
            }
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/walmart-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
