# seckid/logs — public honeypot aggregates

Artifacts written hourly by threatapp-01 (`generate_and_upload_stats.py`):

| Path | Contents |
|------|----------|
| `stats/stats.json` | Totals, CVE attempts, top credentials/UAs/paths, `brute_force` campaigns, slim `bad_asns` |
| `stats/bad_asns.json` | Scored ASN list from honeypot activity (credential/CVE density, multi-pot) |
| `reports/briefing.json` | 7-day actionable briefing: CVE volume, hostile ASNs, and a narrative that only restates those counts. No passwords. |
| `lists/bad_asns.txt` | One bad ASN per line |
| `lists/bad_ips.txt` | Public IPs with credential or CVE activity. No passwords. |
| `misp/` | Daily CVE MISP events (separate job) |

## `brute_force` (inside `stats.json`)

- `summary` — attempt counts, unique IPs/pairs, success/fail where known
- `top_source_ips` — per-IP spray volume, distinct passwords/usernames, honeypots
- `campaigns` — IPs meeting thresholds (`BRUTE_MIN_ATTEMPTS` / `BRUTE_MIN_PASSWORDS`)
- `top_pairs` — username/password pairs with source honeypots

Lab / redacted IPs (`LOGS_REDACT_IPS`, RFC1918) are omitted.

## `bad_asns.json`

```json
{
  "generated_at": "...",
  "period_days": 90,
  "asns": [
    {
      "asn": "AS…",
      "name": "",
      "country": "",
      "score": 0.0,
      "event_count": 0,
      "ip_count": 0,
      "credential_events": 0,
      "cve_events": 0,
      "honeypots": [],
      "ai_threat_level": null,
      "reasons": []
    }
  ]
}
```

Research/CDN/cloud ASNs are excluded unless credential or CVE density is elevated.
