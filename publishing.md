---
title: Publishing guide
description: Step-by-step onboarding for publishers packaging plugins and skills for Static Agent Marketplace with deterministic archives and SHA-256 verification.
summary: Publishers place plugin and skill sources under _marketplace/, rebuild archives and JSON catalogs with modootoday-marketplace --write, and verify integrity with --check before opening a pull request.
sources:
  - {title: Submit a listing, url: /submit/}
  - {title: Listing policy, url: /policy/}
  - {title: Catalog reference, url: /catalog/}
---
# Publishing guide

This guide walks publishers from a source repository to a verified listing on Example Market. Every archive, catalog entry, and detail page is generated deterministically from the `_marketplace/` folder.

## Repository layout

Place new entries under `_marketplace/` matching the existing plugin or skill structure:

- `_marketplace/.claude-plugin/marketplace.json` — index of published plugins and marketplace metadata.
- `_marketplace/plugins/<slug>/.claude-plugin/plugin.json` — plugin manifest with name, version, description, author, license, and tags.
- `_marketplace/plugins/<slug>/README.md` — concise usage instructions included inside the packaged archive.
- `_marketplace/plugins/<slug>/skills/<skill>/SKILL.md` — optional skill bundled inside a plugin.

Keep filenames lowercase with hyphens (`kebab-case`) and avoid committing build output, editor caches, or temporary files inside a plugin folder.

## Building and verifying artifacts

After adding or updating a plugin or skill under `_marketplace/`, regenerate the marketplace artifacts from the site root:

```sh
bundle exec modootoday-marketplace . --write
bundle exec modootoday-stubs . --twins --records --write
bundle exec modootoday-marketplace . --check
```

The `--write` command performs these steps deterministically:

1. Packages versioned zip archives into `.agent-marketplace/dist/plugins/` and `.agent-marketplace/dist/skills/`.
2. Computes SHA-256 digests and writes `.agent-marketplace/SHA256SUMS` and `agent-marketplace.lock.json`.
3. Updates `.agent-marketplace/catalog.json`, `.claude-plugin/marketplace.json`, `.well-known/agent-skills/index.json`, `.well-known/ai-catalog.json`, `/api/catalog.json`, and `_data/agent_marketplace.json`.

## Pre-flight checklist

Before opening a pull request, confirm every item below:

- The listing uses a valid semantic version (`MAJOR.MINOR.PATCH`) and does not overwrite an already published archive version.
- `description` states clearly what the plugin or skill does in one sentence.
- The license identifier matches the `LICENSE` file in the upstream repository.
- `modootoday-marketplace . --check` exits with status `0` and reports zero drift across archives, checksums, and manifests.
- All links in `README.md` and `SKILL.md` use `https://` and resolve cleanly.

## Versioning and immutability

Once a version is published to Example Market, its archive bytes and SHA-256 digest are treated as immutable. Ship fixes or documentation changes in a new patch version rather than mutating an existing zip file. See the [listing policy](/policy/) for deprecation and appeal rules.
