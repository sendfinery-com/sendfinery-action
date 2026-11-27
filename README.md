# Sendfinery API — GitHub Action

Check a domain's SPF, DKIM, DMARC and MX records, look up DNS and read email headers. Web, API, MCP.

Sendfinery checks the DNS records behind a domain's email. The domain check reads SPF, DKIM, DMARC and MX at once, follows every SPF include and counts the 10 DNS lookups SPF allows. Six single checks cover SPF, DKIM, DMARC, MX lookup, DNS lookup and an email header analyzer. Each check is a web page, a REST API route and an MCP tool, and runs without an account. With an account, Sendfinery checks your domains again every week and reads the DMARC aggregate reports that arrive at your report address.

Calls the [Sendfinery API](https://sendfinery.com) from a workflow: every operation, one step each. Jobs are waited for and their result is downloaded.

## Get an API key

[Create a key](https://sendfinery.com/go/gh-action?to=/app/api-keys) and store it as the repository secret `SENDFINERY_API_KEY`. The key is optional: without `api-key` the action runs on the anonymous tier, with lower limits.

## Usage

```yaml
on: push
jobs:
  sendfinery:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.1
      - uses: sendfinery-com/sendfinery-action@v1.0.0
        with:
          operation: get_me
          api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `operation` | yes |  | The API operation to call: get_me, list_watched_domains, watch_domain, get_watched_domain, unwatch_domain, check_domain, analyze_email_headers, lookup_dns, lookup_mx, check_dmarc, check_dkim, check_spf. |
| `file` | no |  | Path of the file to upload, for operations that take one. |
| `json` | no |  | The request body as a JSON object, for operations that take one. |
| `query` | no |  | Path, query and form parameters, one key=value per line; repeat a key for a list. |
| `api-key` | no |  | Your Sendfinery API key, from a secret. Optional: without one the anonymous tier's lower limits apply; a key raises them. Create one at https://sendfinery.com/go/gh-action?to=/app/api-keys |
| `output` | no |  | Where to write the answer (default: a file in the runner's temp directory, named after the operation). |
| `fail-if` | no |  | A jq expression on a JSON answer; the step fails when it is true (e.g. `.valid == false`). |
| `base-url` | no | `https://api.sendfinery.com` | The API base URL. |

## Outputs

| Output | Description |
|---|---|
| `status` | The HTTP status of the last API call. |
| `output` | The path of the file holding the answer. |

## Operations

### `get_me`

Your plan, remaining requests, and remaining credits — `GET /v1/me`.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: get_me
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

### `list_watched_domains`

List your watched domains — `GET /v1/domains`.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: list_watched_domains
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

### `watch_domain`

Watch a domain — `POST /v1/domains`.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: watch_domain
    json: |
      {
        "domain": "example.com"
      }
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

### `get_watched_domain`

Get a watched domain's report — `GET /v1/domains/{name}`.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: get_watched_domain
    query: |
      name=<name>
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

### `unwatch_domain`

Stop watching a domain — `DELETE /v1/domains/{name}`.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: unwatch_domain
    query: |
      name=<name>
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

### `check_domain`

Check a domain's email setup (SPF, DKIM, DMARC, MX) — `POST /v1/domaincheck/check`.
Costs 3 credits.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: check_domain
    json: |
      {
        "domain": "example.com"
      }
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

### `analyze_email_headers`

Analyze an email header — `POST /v1/headers/analyze`.
Costs 1 credit.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: analyze_email_headers
    json: |
      {
        "headers": "Received: from mail.example.net (mail.example.net [192.0.2.10])\n\tby mx.example.com with ESMTPS; Tue, 3 Nov 2026 10:00:05 +0000\nAuthentication-Results: mx.example.com; spf=pass smtp.mailfrom=example.net;\n\tdkim=pass header.d=example.net; dmarc=pass header.from=example.net\nFrom: News <news@example.net>\nSubject: Your order\nDate: Tue, 3 Nov 2026 10:00:00 +0000\n"
      }
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

### `lookup_dns`

Look up a domain's DNS records — `POST /v1/dns/lookup`.
Costs 1 credit.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: lookup_dns
    json: |
      {
        "domain": "example.com"
      }
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

### `lookup_mx`

Look up a domain's mail servers (MX) — `POST /v1/mx/lookup`.
Costs 1 credit.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: lookup_mx
    json: |
      {
        "domain": "example.com"
      }
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

### `check_dmarc`

Check a domain's DMARC policy — `POST /v1/dmarc/check`.
Costs 1 credit.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: check_dmarc
    json: |
      {
        "domain": "example.com"
      }
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

### `check_dkim`

Check a domain's DKIM keys — `POST /v1/dkim/check`.
Costs 1 credit.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: check_dkim
    json: |
      {
        "domain": "example.com",
        "selector": "google"
      }
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

### `check_spf`

Check a domain's SPF record — `POST /v1/spf/check`.
Costs 1 credit.

```yaml
- uses: sendfinery-com/sendfinery-action@v1.0.0
  with:
    operation: check_spf
    json: |
      {
        "domain": "example.com"
      }
    api-key: ${{ secrets.SENDFINERY_API_KEY }}
```

API reference: https://sendfinery.com/docs · Base URL: `https://api.sendfinery.com`

## Support

https://sendfinery.com/support

This repository is generated from the live API; changes to its files are overwritten.
