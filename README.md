<p align="center">
  <a href="https://scrapfly.io/scrapers/bing"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Bing Scraper for Python. Search results and keywords." width="100%">
  </picture></a>
</p>

# Bing Scraper for Python

Pass the same query to `scrape_search` and `scrape_keywords` to compare the pages Bing returns with the searches it suggests.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-bing-search-using-python) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/bing-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [bing.py](bing.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_keywords` | `query` | None |
| `scrape_search` | `query` | `max_pages` |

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
      "position": {"type": "integer"},
      "title": {"type": "string"},
      "url": {"type": "string"},
      "origin": {"type": ["string", "null"]},
      "domain": {"type": ["string", "null"]},
      "description": {"type": "string"},
      "date": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_keywords</code> · suggestions</summary>

Search suggestions in the order Bing returns them.

```json
{"type": "array", "items": {"type": "string"}}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/bing-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
