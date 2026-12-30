---
id: RS-3
title: Make box expose display and clipboard env for pi
status: Done
assignee: []
created_date: '2026-12-30T04:54:37Z'
updated_date: '2026-12-30T05:12:28Z'
field_updated_at:
  status: '2026-12-30T04:56:42.047Z'
  content: '2026-12-30T05:12:28.241Z'
labels: []
dependencies: []
ordinal: 1000
workflow_history:
  - at: '2026-12-30T04:54:37Z'
    status: To Do
  - at: '2026-12-30T04:55:55Z'
    from: To Do
    status: In Progress
  - at: '2026-12-30T04:56:42Z'
    from: In Progress
    status: Done
    checked: {ac: [1, 2, 3]}
  - at: '2026-12-30T05:12:28Z'
    checked: {ac: [4]}
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
pi running inside the bwrap sandbox (scripts/box) could not reach the Wayland clipboard tools (wl-paste), so image pasting failed. Give the box the clipboard without giving it the rest of /run/user/UID, because the desktop bus in there lets a command run outside the box.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 pi inside box can access wl-paste/xclip via the forwarded display and clipboard env vars
- [x] #2 scripts/box still starts pi with the existing mounts and network sharing
- [x] #3 Change is reviewed and committed once the user confirms
- [x] #4 A command inside the box cannot start programs outside it
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
In scripts/box, bind only the Wayland socket (/run/user/UID/WAYLAND_DISPLAY), stop unsetting WAYLAND_DISPLAY and keep DISPLAY unset. Check that wl-paste works inside the box and that systemd-run --user does not.
<!-- SECTION:PLAN:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
scripts/box now shares only the Wayland socket, so pi can reach wl-paste. The rest of /run/user stays hidden, including the desktop bus, and systemd-run --user fails inside the box. Anything in the box can read the clipboard.
<!-- SECTION:FINAL_SUMMARY:END -->
