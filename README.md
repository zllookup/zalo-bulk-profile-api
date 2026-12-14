# Zalo Number Profile API | ZL Lookup

Zalo profile reports for phone numbers. Interpret registration, optional account fields and avatar estimates.

Read `registered` separately from `uid` and `avatar_url`. A missing optional field leaves that attribute unknown. Avatar estimates describe the picture and cannot verify a person’s age or identity.

- **API documentation:** https://zllookup.com/api-docs
- **API base URL:** `https://api.zllookup.com`
- **Authentication:** `X-API-Key` header
- **Get an API key:** https://zllookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=zllookup_zalo-bulk-profile-api
- **Pricing:** https://zllookup.com/pricing

## Products in this repository

| Product | Code | How it runs | Input | Product page |
|---|---|---|---|---|
| Zalo Bulk Number Profile | `zalo_profile_batch` | Bulk task (file or JSON) | phone number (E.164) | https://zllookup.com/products/zalo_profile |

## Zalo Bulk Number Profile (`zalo_profile_batch`)

Output the registration status, and provide account identifier, avatar URL, and avatar profile fields when available.

| Code | Entries per task | Minimum billable |
|---|---|---|
| `zalo_profile_batch` | 1–500,000 | 500 |

When a task has billable results, at least the minimum billable count is charged (0 = only the billable results). A task with no billable results is refunded in full.

### Submit a task — `POST /api/v1/bulk-tasks`

Each task accepts 1–500,000 numbers from one country. The minimum charge covers 500 entries when there are billable results. Include the country calling code in each number.

For multipart uploads, put `country` before `file`. For JSON, include `service_type`, `country` and an `identifiers` array. The bundled clients demonstrate file uploads.

```bash
curl -X POST "https://api.zllookup.com/api/v1/bulk-tasks" \
  -H "X-API-Key: sk_your_api_key" \
  -F service_type=zalo_profile_batch \
  -F country=US \
  -F file=@numbers.txt
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "id": "3f9c2a7d8e4b4c1a9f0e6b2d5c8a7e13",
    "product": "zalo_profile_batch",
    "status": "processing",
    "country": "US",
    "submitted_lines": 509,
    "total": 509,
    "invalid_cnt": 0,
    "no_code_cnt": 0,
    "other_country_cnt": 0,
    "duplicate_cnt": 0,
    "preparing": true,
    "created_at": "2026-09-08T09:30:00Z"
  }
}
```

`country` is required and must come **before** `file` in the multipart body. Every number must carry its country code and belong to that country; other rows are left out and not charged.

### Check the task — `GET /api/v1/bulk-tasks/{id}`

```bash
curl "https://api.zllookup.com/api/v1/bulk-tasks/TASK_ID" \
  -H "X-API-Key: sk_your_api_key"
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "id": "3f9c2a7d8e4b4c1a9f0e6b2d5c8a7e13",
    "product": "zalo_profile_batch",
    "status": "success",
    "country": "US",
    "submitted_lines": 509,
    "total": 500,
    "invalid_cnt": 3,
    "no_code_cnt": 0,
    "other_country_cnt": 0,
    "duplicate_cnt": 6,
    "preparing": false,
    "success_cnt": 495,
    "failure_cnt": 5,
    "result_url": "https://…/result.csv",
    "created_at": "2026-09-08T09:30:00Z"
  }
}
```

Save `data.id`. While `data.preparing` is true, the total may change. Wait 30 seconds between checks of `GET /api/v1/bulk-tasks/{id}`. Download `data.result_url` when `data.status` is `success`.

**Result columns**

| Column | Example | Description |
|---|---|---|
| `identifier` | 12345678900 | Detect numbers, including country code. |
| `registered` | true | Zalo Registration Status. |
| `uid` | 452114152 | Obtained Zalo account identifier. |
| `avatar_url` | https://s160-ava-talk.zadn.vn/example.jpg | Obtained avatar URL. |
| `category` | individual portrait | Avatar category identified from the image. |
| `age` | 31 | Estimated age from the avatar. |
| `gender` | male | Gender inferred from the avatar. |
| `skin_color` | asian | Skin tone classification inferred from the avatar. |

## Limits, timeouts and errors

- **Bulk files:** `.txt` or `.csv`, one identifier per line. Read `max_file_bytes` from the public `GET /api/v1/bulk-products` catalog with the `X-App-Code: zalo` header for the current file size limit. An optional `Idempotency-Key` header (up to 128 characters) returns the original task when a submit is replayed.
- Unused reserved balance is refunded when a task settles.
- `GET /api/v1/balance` returns the balance in USD micros (`data.balance_micros`, 1,000,000 = USD 1).

| Code | Meaning |
|---|---|
| `40000` | Unsupported service type or conflicting request fields |
| `40001` | Invalid JSON body |
| `40002` | Invalid number |
| `40100` | Missing or invalid API key |
| `40200` | Insufficient balance |
| `42200` | The number could not be determined at this time; no data, not charged |
| `42900` | A usage quota is exhausted, or there are too many unfinished orders |
| `42901` | All five in-flight slots are busy, or a multi check is already running; not charged, honor `Retry-After` |
| `50303` | At capacity right now; not charged, retry after `Retry-After` seconds |
| `50400` | Did not finish within its timeout; not charged |
| `50300` | Validation service maintenance |

Do not blindly repeat a request after an uncertain client-side timeout; check your balance or task first.

## Runnable examples in seven languages

Every client reads the key from `ZLLOOKUP_API_KEY` and supports `MODE` = `bulk`.

| Language | Folder | Run |
|---|---|---|
| Python | [`examples/python`](examples/python) | `python3 client.py` |
| Node.js | [`examples/nodejs`](examples/nodejs) | `node client.js` |
| Go | [`examples/go`](examples/go) | `go run .` |
| Java | [`examples/java`](examples/java) | `java Client.java` |
| C# | [`examples/csharp`](examples/csharp) | `dotnet run` |
| PHP | [`examples/php`](examples/php) | `php client.php` |
| Shell / curl | [`examples/shell`](examples/shell) | `./client.sh` |

`examples/numbers.txt` contains reserved example identifiers that only show the file format. Use your own authorized list.

## Frequently asked questions

### What does the minimum billable count mean?

If a task has billable results, at least the product's minimum is charged. A task with no billable results is refunded in full.

### Where is the price?

See the [ZL Lookup pricing page](https://zllookup.com/pricing). This repository does not hard-code prices.

## Official resources and responsible use

- Documentation: https://zllookup.com/api-docs
- Registration: https://zllookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=zllookup_zalo-bulk-profile-api
- Pricing: https://zllookup.com/pricing
- OpenAPI contract: [`openapi.yaml`](openapi.yaml) · Machine-readable facts: [`product.json`](product.json) · [`llms.txt`](llms.txt)
- License: [MIT](LICENSE) for the sample code

Process only identifiers you are authorized to check and follow applicable privacy laws and platform terms. Zalo and related marks belong to their owners; no affiliation or endorsement is implied.

---

*Last reviewed: 2026-12-14 · Maintained by ZL Lookup.*
