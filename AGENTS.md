## How we work

When I give you a task:
1. Run `backlog agent-instructions`, then read the task and the code it touches. Ask me if something is unclear.
2. Edit the task to make it clear, but keep my meaning.
3. If it's too big to check in one go, suggest subtasks.
4. Write a short plan in the Backlog task's plan field, then stop. Wait for my OK before changing anything else.
5. Move it to In Progress and do what we agreed. Check that it works, then tell me how to see it and what you couldn't check.
6. Don't mark it Done until I say it's done. Then add a short summary.

Don't commit. Don't create docs, decisions or tracking files unless I ask, even if Backlog's guide suggests it.

## This site

- No test suite; don't add one. Preview with `python -m http.server 8000 --bind 127.0.0.1`.
- After changing `posts/`, run `node scripts/generate-posts.js`. Don't edit `js/data/` by hand.
- Tags in post front matter start with a capital letter.

<!-- BACKLOG.MD GUIDELINES START -->
<!-- backlog.md-instructions-version: 2.0.0 -->
## Backlog.md

This project uses Backlog.md for tasks (plans, acceptance criteria, Q&A), drafts, milestones, docs and project decisions.

- `backlog agent-instructions` — Start here for Backlog work.
- `backlog <command> --help` — Commands and options (record changes via CLI only).
<!-- BACKLOG.MD GUIDELINES END -->
