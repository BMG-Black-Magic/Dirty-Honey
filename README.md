# Dirty-Honey


A Cloudflare Worker that pretends to be a badly secured server. Scanners and bots hit paths like `.env`, `.git/config`, `wp-login.php`, cloud metadata endpoints, Vault, Jenkins, etc. Instead of a 404, they get a convincing fake response.

## What it does

- Fakes a bunch of common targets: WordPress, phpinfo, `.git` internals, AWS/GCP/Azure metadata, Kubernetes, Vault, Consul, Jenkins, Nacos, Solr, Elasticsearch, Docker registry, a fake MCP server, and agent config files like `CLAUDE.md` and `.cursor/rules` for anyone scraping those specifically.
- Fake creds are generated per visitor (seeded off IP), so the same scanner gets the same fake secrets each time, but everyone gets different ones. If a fake credential shows up being used somewhere else, that's logged as a reuse hit, basically a confirmed attacker.
- Repeat/aggressive visitors get tarpitted, responses trickle out byte by byte instead of returning instantly.
- Everything logs to D1. There's a query endpoint (`/_emdpoint/report`) and a Discord slash command to dig through hits, floods, IPs, ASNs, etc.
- Discord Intergration.
- Also handles bait inbound email and fakes a DNS-over-HTTPS endpoint.
- Can run across multiple zones 

## Setup

Needs a D1 binding (`DB`). Config comes from env vars: zone name, Discord webhook(s), optional static canary tokens to seed into fake files, and some rate limit/tarpit knobs. Point your domain's catch-all route at it. A real status page domain can pass through untouched via `STATUS_HOST`.

## Why

Scanners hit everything constantly. This wastes their time and tells you exactly who's probing and for what.
