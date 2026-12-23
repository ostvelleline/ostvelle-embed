# OSTVELLE Embed — Plug Widget and Read-Only Job API

Lightweight integration kit for embedding an open OSTVELLE caption job on any external webpage and reading the public `/api/v1` job feed.

## How the embed works

OSTVELLE serves `/embed.js` and `/embed/{jobId}` with `frame-ancestors *` enabled only on embed routes (all other routes set `frame-ancestors 'none'`).

Add one script tag where you want the job card to appear, pointing to your running OSTVELLE host:

```html
<script src="http://localhost:4173/embed.js" data-job="11111111111111111111111111111111" async></script>
```

What `embed.js` does:
- Validates that `data-job` is a 32-character lowercase hex ID.
- Inserts a lazy-loaded `<iframe>` pointing to `{origin}/embed/{jobId}` (max width `480px`).
- Listens for `postMessage` resize notifications scoped strictly to `e.origin === origin && e.source === frame.contentWindow && e.data?.ostvelle === id`, clamping height to `900px`.
- Never reads host cookies, never injects CSS into the host page, and requires no API key.

## Repository layout

- `embed.js` — Reference copy of the host-side loader script (`public/js/embed.js` in `ostvelle`).
- `docs/API-V1.md` — Read-only `/api/v1/jobs`, `/api/v1/jobs/{id}`, and `/api/health` contract.
- `examples/host.html` — Minimal static HTML page demonstrating a local embed against `http://localhost:4173`.

## License

MIT — see [LICENSE](LICENSE).
