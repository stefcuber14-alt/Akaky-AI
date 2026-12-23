# Akaky AI

Repository for the Akaky project and its Cloudflare Worker API.

## Cloudflare Worker deployment

The Worker source is in `worker.js`. It uses Cloudflare Workers AI with the model
`@cf/google/gemma-4-26b-a4b-it` for both response generation and the AKAKY RRS review pass.

The AI binding is configured in `wrangler.toml` as `AI`.

### GitHub Actions setup

Add these repository Actions secrets:

- `CLOUDFLARE_API_TOKEN` — a Cloudflare API token permitted to deploy Workers.
- `CLOUDFLARE_ACCOUNT_ID` — the Cloudflare account ID that owns the Worker.

After adding both secrets, push a change to `worker.js` or `wrangler.toml`, or manually run
the **Deploy Akaky Worker** workflow from the Actions tab.

Do not put API tokens or account credentials in source files.

## API

- `GET /` returns API status.
- `POST /` accepts JSON: `{"message":"Привет","history":[]}`.

The RRS review pass uses the same configured model as generation. It is an inference-time
quality check, not model training; the reward value is request-local and does not update model weights.
