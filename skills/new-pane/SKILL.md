---
name: new-pane
description: Open a NEW Claude Code session as a split-view pane beside this one, optionally in another project folder and with a starting prompt, so David can close this pane and let the new session take its place. Use when David types /new-pane, or says "new pane", "open a new session beside this", "replace this pane with a new session", "start a new session in the split view". Not for moving an existing sidebar session into a pane (that is a drag from the sidebar).
argument-hint: "[folder] [prompt]"
---

# /new-pane: a new session in this split-view pane

Why this exists (David, 2026-11-28): the app's **+ New** button and a click on a
sidebar row both load into the MAIN pane (top left of the split view), so making a
new session overwrote whatever he had there. A session can instead start a new
one and open it as an extra pane beside itself; David then closes the old pane
with its X and the new one takes the space. Closing a pane never deletes a
session: it stays in the sidebar.

## Arguments: `/new-pane [folder] [prompt]`, both optional

| He types | Folder | What the new session does |
|---|---|---|
| `/new-pane` | this session's folder | Says "Ready. What's the new subject?" and waits |
| `/new-pane GWTH_V2` | `/home/david/projects/GWTH_V2` | Waits, in that folder |
| `/new-pane Fix the pricing footer` | this session's folder | Starts on that prompt |
| `/new-pane GWTH_V2 Fix the pricing footer` | `/home/david/projects/GWTH_V2` | Starts on that prompt, in that folder |
| `/new-pane "AWS Projects post Aug 2026" Draft the summary` | that folder | Quote a name with spaces |

**Reading the first word as a folder.** It is the folder when it is one of:
- an absolute path (`/home/...`) or `~/...` that is an existing directory;
- the name of a folder directly under `/home/david/projects/` (match case-insensitively,
  a quoted name may contain spaces; check with `ls -d`);
Otherwise the whole argument text is the prompt. If the first word looks like a
folder name but no such folder exists (for example `GWTH_V3`), do NOT start
anything: say in one line that it was not found and name the closest match.

## Steps

1. Load the tools in ONE call:
   `ToolSearch select:mcp__ccd_session__start_session,mcp__ccd_window__open_session_in`
2. Work out folder and prompt as above.
3. Start the session, `mcp__ccd_session__start_session`:
   - `initiation: "user_asked"`, `context: "fresh"`.
   - `title`: the prompt cut to under 60 characters, or `New session` when blank.
   - **Another folder:** `cwd: <absolute path>`, `use_worktree: false` (the folder as it
     is, no worktree). **This folder:** leave `cwd` and `use_worktree` out.
   - **Blank** `prompt`: `This is a blank session David asked for. He has not told you its subject yet. Do no work, run no commands and read no files. Reply with one short line only: "Ready. What's the new subject?" Then wait for his next message and treat that as the task.`
   - **With a prompt:** pass David's words as the `prompt`, verbatim.
   - `background` (80+ characters, required): `David opened this session with /new-pane to take over a split-view pane. Follow the project's CLAUDE.md and his global rules as in any session he starts himself.`
4. Show it: `mcp__ccd_window__open_session_in` with the returned `session_id`,
   `target: "split"`. If it says this session is not on screen, tell him the new
   session is in the sidebar under its title and stop.
5. Reply in two lines, the first being what he does:
   "The new session is open beside this one as [its title](#local_<id>). Close this pane with the X at the right of its title bar and the new one takes its place."
   Then one line saying this session stays in the sidebar.

## Limits

- Works only while the session running it is on screen (a split pane or the main view).
- No session can close a pane David arranged himself, so closing the old pane is his click.
  (`close_split` only closes panes this session opened.)
- A folder elsewhere may make the app ask him to trust it the first time; that card is his.
- The new session lands in THIS session's sidebar group, even in another folder (seen in the
  2026-11-28 test). Say so in the reply when the folder differs, so he can drag it to its group.
- When the new session ends its first turn, this session gets a note. Answer it with one
  line at most ("The new session is ready and waiting for you"); start nothing.
