---
title: Submit a listing
description: How to send a plugin or a skill to Example Market, the categories it can go in and the fields a record needs, each list with a filter.
summary: Every Example Market listing ships as a single source folder under _marketplace/ plus a pull request verified by modootoday-marketplace --check.
sources:
  - {title: Publishing guide, url: /publishing/}
  - {title: Listing policy, url: /policy/}
  - {title: Catalog reference, url: /catalog/}
sections: [steps, {name: categories, filter: true}, {name: fields, filter: {facet: 2}}, {c: cta, name: send}]
---
# Submit a listing

Anyone can list a plugin or a skill on Example Market. A listing is one self-contained folder under `_marketplace/`, one rebuilt catalog, and one pull request reviewed against the [listing policy](/policy/).

## Steps

1. Prepare a public repository with an open-source license, a concise `README.md`, and a semantic version tag (`MAJOR.MINOR.PATCH`).
2. Add the plugin or skill manifest under `_marketplace/` following the directory structure in the [publishing guide](/publishing/).
3. Run `modootoday-marketplace . --write` to package deterministic zip archives, refresh `SHA256SUMS`, update `agent-marketplace.lock.json`, and regenerate `_data/agent_marketplace.json`.
4. Verify the generated artifacts with `modootoday-marketplace . --check` and confirm the listing pages pass `modootoday-check`.
5. Open a pull request describing what the plugin or skill does and which category fits best. A reviewer checks it against the [listing policy](/policy/) within seven days.

## Categories

Type a word to find the category that fits your plugin or skill.

- **Reading**: helps a reader find, follow, or skim a long page
- **Publishing**: dates, changelogs, release notes, and build metadata
- **Sharing**: feeds, newsletters, social previews, and outbound links
- **Maintenance**: broken links, redirects, and recurring repository upkeep
- **Accessibility**: text alternatives, contrast checks, and heading structure
- **Writing**: sentence length, plain words, and editorial tone

## Fields

Pick whether a field is required, or type its name to filter the table. See the [catalog reference](/catalog/) for how these fields map into JSON entry points.

| Field | Required | Example |
|---|---|---|
| `slug` | yes | `lantern` |
| `name` | yes | Lantern |
| `summary` | yes | Highlights the section a reader came to from search. |
| `category` | yes | Reading |
| `publisher` | yes | Example Works |
| `version` | plugins only | `2.1.0` |
| `license` | yes | `MIT` |
| `tags` | no | `[search, navigation]` |

## Ready to send it?

Read the full [publishing guide](/publishing/) to check archive layout and digest verification, then open one pull request with your listing.

[Open a pull request](https://example.com/market/pulls/new)
