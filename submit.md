---
title: Submit a listing
description: How to send a plugin or a skill to Example Market, what a listing needs, and how long a review takes before it appears.
---
# Submit a listing

1. Put the plugin or skill in a public repository with a license and a README.
2. Add a record to `_data/plugins.json` or `_data/skills.json` with its name, summary, category, publisher and tags.
3. Open a pull request. A reviewer reads it against the [listing policy](/policy/) within a week.

## What a record holds

| Field | Required | Example |
|---|---|---|
| `slug` | yes | `lantern` |
| `name` | yes | Lantern |
| `summary` | yes | one sentence |
| `category` | yes | Reading |
| `publisher` | yes | Example Works |
| `version` | plugins only | 2.1.0 |
| `tags` | no | `[search, navigation]` |
