---
title: Catalog reference
description: Reference for Example Market machine-readable JSON catalogs, agent skill indexes, checksum manifests, feeds, and discovery files.
summary: Example Market exposes Static Agent Marketplace 0.1.0-draft catalogs, Claude plugin marketplace metadata, an agent-skills index, AI catalog metadata, and SHA-256 checksums from static files.
sources:
  - {title: Publishing guide, url: /publishing/}
  - {title: Submit a listing, url: /submit/}
  - {title: Listing policy, url: /policy/}
---
# Catalog reference

Every plugin and skill listed on Example Market is published both as human-readable HTML pages and as deterministic static machine-readable files that clients and agents can verify offline.

## Discovery endpoints

| Path | Format | Purpose |
|---|---|---|
| `/.agent-marketplace/catalog.json` | JSON | Static Agent Marketplace `0.1.0-draft` catalog with versions, archive URLs, and digests |
| `/.agent-marketplace/SHA256SUMS` | text | SHA-256 checksum manifest covering packaged plugin and skill archives |
| `/.claude-plugin/marketplace.json` | JSON | Claude Code plugin marketplace manifest referencing archive sources |
| `/.well-known/agent-skills/index.json` | JSON | Agent Skills discovery index owned by the marketplace generator |
| `/.well-known/ai-catalog.json` | JSON | Unified catalog linking plugin archives, skill archives, and the marketplace catalog |
| `/api/catalog.json` | JSON | Public mirror of the marketplace catalog for API consumers |
| `/feed.json` | JSON Feed 1.1 | Structured feed endpoint for clients subscribing to site updates |
| `/llms.txt` | text | Compact site index for language models and retrieval tools |
| `/llms-full.txt` | text | Expanded plain-text site corpus |
| `/sitemap.xml` | XML | Canonical URL sitemap for search engines |

## Verification workflow

Clients downloading an archive from `/.agent-marketplace/dist/` or `/.well-known/agent-skills/` should verify its digest against `/.agent-marketplace/SHA256SUMS` before extracting or running its contents:

```sh
curl -fsSL https://example.com/.agent-marketplace/SHA256SUMS -o SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

Replace `https://example.com` with your deployed custom-domain origin after updating `site_url` in `_config.yml`.

## Security and crawler metadata

- `/.well-known/security.txt` declares the vulnerability contact endpoint, policy link, preferred language, and expiry date following RFC 9116.
- `/.well-known/tdmrep.json` declares W3C Text and Data Mining reservation metadata for the site root.
- `/robots.txt` declares `Content-Signal` directives (`ai-train=no, search=yes, ai-input=yes`) and points crawlers to `/sitemap.xml`.

To publish a new entry into these catalogs, follow the [publishing guide](/publishing/) and [submit a listing](/submit/).
