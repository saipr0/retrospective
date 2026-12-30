---
title: "My Strategy with Clankers 2027"
description: "A natural flow to work with AI as an engineer - defining tasks together, understanding trade-offs, and building mindfully brick by brick using terminals, sandboxed agents, and markdown-native task tracking."
publishDate: "2027 • 01"
tags: ["Thoughts", "Agents"]
---


By Clankers I mean Claude Code, Local AI, or in general working with AI in development.

This very blog post you're reading was written using the flow I'm about to describe. It was added in [commit 9da1955](https://github.com/saipr0/retrospective/commit/9da1955), which also contains the backlog task it was built with. The flow setup (sandboxed scripts and task tracking) lives in earlier commits [3118be7](https://github.com/saipr0/retrospective/commit/3118be7) and [fe5d2a1](https://github.com/saipr0/retrospective/commit/fe5d2a1).

## The Idea

So there are people who vibe code, which I think means people who don't know anything about the code and never look at it. This is not for them.

I want to define a natural way or a flow to work with AI as an Engineer/Developer. What I expect from AI as a tool is that it's a probability model which can ingest a lot of data at once for me. I think of a developer as a person who constantly looks for various ways to build things and understands the ups and downs, or better term is trade-offs, to make a decision. That constant looking up is sometimes tedious as it involves going through many websites.

This Flow expects you as a developer to define a task together with AI: understand the concepts required, the trade-offs, legitimate sources or docs to read, ways to test it, and call the task as done.

So you are building things mindfully, brick by brick. That's what I'd call a "carefully engineered" product is.

## Ingredients

- Neovim: My preferred IDE
- Pi with Local AI
- Backlog.md for task management with AI

## The Flow

I love terminals. I love staying there. It gives me the most power and control that the traditional GUIs hide. So my flow would also be mostly trying to stay in terminal. But understanding the flow might help you extend it to your preferences as well.

First I create a project folder say "Retro" and this folder consists of the code of the project but few specific folders that are going to help you in the flow and those are:

- scripts
- home (added to .gitignore)
- .backlog (this is created by Backlog.md itself)


How I run Claude Code or Pi or any harness of your choice is using Bubblewrap (https://github.com/containers/bubblewrap). The idea came from the creator behind Pi. Basically he said we usually let our agents run permissionless; even if Claude asks us, we 90 percent do not see what it asks and just accept it. So then rather we should control the freedom we give it.

So the first file in scripts is called the box which looks like this:

```bash
#!/bin/bash
box=(
  --ro-bind / /
  --dev /dev
  --proc /proc
  --tmpfs /run
  --tmpfs /tmp
  --bind home ~
  --bind . $PWD
  --bind-try ~/.agents ~/.agents
  --bind-try ~/.pi ~/.pi
  --bind-try ~/.config/opencode ~/.config/opencode
  --unsetenv DISPLAY
  --unsetenv WAYLAND_DISPLAY
  --unshare-all
  --share-net
)
bwrap ${box[@]} "$@"
```

This script creates a sandboxed environment using Bubblewrap. It mounts your filesystem read-only, provides a minimal /dev and /proc, uses tmpfs for temporary directories, and binds your project directory and home folder (with selective access to agent configs). The `--unshare-all` isolates namespaces except for network sharing. This way, your AI agent can work within your project structure (especially the `home` folder which simulates a home directory) without full system access.


## Backlog.md

[Backlog.md](https://github.com/MrLesk/Backlog.md)
So this is like a way for you and the AI to keep track of the tasks and the decisions you make. It's basically your personal Jira Board. You can track status, plan, how much is done, subtasks, and a lot more, but the good thing is it's all Markdown files. So it can be git-tracked as well in the same place as your projects, so you can track your concepts and learnings too, pinned to the task or code you used them. Its got a TUI and a browser interface as well.

For longer generalised learnings that I'd like to store, I use Obsidian which is kept separate.

## Quote

> Don't just use AI to write code faster. Use it to think clearer.

\- Chris Lattner


























