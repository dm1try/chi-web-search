# web-search

Adds a `web_search` tool for [chi](https://github.com/dm1try/samagotchi). It searches through your own SearXNG instance and returns titles, URLs and snippets; the model can read a result with `web_fetch`.

The bundle needs a SearXNG instance with its JSON API enabled (`json` in `search.formats`). For a local instance, disable its rate limiter if needed (`server.limiter: false`).

```sh
chi bundle install web-search
```

Configure it under `bundles: web-search:` in `config.yml`. Every setting is optional.

```yaml
bundles:
  web-search:
    url: http://127.0.0.1:8888
    max_results: 8
    timeout: 10
    language: en
    safesearch: 0
    categories: general
    engines: duckduckgo,brave
```

| Setting | Default | Meaning |
|---|---|---|
| `url` | `http://127.0.0.1:8888` | SearXNG root, an HTTP(S) URL with a host |
| `max_results` | `8` | Results to list, clamped to 1–20 |
| `timeout` | `10` | Seconds for each HTTP read; a positive number |
| `language` | unset | Language sent to SearXNG when configured |
| `safesearch` | unset | Safety level: `0`, `1`, or `2` |
| `categories` | unset | Comma-separated search categories |
| `engines` | unset | Comma-separated engines; SearXNG drops unknown names |

The tool also accepts `query`, `page`, and `time_range` arguments. Tests use stubbed HTTP responses and do not require a running SearXNG.

## Development

```sh
chi bundle check .   # the manifest and its checksums (--fix updates them)
chi bundle test .    # the specs
```

A release is a new `version:` in `manifest.yml` and a tag `v` + that version. chi ships a copy of a tagged version.

MIT license.
