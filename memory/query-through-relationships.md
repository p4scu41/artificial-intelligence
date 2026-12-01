---
name: query-through-relationships
description: Query a related model through its Eloquent relationship, not by its foreign key; apply when writing code and when reviewing PRs
metadata:
  type: feedback
---

Query a related record through the model's relationship, not through the related model's static query and a foreign key.

```php
// Preferred
$placeId = $group->listing()->withTrashed()->value('place_id');
$listingId = $job->listing()->withTrashed()->value('id');

// Avoid
$placeId = Listing::withTrashed()->whereKey($group->listing_id)->value('place_id');
$listingId = Listing::withTrashed()->where('job_id', $job->getKey())->value('id');
```

**Why:** A reviewer (therobfonz) raised this on PR #12469 (ASALM-1349), and the user adopted it as a standard on 2026-11-23.

**How to apply:**
- In code I write: when the relation exists (`belongsTo`, `hasOne`, `hasMany`), chain from it, keeping scopes such as `withTrashed()`.
- In PR reviews: the `pr-review` skill (`~/.claude/skills/pr-review/SKILL.md`) now carries this check, so follow the skill.
- Use the static query only when no relation exists, or when the relation adds constraints the query must not have.
