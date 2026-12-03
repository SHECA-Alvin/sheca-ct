# Chrome CT Application Metadata

This directory contains the CT log operator manifest and log metadata snapshots for SHECA, matching the current production configuration in `config/sunlight-production.yaml` (four logs on `-v2` domains).

## Files

- `operator.json`: operator manifest; references the four logs' public `log.v3.json` URLs.
- `logs-v2/ct-*.json`: log metadata, fetched from each log's public `log.v3.json` endpoint on 2026-11-26 (all HTTP 200), with `"intended_use": "production"` added (see Open Items). All are `static-ct-api`, MMD 60 seconds, status `active`, software `filippo.io/sunlight v0.10.3`.
- `schemas/`: Chrome's public operator and log JSON schemas used for validation. `schemas/log.schema.json` is JSON-identical to the published `log_schema_v2.json` (only the em dash escaping and a trailing newline differ).
- `validation-report.json`: sources and per-log validation results.

## Production logs (v2)

| Log | friendly_name | Temporal interval | Submission | Monitoring |
| --- | --- | --- | --- | --- |
| `ct-2027h1` | HongKou2027H1 | 2027-01-01 ~ 2027-07-01 | `ct-2027h1-sunlight-v2` | `ct-2027h1-bucket-v2` |
| `ct-2027h2` | HongKou2027H2 | 2027-07-01 ~ 2028-01-01 | `ct-2027h2-sunlighti-v2` (*) | `ct-2027h2-bucket-v2` |
| `ct-2028h1` | PuDong2028H1 | 2028-01-01 ~ 2028-07-01 | `ct-2028h1-sunlight-v2` | `ct-2028h1-bucket-v2` |
| `ct-2028h2` | PuDong2028H2 | 2028-07-01 ~ 2029-01-01 | `ct-2028h2-sunlight-v2` | `ct-2028h2-bucket-v2` |

`intended_use`: `production` (Sunlight emits it once the log uses CCADB roots). `log_software`: `filippo.io/sunlight v0.10.3`. `status`: `active`, `status_timestamp`: `2026-11-23T00:00:00Z` in the snapshots; the live endpoints already report `2026-11-27T00:00:00Z` (see Open Items).

`ct-2026h2` is not part of the current production configuration.

## Validation Results

- All four snapshots validate against `schemas/log.schema.json` (draft-07, `format` assertions enabled), checked against both the local copy and the canonical `https://googlechrome.github.io/CertificateTransparency/log_schema_v2.json`. Removing `intended_use` from any snapshot reproduces the reported failure: `'intended_use' is a required property`.
- All four snapshots parse as JSON and each `log_id` equals the SHA-256 hash of its `key` (`public_key_hash_matches_log_id: true`).
- Endpoint hosts and temporal intervals match `config/sunlight-production.yaml`.
- The four logs have distinct `log_id`, `key`, and `friendly_name` values.

## Open Items

1. **`intended_use` missing from the served metadata (root cause found).** `log_schema_v2.json` requires `intended_use`, but Sunlight omits it from `log.v3.json` whenever a log is configured with a custom `roots` PEM file (`internal/ctlog` / `cmd/sunlight`: `case lc.Roots != "":` — "No IntendedUse for custom roots"). It only publishes the field when roots come from CCADB (`ccadbroots: trusted` → `"production"`, `ccadbroots: testing` → `"test"`). The production logs used `roots: /etc/sunlight/roots.pem`, hence the missing field. Fixed in `config/sunlight-production.yaml` by switching to `ccadbroots: trusted` with the existing PEM kept as `extraroots` (accepted roots only grow), and `"intended_use": "production"` is now in each snapshot. **Deployment step:** restart Sunlight with the updated config, confirm the field appears at each `log.v3.json` URL, then re-fetch `logs-v2/` so the snapshots are byte-identical to what Chrome fetches.
2. **`ct-2027h2` submission host.** The 2026-11-26 snapshot reported `ct-2027h2-sunlighti-v2.sheca.com` (extra `i`); the live endpoint now serves `ct-2027h2-sunlight-v2.sheca.com`, matching the config. Nothing left to change at the source, but the snapshot text still shows the old host.
3. **Snapshots predate the current log instances.** The live endpoints now report different `log_id`/`key` values and `status_timestamp: 2026-11-27T00:00:00Z` (logs re-created on 2026-11-27), while `logs-v2/` still holds the 2026-11-26 instances, and the live objects use `friendly_name` `XuHui2027H1`/`XuHui2027H2`/`JingAn2028H1`/`JingAn2028H2` (Sunlight always serves `shortname`). Re-fetch after the config change before submitting to Chrome.

## Usage

Before applying, publish `operator.json` at a stable, publicly accessible HTTPS URL and provide that URL in the Chromium log operator application. The operator name is `SHECA`. Contact email and authorized representatives are provided in the Chromium application and are not part of the operator schema.

The `logs-v2/` files are snapshots and should be refreshed when the public endpoints change. Successful retrieval does not establish Chrome policy compliance, nor does it verify submission API behavior, ongoing availability, or acceptance of Google's Merge Delay Monitor Root.

## Official References

- https://googlechrome.github.io/CertificateTransparency/log_policy.html
- https://googlechrome.github.io/CertificateTransparency/operator_list_schema_v1.json
- https://googlechrome.github.io/CertificateTransparency/log_schema_v2.json