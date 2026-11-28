# History Go – R2 distribution

## Architecture

`Paradispartiet/History-Go` remains the production app. `HistoryGo/History-Go-Storage` is the byte-preserving media archive. Cloudflare R2 is a separate delivery layer, not the canonical source. No source deletion or app cutover is authorized by the pilot.

## Account setup (owner action)

1. Enable R2 if required; review billing and account-wide free quota. Create `history-go-media`, Standard, Western Europe if available; keep public access disabled.
2. Create an R2 S3 API credential with Object Read & Write restricted to this bucket. In repository Settings > Secrets and variables > Actions, set `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` and `R2_ENDPOINT` (the S3 endpoint shown by Cloudflare). Never commit or paste credentials into chat.
3. In Actions > R2 Finn Fauna pilot > Run workflow, select main and enable upload. The default is verification only. Existing different objects fail closed; no delete or overwrite operation is used. Review the run and require all 66 remote readbacks to match SHA-256 and byte size.

## Distribution gate

After private pilot succeeds, connect a custom domain controlled by the owner, preferably `media.historygo.app` if available and its zone is managed by Cloudflare. The `r2.dev` development address is not production CDN. Do not publish archives, unapproved candidates, backup files, placeholders, private material or metadata indiscriminately. Verify that every object in the publicly exposed bucket is approved for public delivery before enabling its domain. Only approved Fauna images are in scope for the pilot.

Test HTTPS, content type, byte integrity, cache behavior, and actual app rendering (mobile/desktop and service-worker cache). For versioned URLs use long cache lifetimes only when content is immutable; mutable URLs require revalidation/purge. Verify browser CORS only where required (fetch/canvas). Use a central media resolver and a local fallback; do not remove existing copies until production and rollback are verified and separately approved.

## Status

2026-11-28: workflow `r2-fauna-pilot.yml` local verification successful (run 46144078314); upload step skipped. Bucket, credentials, remote copy, domain and production integration unverified. No app changes.

References: https://developers.cloudflare.com/r2/api/s3/conditional-operations/ and https://developers.cloudflare.com/r2/buckets/public-buckets/
