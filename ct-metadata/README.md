# Chrome CT Application Metadata

This directory contains the CT log operator manifest and log metadata snapshots for SHECA, matching the current production configuration in `config/sunlight-production.yaml` (four logs on `-v2` domains).

## Files

- `operator-v2.json`: operator manifest; references the four logs' public `log.v3.json` URLs.
- `logs-v2/ct-*.json`: log metadata, fetched verbatim from each log's public `log.v3.json` endpoint on 2026-11-26 (all HTTP 200). All are `static-ct-api`, MMD 60 seconds, status `active`, software `filippo.io/sunlight v0.10.3`.
- `schemas/`: Chrome's public operator and log JSON schemas used for validation.
- `validation-report.json`: sources and per-log validation results.

## Production logs (v2)

| Log | friendly_name | Temporal interval | Submission | Monitoring |
| --- | --- | --- | --- | --- |
| `ct-2027h1` | HongKou2027H1 | 2027-01-01 ~ 2027-07-01 | `ct-2027h1-sunlight-v2` | `ct-2027h1-bucket-v2` |
| `ct-2027h2` | HongKou2027H2 | 2027-07-01 ~ 2028-01-01 | `ct-2027h2-sunlighti-v2` (*) | `ct-2027h2-bucket-v2` |
| `ct-2028h1` | PuDong2028H1 | 2028-01-01 ~ 2028-07-01 | `ct-2028h1-sunlight-v2` | `ct-2028h1-bucket-v2` |
| `ct-2028h2` | PuDong2028H2 | 2028-07-01 ~ 2029-01-01 | `ct-2028h2-sunlight-v2` | `ct-2028h2-bucket-v2` |

`log_software`: `filippo.io/sunlight v0.10.3`. `status`: `active`, `status_timestamp`: `2026-11-23T00:00:00Z`.

`ct-2026h2` is not part of the current production configuration.

## Validation Results

- All four snapshots parse as JSON and each `log_id` equals the SHA-256 hash of its `key` (`public_key_hash_matches_log_id: true`).
- Endpoint hosts and temporal intervals match `config/sunlight-production.yaml`.
- The four logs have distinct `log_id`, `key`, and `friendly_name` values.

## Open Items

1. **`intended_use` is absent from the served metadata.** `log_schema_v2.json` lists `intended_use` as required, but the live `log.v3.json` responses do not include it. If Chrome requires it, `"intended_use": "production"` must be added per log before submission (an operator decision, not inferred here).
2. **`ct-2027h2` submission host mismatch.** The served metadata reports `ct-2027h2-sunlighti-v2.sheca.com` (note the extra `i`), while `config/sunlight-production.yaml` specifies `ct-2027h2-sunlight-v2.sheca.com`. Verify and fix at the source.

## Usage

Before applying, publish `operator-v2.json` at a stable, publicly accessible HTTPS URL and provide that URL in the Chromium log operator application. The operator name is `SHECA`. Contact email and authorized representatives are provided in the Chromium application and are not part of the operator schema.

The `logs-v2/` files are snapshots and should be refreshed when the public endpoints change. Successful retrieval does not establish Chrome policy compliance, nor does it verify submission API behavior, ongoing availability, or acceptance of Google's Merge Delay Monitor Root.

## Official References

- https://googlechrome.github.io/CertificateTransparency/log_policy.html
- https://googlechrome.github.io/CertificateTransparency/operator_list_schema_v1.json
- https://googlechrome.github.io/CertificateTransparency/log_schema_v2.json