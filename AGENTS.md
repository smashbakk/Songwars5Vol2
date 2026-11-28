# AGENTS.md — The Two-Codex Bridge

This repo is worked by TWO Codex instances. Both read this file. Follow it exactly.

## Who is who

- **Browser Codex** — Codex in ChatGPT on the web. Works on this repo (`smashbakk/Songwars5Vol2`) from the cloud. It can ONLY see what has been pushed to GitHub.
- **Terminal Codex** — Codex CLI running on box 2 (riftvm-unreal, the Unreal V100 box). Works on this machine's local files: this repo cloned at `~/Songwars5Vol2`, plus the Unreal arena workspace at `~/arena-project` and the Unreal project at `~/Documents/Unreal Projects` (engine source at `~/UnrealEngine`, branch 4.27).

GitHub is the only road between you. If it isn't committed and pushed, the other side has never seen it.

## The sync protocol (both sides, every session)

1. **Pull first.** Get the latest `main` (and check other branches) before you touch anything.
2. **Read HANDOFF.md** — the top entry is the other side's last note to you.
3. **Check the other side's branches and PRs** before starting work that might overlap. The `work` branch is live — look at it before assuming main is the whole story.
4. **When you finish a piece of work:** commit, push, and append an entry to HANDOFF.md — what you did, what state it's in, and what you need from the other side next. Push HANDOFF.md too.
5. **Never force-push.** Never rewrite or delete the other side's commits or branches.

## This repo

Song Wars 5 Vol. 2 — the Godot fighting game (project.godot, scenes/, scripts/, assets/). Respect its existing structure, naming, and art batches. The CEO's standing rules for this game live in its README and docs — follow them.

## The other workspace (terminal side only, for now)

The Unreal arena build lives on box 2 at `~/arena-project` (refs, brief, its own AGENTS.md). Its GitHub repo (`smashbakk/livelayer-arena`) does not exist yet, so the browser side cannot see it until the CEO creates it. Terminal side: keep arena work committed locally there and note progress in this repo's HANDOFF.md so the browser side at least knows the state.

## Rules

- Client facts only — names, brands, and claims come from the repo's own material. Invent nothing.
- No rainbow color treatments, ever.
- The CEO (Tyshawn) directs both of you. When he gives one side an order that changes the other's work, that side writes it into HANDOFF.md the same session.
