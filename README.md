# mxio-tools

Public tools, API examples, and community feedback for [mxio.io](https://mxio.io) — the email DNS toolbox.

## What is mxio?

mxio.io is a platform for email administrators offering free DNS tools and email authentication services:

- **MX Lookup** — check mail exchange records
- **SPF Checker** — validate SPF records and count DNS lookups
- **DKIM Checker** — verify DKIM keys and signatures
- **DMARC Checker** — analyze DMARC policies and alignment
- **Blacklist Check** — scan IPs against DNS blocklists
- **Header Analyzer** — inspect email headers with hop-by-hop geolocation
- **DNS Lookups** — A, AAAA, TXT, CNAME, PTR, NS record queries
- **Ping & Traceroute** — network diagnostics
- **GeoIP Lookup** — IP geolocation and ASN information
- **Delegation Health** — NS delegation and SOA consistency checks
- **Domain Health Reports** — combined analysis with shareable URLs

All tools are free at [mxio.io/tools](https://mxio.io/tools).

## API Usage

The tools API is publicly accessible. All endpoints accept a domain (or IP) parameter and return structured JSON.

### Examples

```bash
# SPF check
curl -s "https://api.mxio.io/v1/spf?domain=example.com" | jq .

# MX lookup
curl -s "https://api.mxio.io/v1/mx?domain=example.com" | jq .

# DKIM check (with selector)
curl -s "https://api.mxio.io/v1/dkim?domain=example.com&selector=google" | jq .

# DMARC check
curl -s "https://api.mxio.io/v1/dmarc?domain=example.com" | jq .

# Blacklist check (by IP)
curl -s "https://api.mxio.io/v1/blacklist?ip=93.184.216.34" | jq .

# DNS lookup
curl -s "https://api.mxio.io/v1/dns/a?domain=example.com" | jq .

# Domain health report
curl -s "https://api.mxio.io/v1/report?domain=example.com" | jq .
```

### Rate Limits

The public API is rate-limited to **10 requests per minute** per IP address. If you need higher limits, check out [mxio.io/pricing](https://mxio.io/pricing).

### Response Format

All tool endpoints return a consistent structure:

```json
{
  "tool": "spf",
  "domain": "example.com",
  "query_time_ms": 45,
  "status": "pass",
  "score": 85,
  "data": { },
  "errors": [],
  "warnings": [{ "code": "SPF_SOFTFAIL", "message": "..." }],
  "info": []
}
```

## Feedback & Issues

Found a bug? Have a feature request? We'd love to hear from you:

- [File an issue](https://github.com/mxio-io/mxio-tools/issues/new/choose)
- Email: [feedback@mxio.io](mailto:feedback@mxio.io)

## Coming Soon

- Language-specific API client examples (Python, Node.js, Go)
- mxio CLI tool
- Open-source DNS/email auth libraries
- GitHub Actions for CI/CD email health checks

## License

Example code in this repository is [MIT licensed](./LICENSE). The mxio.io platform itself is proprietary.
