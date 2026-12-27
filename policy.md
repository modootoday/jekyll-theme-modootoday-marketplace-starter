---
title: Listing policy
description: What Example Market accepts, what it removes, how versions and archive digests are governed, and how a publisher can ask for a review.
summary: Example Market lists open-source plugins and skills with verified SHA-256 digests, transparent privacy behavior, and a two-week independent appeal process.
sources:
  - {title: Submit a listing, url: /submit/}
  - {title: Publishing guide, url: /publishing/}
  - {title: Catalog reference, url: /catalog/}
layout: legal
effective: 2026-12-01
updated: 2026-12-27
version: "1.1"
---
This policy describes which plugins and skills Example Market accepts, how archives and versions are maintained, and how decisions can be appealed.

## What we accept

- Software released under an OSI-approved open-source license, with its source available in a public repository.
- A listing whose summary explains what the plugin or skill does in one clear sentence without hype or superlatives.
- Deterministic packaged archives published with matching SHA-256 checksums in `SHA256SUMS` and `agent-marketplace.lock.json`.
- Documentation describing permissions, inputs, outputs, and any external network endpoints the tool contacts.

## Security and integrity

- Every plugin and skill archive is pinned by version and SHA-256 digest before publication; silently overwriting an already published version is not permitted.
- Listings may not bundle obfuscated code, unannounced telemetry, or hidden credential prompts.
- Vulnerability reports for Example Market itself or listed archives follow the contact and policy links in `/.well-known/security.txt`.

## What we remove

- Software that collects reader or author data without clear, opt-in consent.
- Listings that impersonate another publisher, reuse a trademark without permission, or duplicate an existing listing without substantive changes.
- Broken archives whose checksums fail `modootoday-marketplace . --check` after repeated maintainer outreach.

## Updates and deprecation

- Publishers release bug fixes, compatibility updates, and security patches by bumping the semantic version and rebuilding the catalog.
- Unmaintained listings remain readable with a deprecation notice when possible, and are removed cleanly if they pose a security risk.

## Reviews and appeals

A publisher may request a second review of any moderation or listing decision by replying directly on the pull request or opening an appeal issue. A different reviewer evaluates the record and responds within two weeks.
