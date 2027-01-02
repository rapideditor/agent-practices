# Decisions

## Sync metadata lives only in the manifests

Versions and per-file instructions live in [`templates/.sync.manifest.md`](../templates/.sync.manifest.md), never in the template files themselves. Downstream projects keep their own `.sync.manifest.md` at the repo root, which records what `/sync` last wrote. A missing row means version 0, and `/sync` updates a file only when the canonical version is strictly higher.

Consequence: anything that must happen on *every* run, not just when a file's version changes, has to live in the sync skill itself. The license year check was the first case. It used to live only in the `LICENSE.md` per-file rule, so it never ran again once a project had that version. It now runs in Phase 3 of the sync skill (v4, Nov 2026).

## `/sync` runs in three phases

This avoids the "rewrite my own instructions mid-run" problem.

1. **Bootstrap.** Update the sync skill and `AGENTS.md` if their canonical versions are higher. If the sync skill changed, stop and ask the user to re-run, because the skill in memory is now stale.
2. **Full sync.** For each file in the source manifest: check versions, fetch, substitute project-specific values, merge or copy the file, update the local manifest row.
3. **Hygiene.** Check `package.json` `license` and `repository`, check the license year (every run), and flag orphaned files.

The critical safety rules (merge with file-editing tools, preserve comments) are written into the sync skill itself, so a fresh repo with an empty `AGENTS.md` still syncs safely. They're stricter than `AGENTS.md`, which allows a script for a mechanical change across many files (v8, Dec 2026), because a merge needs judgment. The one mechanical case is a file with nothing to merge, such as most skills. Since v6 (Dec 2026), the agent copies those exactly, which is safer than retyping them.

Bumping the sync skill makes every downstream project's next `/sync` stop after Phase 1. So migration steps go in per-file instructions where possible (e.g. moving `SCRATCHPAD.md` lives under `knowledge/README.md`), not in the sync skill.

## What's shared and what stays in the project

| Shared (goes in `templates/`) | Project-specific (stays local) |
|---|---|
| Generic workflow steps | Project name, repo URL, license |
| Tool invocation patterns | Language/runtime specifics |
| Commit message format | Release tooling (npm vs. cargo vs. etc.) |
| Skill structure and conventions | Layer names, file paths |

## Synced files are starting points (Nov 2026)

Downstream copies are expected to drift. The local manifest's Notes column records deliberate differences, so `/sync` keeps them instead of flagging them again on every version bump. ([#6](https://github.com/rapideditor/agent-practices/pull/6))

## Shared playbooks and lessons are fetched, not synced (Nov 2026)

`playbooks/` and `lessons/` are fetched, and only the entries that apply. Syncing them would copy every lesson into every project and make each update a version bump. The synced `AGENTS.md` points at their indexes, and `/reflect` suggests additions without editing them. ([#7](https://github.com/rapideditor/agent-practices/pull/7))

## Lessons are read before the first change in a session (Nov 2026, updated Dec 2026)

At first, lessons were fetched only "when relevant", like playbooks. In practice that meant before an upgrade, so everyday work never saw them. So they moved to the start of every downstream session, for the tools the project uses. By Dec 2026 they had grown from about 9 KB to 14 KB, and sessions that only answer a question or triage issues don't need them, so they're now read before the first change to code, build or packaging. They still have to stay cheap, so the lessons README asks for short entries and regular pruning. Playbooks are still read only before an upgrade.

This whole repo is written for agents. Its users are agents starting sessions in any of the downstream projects, so its structure, wording and fetch paths should suit them, even where a layout for people would differ. The raw files are fetched with `curl` rather than a web-fetch tool, because those can summarize the page and drop details.

## Project knowledge is committed and public (Nov 2026)

Each project keeps its notes in a committed `knowledge/` folder, replacing the gitignored `SCRATCHPAD.md`. Rapid ran this for months (as `.scratchpad/`) and it worked well: everyone starts with the same context, and the notes are reviewed like any other change.
- `knowledge/` rather than `.scratchpad/`: a dot folder reads as hidden tooling, and this is meant to be read.
- Private notes go in gitignored `PRIVATE.*` files, in any folder. One pattern covers `.md`, `.json` and anything later.
- `design/` stays a separate, optional folder: design docs are longer-lived, and written for people as much as agents.
- No `.gitattributes` line for `knowledge/`: `*.md linguist-documentation` already covers it.
- Size budgets are in KB, not lines. Rapid's `completed.md` was 130 lines but 46 KB, because each entry was one long paragraph. The numbers: `current.md` is read every session, so about 8 KB (2k tokens). Other files are read on demand, so about 40 KB (10k tokens) each, which Rapid's larger files showed is still usable in one read. About 100 KB is the hard ceiling, since Claude Code's Read tool refuses files over about 25k tokens. Past 40 KB, split by topic rather than only pruning, so each read stays targeted.

## `/handoff` runs only when the user types it (Dec 2026)

It moves work to a session in another project when a conversation drifts there, because VS Code's session history only shows sessions for the open folder. Since v2 (Jan 2027) it also covers a new session in the same project, for work that should continue apart from the current conversation. The message is the same either way. What differs is which session to pick, and that both may share one checkout.
- Only the user can start it, because it sends a message to another session. Agents can still suggest it, as `AGENTS.md` says. The cost is that asking for a handoff in plain words doesn't start it.
- It leaves no note in the project the work came from. The old session's last message says where the work went.
- It's synced like the other skills, rather than kept in `~/.claude/skills`, where a copy could drift. Only the sending project needs it.
- It describes what the agent needs to do, and names Claude Code's tools only as an example, so it isn't tied to one harness. If the harness can't message or start sessions, the user pastes the message.
