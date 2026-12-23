# Public Read-Only HTTP Endpoints (`/api/v1`)

All `/api/v1/*` endpoints are read-only (`GET` only; other methods return `405`), require no authentication, set `Access-Control-Allow-Origin: *`, and allow `120` requests per minute per client address.

## `GET /api/v1/jobs`

Lists every non-draft, non-removed caption job.

Response (`200 OK`):

```json
{
  "jobs": [
    {
      "id": "11111111111111111111111111111111",
      "title": "A quiet lake at dusk",
      "image": "http://localhost:4173/media/22222222222222222222222222222222",
      "reward": "0.01",
      "symbol": "ETH",
      "status": "open",
      "deadline": 1798602385000,
      "captions": 3,
      "url": "http://localhost:4173/app/claim/11111111111111111111111111111111"
    }
  ]
}
```

## `GET /api/v1/jobs/{id}`

Returns a single opened job by its 32-character hex `id`, or `404` if it does not exist or is still a draft.

Status values:
- `open` — accepting captions.
- `ended` — deadline passed; no new captions, poster may still pick and pay or close.
- `paid` — winning caption picked and verified payment recorded in Receipts.
- `closed` — closed after deadline with nobody paid.

## `GET /api/health`

Reports app mode (`maintenance` or `live`), Robinhood Chain (`4663`) block liveness, rail configuration validity, storage health, and Ask availability. Returns `200` even during maintenance mode.
