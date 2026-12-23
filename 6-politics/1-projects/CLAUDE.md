---
title: Projects
parent: 6-politics/1-projects
owner: diplo
preview: >-
  What I build in politics, one project per numbered child. For now, wikipol:
  the pipeline that turns political YouTube channels into the Sources under
  6-politics/2-sources, built by Claude skills and Python scripts, its old
  per-channel vaults frozen in its Legacy/ folder. And the Claude sessions,
  the political discussions worth keeping, filed by date.
---
# Projects

What I build in politics. Each project is a numbered child and owns its own stack.

| # | Project | What it is |
|---|---|---|
| 1 | [[6-politics/1-projects/1-wikipol/CLAUDE\|wikipol]] | The pipeline that fills [[6-politics/2-sources/CLAUDE\|the Sources]] from political media; its old vaults frozen in `Legacy/`; written in French |
| 2 | [[6-politics/1-projects/2-claude-sessions/CLAUDE\|Claude sessions]] | My political discussions with Claude worth keeping, one private file per session, filed by date |

## wikipol

Imported from [Diplow/wikipol](https://github.com/Diplow/wikipol) on 2026-10-01. Its two vaults were git submodules there and came in as plain folders: the Paduteam vault from `Diplow/paduteam-wiki` (branch `develop`), the Boniface vault from wikipol's own history, since `Diplow/boniface-wiki` was empty. Those repos are no longer the source of truth. Since WIK-1 both vaults are frozen in `Legacy/`, and each channel is a Source node under [[6-politics/2-sources/CLAUDE|6-politics/2-sources]], holding its `source.yaml`, editorial `CLAUDE.md` and Chronicle.

wikipol keeps the layout it came with, which is not yet a hexframe: unnumbered folders (`Scripts/`, `Skills/`, `Legacy/`, `Templates/`), and a Paduteam vault with more than six folders. Its content notes carry their own frontmatter, not this repo's four fields.

The skills its pipeline calls stay in `Skills/` and in each Source's `.skills/`, and are not exposed through the root `.skills/`: wikipol's `CLAUDE.md` tells the agent to read them by path, a Source's skill overriding the generic one of the same name. The two a session runs on the pipeline, `/politics:wikipol:new-source` and `/politics:wikipol:ingest-source`, are in [[.skills/6-politics/1-wikipol/CLAUDE|.skills/6-politics/1-wikipol]]. Its git workflow follows this repo: a working branch, a pull request into `main`, never a push to `main`.
