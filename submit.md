---
title: Submit a listing
description: How to send a plugin or a skill to Example Market, the categories it can go in and the fields a record needs, each list with a filter.
sections: [steps, {name: categories, filter: true}, {name: fields, filter: {facet: 2}}, {c: cta, name: send}]
---
# Submit a listing

Anyone can list a plugin or a skill. A listing is one record and one pull request.

## Steps

1. Put the plugin or skill in a public repository with a license and a README.
2. Add a plugin or skill under `_marketplace/` and rebuild `_data/agent_marketplace.json` with `modootoday-marketplace . --write`.
3. Open a pull request. A reviewer reads it against the [listing policy](/policy/) within a week.

## Categories

Type a word to find the category that fits.

- **Reading**: helps a reader find and follow a page
- **Publishing**: dates, changelogs and release notes
- **Sharing**: feeds, newsletters and links out
- **Maintenance**: broken links and other upkeep
- **Accessibility**: text alternatives, contrast and structure
- **Writing**: style, length and plain words

## Fields

Pick whether a field is required, or type its name.

| Field | Required | Example |
|---|---|---|
| `slug` | yes | `lantern` |
| `name` | yes | Lantern |
| `summary` | yes | one sentence |
| `category` | yes | Reading |
| `publisher` | yes | Example Works |
| `version` | plugins only | 2.1.0 |
| `tags` | no | `[search, navigation]` |

## Ready to send it?

One record and one pull request is all it takes.

[Open a pull request](https://example.com/market/pulls/new)
