---
id: RS-2
title: Make vertical spacing around bullet lists in posts symmetrical
status: Done
assignee: []
created_date: '2026-12-30T04:41:26Z'
updated_date: '2026-12-30T04:51:57Z'
field_updated_at:
  status: '2026-12-30T04:51:57.436Z'
  content: '2026-12-30T04:51:57.436Z'
labels: []
dependencies: []
priority: low
type: enhancement
ordinal: 2000
workflow_history:
  - at: '2026-12-30T04:41:26Z'
    status: To Do
  - at: '2026-12-30T04:44:04Z'
    from: To Do
    status: In Progress
  - at: '2026-12-30T04:51:57Z'
    from: In Progress
    status: Done
    checked: {ac: [1, 2]}
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
In posts with bullet lists (e.g. my_strategy_with_clankers_2027), the gap above the list does not match the gap below it. The paragraph before a list gets a 1rem bottom margin from `.post-body p { margin-bottom: var(--space-4) }`, but there is no rule for `ul`/`ol` and paragraphs only carry a bottom margin, so the list sits flush against the following paragraph (only line-height leading). The result looks lopsided.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Gap above and below `ul`/`ol` inside `.post-body` are equal (1rem, matching paragraph-to-paragraph spacing)
- [x] #2 Change verified in local preview on a post containing a bullet list
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Add a single rule to css/style.css near the other post-content rules: `.post-body ul, .post-body ol { margin: var(--space-4) 0; }`. Margins collapse inside the block-level `.post-section`, so the gap above the list stays 1rem (max of the preceding p margin-bottom and the ul margin-top) and the gap below becomes 1rem, matching paragraph spacing. Then preview with `python -m http.server 8000 --bind 127.0.0.1` and eyeball the list in my_strategy_with_clankers_2027.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Added `.post-body ul, .post-body ol { margin: var(--space-4) 0; }` to css/style.css so lists get 1rem space above and below, matching paragraph spacing. Verified via headless Firefox render on the local preview: ink gaps above/below the list in my_strategy_with_clankers_2027 are now equal (~1rem + line leading).
<!-- SECTION:FINAL_SUMMARY:END -->
