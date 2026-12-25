# Changelog

## [Unreleased]

## [0.7.0] - 2026-12-26

The Workspaces, Sessions and Machines boxes stay beside an open session, so you switch with one click or a few keys. The Git view shows tags in the commit list and opens a terminal in any worktree. Only the ult you look at needs the update; other machines can keep 0.6.1.

### Added

- The Workspaces, Sessions and Machines boxes stay at the left while a session is open at the right (on terminals of at least 110 columns and 24 rows), also beside split panes. One click opens another session, on any machine, without going through the main screen. `^B b` hides and shows them, and ult remembers the choice; on a smaller terminal it opens them over the session.
- `^B s` moves the keyboard to the boxes: `j` `k` and `enter` open a session, `/` filters, `y` and `n` answer a blocked one, `esc` goes back.
- Lua actions `sidebar.toggle` and `sidebar.focus`.
- `[4]` Commits in the Git view shows the tags on a commit before its message, in the same colours as the timeline (`+N` when there are more), and `/` finds commits by tag name.
- `!` in the Git view opens a terminal in the repo's folder, and in `[2]` Worktrees in the selected worktree, main or linked, also when the repo opens nvim.
- File drop, `^B m` and focus reports work in split panes, and a program there gets the keyboard modes it asks for (Shift+Enter in Claude Code).

### Changed

- When the tabs under a session do not fit, the line shows the ones around the open tab, with arrows and the number out of sight on each side. Before, the last tabs were left out without a sign.
- `^B s` in a split chooses the session in the boxes instead of on the main screen.
- When the Git view opens on a worktree, the cursor of `[2]` Worktrees starts on that worktree, not on the main one.

### Fixed

- The 10th tab and later under a session did not react to the mouse.
- With file drop on, Esc could reach the program only with the next key.
- `^o` in a submodule's Git view failed with an invalid session name.

## [0.6.1] - 2026-12-20

The Git view gets a description area for commit messages, shows by itself which branches have commits to pull, and runs your git hooks as your terminal does. Update ult on every machine your repos are on: hooks run there.

### Added

- The commit dialog (`c`, `w`) has a Description area under the Summary line: `tab` moves between them, `enter` in the summary or `^s` commits, `^o` continues in nvim. What you typed is kept when you close it or a hook refuses the commit, and shown again at the next `c`.
- While the Git view is open, ult fetches the repo's remotes in the background every 2 minutes, so `[3]` shows `↓N` on each branch that has commits to pull, its bottom border how many branches do, and the Command log which ones gained some. `repo_autofetch` in the config (or `ult.opt.repo_autofetch`) sets another time or `off`.

### Changed

- A commit, merge, rebase, cherry-pick or revert may take 10 minutes instead of 60 seconds, so a pre-commit hook has time to build and test.
- When a hook refuses a commit, the Command log shows the last 12 lines of its output, not only the first.

### Fixed

- Git hooks failed with `npx: command not found` (or the same for `cargo`, `go`, `python`) when ult's daemon was started without your shell's `PATH`, as over ssh or by a desktop app. Hooks and git's helpers now get the `PATH` and variables of your login shell.

## [0.6.0] - 2026-12-19

Claude Desktop can now drive ult: from a chat it lists your machines and repos, syncs a repo on any machine to a branch and starts a coding agent there, then watches and steers it, while you keep control of what it may touch with `desktop_access`. Update ult on the Mac that runs Claude Desktop and on every machine it should reach.

### Added

- Claude Desktop can drive ult: `ult mcp --desktop` is an MCP server for apps outside ult (`ult mcp --desktop --print-config` prints the entry to paste into Claude Desktop). It can list your machines and repos, sync a repo on any machine to a branch (fetch, switch, fast-forward only; it refuses rather than stash, reset or merge, or leave commits on a detached HEAD behind) and start an agent session there with a first prompt, then watch and steer it later, also after restarts.
- Sessions it starts show `desktop` in the new PARENT column of `ult ls` and `started by desktop` in the session details. By default it can read your own sessions but not type into or close them; `desktop_access` (`off`, `own`, `read`, `all`), `allow_remote_spawn.desktop` and `approve_policy.desktop` in the config change what it may do.
- When you stop a Claude Desktop tool call, it ends in ultd too: a cancelled `ult_wait` stops waiting (here and on the other machine) and its slot is free at once, so cancelled waits never lock the other tools out. Any other cancelled call still finishes and only its answer is dropped: a stopped `ult_repo_sync` completes its git rather than leaving lock files or a half-switched branch.
- Protocol 1.5. Older clients and daemons keep working with it; `ult mcp --desktop` needs ultd from this version on the machine Claude Desktop runs on.

### Fixed

- `ult_repo_sync` in a `--single-branch` or `--depth` clone no longer changes the clone's `remote.origin.fetch`: it fetches the branch it needs on every sync and writes only that branch's own upstream, so your `git fetch` and `git pull` keep working after the branch is deleted on origin.
- Calls to another machine that run at the same time (several waits, or a status beside a wait) no longer fail with "address already in use": each opens its own tunnel socket.
- The first prompt of a session started with `ult spawn --prompt` could wait 30 seconds before it was typed, when the agent printed its banner and went quiet very quickly.
- Rare program output with a stray ESC just before a sequence the attach view drops could reset the whole terminal, clearing the region over the bar.

## [0.5.0] - 2026-12-17

Git repos now live inside workspaces: connect a project's repos, see their state on the home screen, switch between them in a big Repositories popup and work in a lazygit-style Git view with a coloured commit timeline, review-style diffs and the mouse, on any machine. Interrupted sessions on one machine no longer block the others. Update ult on every machine: git work on a machine needs this version there.

### Added

- Interrupted sessions on one machine no longer take over the home screen. The home screen keeps its workspace, header and keys; the machine with interrupted sessions is marked `↻ N interrupted` in `[3]` Machines, in the Summary and next to its name in the top and bottom bars, with one Needs attention line. Its sessions leave the workspace lists and are resumed or skipped in a **Recover <machine>** popup (`enter` on the machine, `5` then `enter` on its Needs attention line, a click on `↻N`, or `R`, which asks which machine when several wait). In the popup a child session sits under its parent (`↳`), which resumes first. Under 100 columns an empty workspace says `↻ <machine> restarted · N interrupted · R to recover` and the footer offers `R recover`, so the sessions never look lost. An unreachable machine is treated the same way: `offline since 09:41 · 2 sessions`, its sessions return when it does.
- The Repositories popup is big: 90% of the screen, with a section per machine (local first; offline ones show what was last seen), the last commit and session of each repo, a detail panel from 140 columns (`^p`), chips to narrow by state or machine (`^f`, `^w`, click), highlighted matches, sorting (`^s`), a flat list (`^v`) and folding (`za`, or a click on a machine's header; where a repo's name starts with "za", `za` is typed so the repo can be found), kept per workspace.
- Add repos has a tab per machine (`^h`/`^l`), with `+ machine` to add one; each machine is scanned from its own folder, repos are grouped by remote, ticks are kept per machine and one `enter` connects them all; a repo whose name is already taken in the workspace is connected as `name-2`, and the message says so.
- `M` on a worktree (in `[2]` Worktrees or in the Repositories popup) merges its branch into the current one: merge, squash merge or rebase, committing its changes first if you want; `d` then offers to remove it and delete the branch, and keeps a squash-merged branch that has gained commits since.
- The Git view draws a commit timeline in `[0]` while `[3]` or `[4]` is focused: a coloured lane per branch (the same colour on its dot in `[3]` and `[4]` and on its chips), branch, tag, remote and pull request chips, day separators, author chips, ages and `↑` for commits not pushed; filter it with words, `@author` or `since:3d`, fold merged branches with `-`. `ult.opt.git_lane_colors` sets your own colours.
- A commit card: `enter` on a commit shows its subject, branches and tags, author, time, hashes, signature, full message, files with `+` and `−` bars and the diff with line numbers.
- The mouse works in the Git view and its popups: click to select, double-click for `enter`, right-click for the `x` menu, click tabs, chips and key hints, scroll the pane under the pointer, click outside a popup to close it.
- Diffs in the Git view read like a review: a header per file (status, path, `+N −N`, a bar), line numbers, green and red backgrounds with the changed words marked, hunk bands, and `n`/`N` to jump between hunks. git's `diff --git`, `index`, `---` and `+++` lines are gone. Lockfiles, deleted files and long hunks fold (`enter`; `ult.opt.git_fold_files` adds your own files); renamed, binary and untracked files say what they are. `s` shows the diff side by side (the default past 160 columns; `ult.opt.git_diff_view` sets it), also in the staging view, where a folded hunk can be staged whole. `[2]` rows have one status letter, `+N −N` (untracked files too) and tags such as `staged`, `partly staged` or `lockfile`. A commit's files and its card show a renamed file as one `R old → new` row, a long line keeps its changed words in view by eliding its middle, and a diff cut at 320 KiB says at the top which file's counts are partial.
- `[2]` shows each file's status letters in colour and its `+N −N`; `[3]` shows `✓ in sync`, `↑N`, `↓N`, `merged` and the last commit's age; `[4]` shows lane dots, `↑` and ages.
- `^B w` inside a session opens the Workspaces popup over it: `enter` on a workspace goes to the session of it you were last in, `enter` on a session goes to that one, and `esc` returns, all without passing through the main screen. A click on the workspace name in the bar does the same, and `workspace.switcher` can be bound in `init.lua`.
- The bar under an attached session names its workspace.
- `ult repo init` makes a workspace for a project folder and connects every git repo under it; `ult repo add`, `ls`, `rm` and `open` connect more repos (on any machine), list them, disconnect them and open a repo's session (nvim, vim or a shell in its folder).
- The daemon keeps workspaces with their repos across restarts and reboots; `ult doctor` says if that list was ever unreadable and had to be put aside. A list written by a newer ult is left as it is, so going back a version and forward again loses nothing.
- The daemon now speaks protocol 1.4: it can read repos' git state, run git and run a command line for the coming Git view. Older clients and daemons keep working with it; git work on a machine needs this version there.
- The Repositories popup: `^r` on the main screen or `^B g` inside any session lists the workspace's repos with branch, changes, commits to push or pull, machine and session; type to filter, `enter` opens the repo's Git view, `^e` switches to the repo's session (starting nvim, vim or a shell in its folder if there is none), and `^B g` `^e` flips back to the session of the repo you came from. `^n` connects more repos, `^x` disconnects one, `^r` renames it and `^t` sets what it opens.
- New workspace (`w`, `n`) now asks for a root folder, a machine and what its repos open, and can scan the root for git repos to connect them in Add repos; `o` in the workspaces popup changes what an existing workspace's repos open.
- Once a workspace has repos, the wide main screen shows a GIT REPOS column in the Summary, a `[4]-Git repos` panel of every repo with those that need something first, and git events (a repo fell behind after a fetch, a conflict) in Needs attention; `g` opens the Git view of a repo.
- The Git view on one repo, laid out like lazygit: Status, Files, Worktrees, Submodules, branches, remotes, tags, commits, reflog and stash beside the selected item's diff or log, with half and full screen for any pane. In Files you stage and unstage files and folders, discard (it always asks), reset, commit (also in nvim, or without hooks), amend, stash, ignore, open and edit files and see a file's history; the staging view stages, unstages and discards single hunks or lines. `:` runs any command line in the repo's folder on its machine with the output in the view, and keeps each workspace's last 200 lines. It works the same for repos on other machines.
- The Git view's branches, remotes and tags: check out (also the previous branch, by name, or forced after asking), create, rename, delete (local, remote or both; an unmerged branch asks again), merge, rebase onto, fast-forward, set or unset the upstream, sort, tag; add, rename, change and remove remotes and browse their branches; create (lightweight or annotated), push, delete and check out tags; reset to any of them. `p`, `P` and `f` pull, push and fetch; a branch without upstream asks before `push -u`, and a rejected push offers force with lease, naming how many remote commits it would replace. A credential or network failure shows git's message at once instead of waiting.
- Merge conflicts in the Git view: the Status pane names the merge, rebase, cherry-pick or revert in progress (or `CONFLICTS` after a stash apply that conflicts), conflicted files come first, `enter` walks each conflict with ours and theirs marked, `space` keeps one side, `b` both, `z` undoes, `e` edits in nvim, also in files with CRLF line endings; when no marker is left the file is staged, and `m` continues, skips or aborts the merge, rebase, cherry-pick or revert.
- Worktrees in the Git view: `n` makes one beside the repo from a branch and connects it to the workspace, nested under its repo in the Repositories popup; `space` switches the view to it, `o` opens its session, `d` removes it (a dirty one asks again before `--force`) and `p` prunes those whose folders are gone. Submodules: `enter` opens one as its own view (`esc` goes back), `i`, `u`, `n`, `e`, `d` init, update, add, change the URL (staged in `.gitmodules`) and remove, and `b` does init, update or sync for all.
- `W` compares any two branches, tags or commits in the Git view; `o` on a branch opens the hosting service's new pull request page (GitHub, GitLab, Bitbucket, Azure DevOps, Gitea or Forgejo; `O` also copies it) and on a commit its page, copied to the clipboard when there is no browser; `ult.opt.git_services` maps your own hosts. `i` starts and finishes git-flow features, releases and hotfixes when the repo uses git-flow.
- History in the Git view: plan an interactive rebase in `[4]` (squash, fixup, drop, edit, move) and run it with `m`; reword (also in nvim), amend staged changes into any commit, change the author, fixup commits and squashing them, cherry-pick (copy and paste commits), revert, reset, tag, check out, bisect, filter the commits by path or author, the graph of all branches, and undo and redo of what moved HEAD or a branch (`z`, `Z`) from the reflogs. A commit's, a reflog entry's or a stash's files open with `enter`, and a custom patch of whole files, hunks or lines can be applied, reversed, removed from its commit or moved to a new commit or the index. `[5]` applies, pops, drops, renames and branches from stashes.
- Many repos at once in the Git view: `tab` marks repos in the Repositories popup, even across a filter, and `^a` fetches, pulls (fast-forward only), pushes, switches to or creates a branch, commits what is staged with one message, or runs a command line in all of them, on every machine, in parallel. `[0]` shows each repo's result, `r` retries the failed ones and `^r` opens one to fix it. Pull and push ask first; force push is never offered for several repos.
- `ult.git.command` in `init.lua` adds your own commands to the Git view, on a key and in its `x` menu, with the selected file, branch or commit filled in.
- Lists filter by words with `/` (all words must match) and move with `gg`, `G`, `^d` and `^u`; the Machines view and the workspaces popup filter too.
- Renaming a workspace (`r` in the workspaces popup) now renames it everywhere: its repos, root folder, what its repos open, its `:` history and its sessions move to the new name, and stay there after a restart. A name another workspace has is refused with "workspace already exists: <name>" and nothing changes.
- `^a` → Push across marked repos asks once when some repos' branch has no upstream yet: `y` pushes those with `git push -u origin <branch>`, `n` skips them ("skipped: no upstream") and pushes the rest.
- Settings `repo_open` (what a repo opens by default) and `leader`; in Lua the scopes `main`, `attached` (keys that act while attached without the prefix, such as `<C-g>`), `popup` and `gitview`, `<leader>` keys, the repo actions, `ult.repos.list` and the events `repo_switched` and `repo_status_changed`.

### Changed

- The session's state moved to the right end of the bar under an attached session; in a narrow window the bar now drops its other parts before the state or the session's name.
- Remotes on git.ulab24.com open their Gitea/Forgejo pull request and commit pages without an `ult.opt.git_services` entry; an entry still overrides it.
- A new worktree on a branch that only `origin` has now makes a local branch tracking `origin/<branch>`, as `git worktree add` does, instead of a new branch from the current commit.
- The daemon's repo status now says when a repo was last fetched.
- A scan for repos also skips `target` folders.
- `ult lua eval` prints a table's contents instead of `table: 0x…`.

### Fixed

- A workspace that only interrupted sessions waiting for recovery name (and so a workspace whose sessions all sit on a machine that restarted) is listed again in `[1]` Workspaces and in the Workspaces popup, with `↻N waiting`, instead of vanishing from the home screen.
- ultd uses less CPU while you are in a Git view with many sessions: it stops scanning every process while no screen shows the process table (a few seconds after you enter the Git view), and a repeat refresh of a repo's state starts one git process instead of three. With 100 sessions and 50 repos it went from 0.26 s to 0.14 s of CPU in 30 s. An open Git view of a repo that has not changed no longer reads all its lists again every 30 s: the daemon's repo status carries a change stamp (git status, the changed files' times, refs, index and HEAD), and the view reads again only when it moves.
- `^B g` `^e` flips back to the session of the repo you came from on every route: switching with `^e` from the Repositories popup opened inside a Git view no longer makes the repo you were only looking at the one it flips back to, and looking at a repo's Git view after a single switch no longer takes the first row.
- After `^e` from the Repositories popup (or `^o`) in a Git view opened from inside a session (`^B g` or `^B G`), `^B l` in the session you switched to shows the session list, not the Git view you left.
- A machine waiting for recovery that reports its load keeps its meters in `[3]` Machines and shows `↻N` right after its dot, instead of a mark cut to `↻ 1…`; a session whose workspace was renamed or dissolved while its machine was down is listed under `(no workspace)` in the Recover popup, and a workspace that only the waiting sessions use keeps its name there.
- In the staging view and custom patches of a diff over 320 KiB, a hunk is now staged whole or refused ("Diff too large to stage here: use git add -p"); part of one could be staged before.
- A renamed file in a commit is shown as a rename in its patch view, and taking its lines out of the commit no longer deletes it; a rename you unmark no longer stays in the patch; custom patches work on file names with non-ASCII characters.
- Lines over 4 000 bytes keep their changed words marked and side by side both halves are cut alike.
- The timeline's `/` filter highlights matched letters inside branch and tag names too.
- Under 100 columns, a double-click on a branch name in the timeline checks it out.
- With `NO_COLOR`, the current branch is marked `*`.
- A timeline cut at 30 000 commits now says so at its end.
- `g` on the main screen did nothing until some workspace had a repo. It now always opens git, also on a narrow screen: with no repos yet, the Repositories popup says so and `^n` connects some. The footer always shows `g git`; `gg` no longer jumps to the top of the session list (use `Home` or `<`).
- `^n` after "… is not in a repo of … · ^n to connect its folder" on the main screen now opens Add repos on that session's folder; it did nothing. A `g` in the first moment after start says the repos are loading instead of that there are none.
- Filtering the Sessions list in a terminal under 100 columns wide now highlights the matched letters, like every other list.
- The summary after a run on many repos counts every skipped repo, not at most five.
- Git run by ult never waits for an editor: merges, rebases and reverts keep git's prepared message.
- `^B g` after resizing the window while attached now draws the Repositories popup at the new size instead of a garbled one at the old size.
- Keys typed quickly into the editor opened from the machines view (`m`, `e`) are no longer lost.
- `ult stop` returns once the daemon has exited, so a command run right after it starts a fresh daemon instead of failing with "started the daemon but could not connect"; a connection that drops while stopping counts as stopped.
- In the Git view, `c` pressed right after staging no longer says "Nothing staged", and squash, fixup, amend and other history changes wait until `[4]` has been read again ("try again in a moment") instead of acting on the commits as they were.
- A `:` command's output stays in `[0]` when a list is read again under it (after a rebase, say); it went back to the timeline as if you had moved.

### Security

- ult is built with Go 1.27.5, which fixes GO-2026-7038 (excessive memory from unused JSON errors in `encoding/json`).
- Git run through ult never force-pushes except with lease, never runs a program or writes a file that the request names (the `:` command line is the one place a command runs), only reads git's configuration, always passes paths after `--`, never prompts for credentials, and runs at most four at a time per machine; agents' session tokens cannot use any of it.

## [0.4.0] - 2026-11-25

Coming back to a session now shows the program's exact screen, the status bar can no longer be drawn over or trap the cursor, and `^B r` redraws on demand. Update ult on every machine: the new reattach needs the new version on both ends.

### Added

- The daemon now speaks protocol 1.3, which lets a client ask for the session's screen when it attaches; older clients and older daemons keep working with each other.
- `^B r` while attached redraws the screen from the daemon's copy of it and asks the program to draw itself again; in split panes it repaints every pane from what ult already holds.
- Split panes now open a session on its exact screen too, like the attach view, and `ult bridge` passes a GUI's request for that screen on to the daemon.

### Changed

- Reattaching to a session now shows the program's exact screen and modes (alternate screen, bracketed paste, mouse, cursor, keyboard protocol), rebuilt from a copy of the screen the daemon keeps for every session, however long the program has run; only sessions recovered from an earlier daemon, until you resume them, still get the older replay.
- `ult attach` now replaces the visible text of your terminal with the session's screen, like tmux does.
- A session's size is now limited to 1000 columns by 500 rows, and attaching at a different size resizes the session first; attaching from a narrower terminal shows the session's screen cut to that width, and attaching from a wider one later shows the lines still on the screen whole again.
- Attaching to a session now writes to your terminal through one careful writer, so the status bar and the program's output can no longer get in each other's way.
- An attached session's escape sequence with more than 32 parameters is now dropped, in the TUI and with `ult attach`, because ult's own screen model does not act on it either; the terminal and ult then agree on what the program drew.

### Fixed

- A reattach could show a blank file tree or a half-drawn screen in nvim and similar programs, because the old replay was only the last 256 KiB of output.
- The kitty keyboard protocol and modifyOtherKeys now survive a reattach, so a program that turned them on long ago (Claude Code does, for Shift+Enter) gets the same keys after you attach again, in the attach view and with `ult attach`.
- The replay for older clients no longer starts in the middle of an escape sequence or a character.
- The screen after quitting an editor was wrong when the terminal size had changed since the editor started.
- Stray text such as `[60;266H` and an input cursor sitting on the status bar could appear after attaching, because the bar was painted in the middle of the program's output. This can no longer happen.
- The status bar and the program's area now stay on the last rows after the program clears the screen, resets the terminal, switches to or from the alternate screen, or you resize the window.
- The shell prompt now appears after an agent such as Claude Code exits, without having to run `clear`.
- A program that repeats a character (the `REP` sequence, which ncurses can use) right after the status bar was painted now repeats its own character, not the bar's.
- Split panes and the attach view no longer act on escape sequences they do not know that look like known ones with an extra marker, for example a graphics query (`CSI ? 1;1 S`) that was taken as a scroll, or a marker in the wrong place (`CSI 3 ? J`).
- In split panes and ult's copy of the screen, a wide character (for example a CJK letter) that wrapped at the end of a line over half of another wide character could leave the other half behind.
- In split panes, "cursor to the next line" and "to the previous line" (`CSI n E`, `CSI n F`) now stop at the program's scroll region, as other cursor moves and real terminals do.

### Security

- The filter that stops a program from writing your clipboard (OSC 52) could be bypassed with an escape sequence started inside another one, or with a stray escape character left in front of plain text. Both are closed.

## [0.3.4] - 2026-11-10

### Changed

- An attached session now has a rule (a thin line) between the program and the status bar, so a program's own status line no longer sits flush against the bar. The program gets two rows less than the terminal.

### Fixed

- The status bar sometimes disappeared until the next redraw (up to a second) when a program cleared or reset the screen, for example `nvim` and `claude` on start, exit or resize. The bar and rule are now painted again right after output that erases or resets the screen, including a sequence split across two reads.

### Added

- `ULT_DEBUG_DROP=/path/file ult` logs what looks like a paste coming from the terminal and what ult does with it, to find out why a dropped file did not arrive. Off by default; it logs pasted text, never single keystrokes.

## [0.3.3] - 2026-11-10

### Fixed

- A file dropped on a `claude` (or other agent) session on the same machine now reaches it the way a remote drop does: ult recognises the drop and types the file's path into the session as a paste, instead of relying on the terminal's own paste getting through. Shells and editors on this machine keep the terminal's paste untouched.

## [0.3.2] - 2026-11-10

### Fixed

- A terminal's answer to an image-support probe (the kitty graphics protocol, `ESC _ G … ESC \`, sent by programs such as `claude`) was typed into the shell as text like `Gi=31;OK`. These answers are now matched with their probes like other terminal replies, and probes in replayed scrollback are dropped.

## [0.3.1] - 2026-11-10

### Changed

- A file dropped on a shell is saved in the folder the shell is in and the status bar says so (`saved name in folder/`), but its path is no longer typed at the prompt. Agent sessions still get the temporary file's path typed in.

### Fixed

- Dropping a file on a local `claude` (or other agent) session did nothing when the session had been running for a while: the program turns bracketed paste on once, at its start, and a terminal that attached later never saw it, so the dropped path arrived as typed text. The daemon now follows that mode and switches it back on when a client attaches.

## [0.3.0] - 2026-11-10

### Added

- Drop a file on the terminal while attached to a session on another machine and ult sends it there. The terminal types the dropped file's path; ult sees a paste that is nothing but paths of local files, uploads each one to the session's machine and types the path it has there instead. A session running claude, ulx, opencode, codex or another agent (also one you started by hand in a shell) gets the file in a private temporary folder, `uploads/<session id>/` in ultd's data folder, cleared after 3 days. A shell gets the file in the folder the shell is in right now, and the path is typed; an editor, server or other program gets the file in its folder and nothing is typed. The status bar shows the progress and the result.
- `drop = off` in the config turns it off. Files that look like credentials (`.ssh`, `.gnupg`, `.aws`, `.kube`, `id_rsa`-style keys, `.pem`, `.p12`, `.kdbx` and a few more) are never sent. Sessions on the machine you are on are left alone, since the path already works there.
- New `upload` operation in the protocol (1.2): chunked, up to 100 MiB per file, only from a client attached read-write to the session, never overwriting, with names reduced to letters, digits and `. _ - + @ ,`. An older `ultd` answers "update ultd on that machine to send files".

### Fixed

- `ult stop` no longer reports "connection lost during stop" when the daemon closed the connection because it was told to stop.

## [0.2.8] - 2026-11-10

### Fixed

- Quitting nvim in a session you attached to while nvim was already open no longer leaves nvim's screen behind. The daemon replays the last 256 KiB of output on attach; when nvim had been open longer than that, its "enter the alternate screen" was cut off, so ult mistook nvim's drawing for the shell's own screen and repainted it on quit. The daemon now follows each session's alternate-screen state itself and restores the missing enter at the start of the replay. The shell's earlier screen is then not known, so it comes back blank until the shell redraws (press Enter).

## [0.2.7] - 2026-11-10

### Fixed

- A session whose program is not on the daemon's PATH (`program "claude" not found in PATH`) now starts. A daemon started by a service, `ssh -c` or a remote login has a bare PATH, so agents installed in `~/.local/bin` or under nvm were not found. When a program is missing, ult asks the user's login shell for its PATH (once a minute at most, 5 second limit) and starts the program with it. A program found on the daemon's own PATH never triggers this.

## [0.2.6] - 2026-11-10

### Added

- A plain shell now reports what runs in it. The session shows the command in the foreground and for how long ("make for 3m"), turns `working` while it runs and `idle` at the prompt, and carries the marker of the program inside it: `nv` for nvim and vim, `cc` for claude, `ux` for ulx and so on.
- A command that runs 15 seconds or longer and then ends marks the shell `finished` and sends a notification ("make finished in 42s") when nobody is attached. Quick commands, editors, pagers and `ssh` never notify.
- A command that stops on a question (`[y/N]`, a password, "Enter a name:") turns the shell `blocked` with the question, and notifies. ult only tells you; it never types an answer into a plain shell.
- A coding agent started by hand in a shell (claude, ulx, codex ...) gets the same status engine and permission-prompt reading as an agent session.

## [0.2.5] - 2026-11-10

Quitting an editor in a session no longer wipes the screen, and new sessions start as a shell.

### Changed

- The New session dialog opens on `shell` and lists it first, instead of `claude`.

### Fixed

- After you quit nvim, vim, less or another full-screen program started from a shell, the shell's earlier output is back on screen. Before, ult cleared the screen and only the new prompt showed, sometimes under blank lines.

## [0.2.4] - 2026-11-10

Choosing a workspace shows all of its sessions again, and Workspaces and Machines swap places on the main screen.

### Changed

- The main screen's left column is now Workspaces `[1]`, Sessions `[2]` and Machines `[3]`. Workspaces and Machines swapped places, and so did their keys `1` and `3`.

### Fixed

- Choosing a workspace in its pane shows the workspace's sessions on every machine. Before, a machine picked earlier in the Machines pane kept hiding the other machines' sessions.

## [0.2.3] - 2026-11-10

ult now shows how busy every machine is: a dashboard on the main screen, a fleet view and a per-machine detail with processes.

### Added

- A dashboard replaces the Preview on the main screen: a fleet summary, what needs your attention (blocked and interrupted sessions, offline machines, hot CPU, RAM or disk, then recent events), each machine's CPU history and the busiest processes across machines.
- `f` opens the fleet view, a card per machine with CPU, RAM, disk, network and its top processes. `enter` opens a machine's detail: CPU and RAM graphs (1 minute, 5 minutes, 1 hour), disks, network, the sessions on it and a sortable, filterable process table that jumps to the session a process belongs to. Processes are read only.
- Each `ultd` samples CPU, memory, swap, disks, network and processes every 2 seconds on Linux and macOS and keeps an hour of history. Older `ultd` versions show "update ultd on this machine to see its metrics"; a machine with `NoMetrics` set says metrics are off.
- The New session dialog has a Command field for kinds shell, server and editor. A server needs a command to run, for example `npm run dev`.

### Changed

- The footer shows one cell per machine (name, CPU spark and load), the network rate, the journal age and the leader hint.
- The Preview pane and the `0` pane key are gone (the dashboard replaces them).

## [0.2.2] - 2026-11-10

Machines, workspaces and the new-session dialog are popups over the main view, adding a machine is a wizard, and the Preview pane shows the real screen.

### Added

- Adding a machine no longer means editing a file: in the machines view (`m`) press `a` and a popup asks for the ssh address, suggests a name, tests the connection the way ult connects, and writes the `machine` line to your config when it works. If the test fails it shows why and lets you try again, change the address or add the machine anyway. `e` still opens the config in vim.

### Changed

- The new-session dialog is larger and easier to use: every machine, kind and restart choice is shown and clickable, the directory and name are boxes, a line says what will be started, and a hint explains the focused field.
- Popups keep the terminal's own background, so your background picture shows through, but their lines, titles and text now use the bright colours (in both the dark and light themes) so they stay readable on it.
- `w` now opens workspace management as a large popup over the dimmed main view instead of a separate screen: workspaces on the left, the selected workspace's sessions on the right (stacked on a narrow terminal). The keys are the same (`enter`, `tab`, `n`, `a`, `d`, `r`, `D`, `x`, `esc`) and the mouse works in it.
- `m` opens machine management as the same kind of large popup: machines on the left (sessions, online state), the selected machine's target, state and sessions on the right. Keys are unchanged (`enter` lists its sessions, `a` add, `e` edit, `d` remove, `r` retry, `esc` back) and the mouse works in it.
- The Preview pane now shows the session's screen as it looks, not its output with the escape codes cut out. Words are spaced properly, redraws replace the old text instead of piling up, and the preview is laid out at the session's own size. It shows plain text; colours are not drawn.
- Scrolling down past the end of the scrollback viewer with the mouse wheel leaves it and puts you back in the session, so you no longer need `q` or `esc` after scrolling up to look. The notches of the same flick that reached the end are ignored, so it does not jump out early.
- `^B m` while attached turns mouse reporting off, so a plain drag selects text and copies as in any terminal, and turns it on again for the wheel and the bar. The bar says `mouse off` while it is off, and the choice stays across sessions until you flip it back or leave the session. It is listed in `^B ?`. (Holding Shift, or Option on macOS, while dragging still selects with the mouse on.)

### Fixed

- The scrollback viewer (mouse wheel, or the prefix then `[`) keeps the colours the program used. It used to strip them and draw everything in the theme's text colour, so a session looked plain white or black, most of all in the light theme. It now shows the same colours as the live session, like tmux's scroll mode. It also replays carriage returns, backspaces and erase-to-end-of-line, so a shell's prompt redraw (zsh's reverse `%` marker and its padding) no longer shows up as a stack of extra `%` lines.

## [0.2.1] - 2026-11-10

Claude Code in a session no longer breaks ult's keys or prints stray characters.

### Fixed

- While a program such as Claude Code had the extended keyboard mode on, `^B` and the keys after it did nothing, because your terminal then sends them in a different form. ult now understands both forms (the kitty keyboard protocol and xterm's modifyOtherKeys), so the prefix keys work, and keys that are not ult's still reach the program unchanged.
- Strings like `^[[?62;22;52c` and `^[P1+r5463...` no longer appear at the shell prompt. Programs ask the terminal what it can do and the terminal answers; ult used to ask again for every question in the replayed history when you attached, and typed the answers into whatever was in front. Questions in the replay are now left out, and an answer nobody asked for is dropped.
- Leaving a session now puts the keyboard modes back completely. A program that turned on the extended keyboard mode more than once used to leave your terminal in it, which broke the keys in the next session.
- Focus reports (`^[[I`) are passed on to a program only while it has asked for them, even when the request arrives split across two reads.

## [0.2.0] - 2026-11-10

ult now looks like lazygit next to nvim, is scriptable with Lua, and the Mac app will get the same setup.

### Added

- On a terminal of 100 columns by 24 rows or more the main screen is split into panes: Machines, Sessions and Workspaces on the left, a live Preview of the selected session and an Event log on the right. `1`, `2`, `3` and `0` focus a pane, `[` and `]` step inside it, and you can click panes. Smaller terminals keep the single list, and an attached session is never touched.
- The folder picker is a large popup that shows each folder's name first with its parent dimmed, marks folders that have a live session with `●`, shows the full path of the highlighted folder underneath, ranks folders by what you used most recently and filters as you type.
- `~/.config/ult/init.lua` configures ult (`ult.opt.theme = "light"`), binds keys in the session list, while attached and in the folder picker, shows popups, lists and input boxes, adds text to the status bar, changes colours and reacts to sessions starting, changing state, attaching and machines coming and going. A mistake in the file is reported with its file and line and the last good setup stays; nothing is half applied.
- Plugins are folders in `~/.config/ult/plugins/`. They can do nothing about your sessions or your computer until you allow it: a plugin lists the permissions it wants (`sessions.read`, `sessions.control`, `exec`) and you grant them in `init.lua`. A plugin that keeps failing is switched off for you.
- `ult plugins` lists plugins with their state and permissions, `ult lua check` tests your files, `ult lua eval` tries an expression, `ult doctor` has a Lua line, and `ult config show` now says where each setting comes from. The reference is `docs/LUA.md`, also on the ult page of ulab24.com under "Extending ult".
- `ult bridge`, the endpoint the native app connects to, loads your `init.lua` and plugins and sends what they describe (settings, key bindings, status text, colours, popups, lists, input boxes and messages) to the app, which shows them and sends back the key presses and answers. A plugin that works in the terminal works in the app; the details are in `docs/BRIDGE.md`. The Swift package for the Mac app (`UltKit`) can read and send these messages.

### Changed

- In the folder picker you now type to filter, so the letter keys `j`, `k`, `h`, `l` and `r` no longer move around there; use the arrow keys, `enter`, `backspace` and `esc`.
- The protocol version is now 1.1. Nothing changes for apps that do not ask for the new `ext` capability, and `ultd` is not involved.

### Security

- Lua runs only in the `ult` program you use, never in the background daemon, and is limited in time, memory and what it can touch (no files, no shell, no network).

## [0.1.11] - 2026-11-09

ulx sessions now report their own status.

### Added

- ulx sessions report their own status: a ulx running inside ult now shows working, blocked on a permission and finished, and `ult` resumes it with `ulx --resume <id>`. Needs ulx 0.4.0 or later; nothing to install.

## [0.1.10] - 2026-11-09

Agents can be taught to start and steer other sessions.

### Added

- `ult add skill claude` and `ult add skill ulx` install a short skill that teaches the agent it can start, watch and steer other sessions through ult (`ult remove skill` takes it out; `--dry-run`, `--force`, `--print` for other agents). `ult doctor` shows whether it is installed or outdated.

## [0.1.9] - 2026-11-09

Split panes in the TUI, tmux-style.

### Changed

- The ult mark in the title bar is now three squares that always show (▛) with the fourth blinking while a session is working, instead of one blinking square.

### Added

- Split panes: `^B %` and `^B "` split side by side or stacked, `o ; arrows q x z { }` move, swap, zoom and close panes, Ctrl/Alt-arrows resize, `( ) s L` switch the session in a pane. Only the active pane takes input; click any pane to make it active, drag a border to resize, the wheel opens a pane's scrollback. Everything works from the keyboard alone. `max_panes` (default 8, 1 to 16) limits a layout; each workspace's layout is remembered. The daemon is not involved: panes are composed by the client, one attach per pane.
- A session now lives in one terminal: attaching it from another terminal detaches the first, which is told why (`takeover` on `attach`, `taken-over` event; see docs/PROTOCOL.md). Read-only watchers are unaffected.

## [0.1.8] - 2026-11-09

The TUI works with the mouse.

### Added

- Mouse support in the TUI. Click a session to select it and double-click to attach; click a key hint (`n new`, `w workspaces`, `esc back` and so on) to press it; click the workspace name in the title bar to open the switcher and the machines to open theirs; in the switcher click a workspace or a session, double-click to switch or attach; the wheel scrolls the list, the switcher and the scrollback viewer. While attached, click a tab in the status bar to switch to it, or `new`, `list` and `detach` in its right-hand corner (the bar stays clickable even when the program uses the mouse itself). `mouse = off` turns all of it off; hold Shift (Option on macOS) to select text while it is on.
- Dialogs take the mouse. In the New session dialog click a field to focus it (a choice field such as Machine or Kind also steps to its next value) and click `[ Create ]` or `[ Cancel ]`; in the Kill dialog click `[ Kill ]` or `[ Keep running ]`; in the folder picker click a folder, double-click to open it; a click closes help.
- A new session starts in its workspace's directory: the dialog offers the directory of the workspace's newest session on the chosen machine (and, from inside a session, that session's directory), not the home directory. Choosing another machine follows along until you type in the field.

### Changed

- Dialogs take the terminal's own background in the 16-colour palette and with a transparent theme, so they blend with any background, light or dark, instead of a black or white box.

## [0.1.7] - 2026-11-09

The TUI shows one workspace at a time, and every session is in one.

### Changed

- Workspaces are mandatory. A session that names none is in `default`, which always exists; `ult ls --json` and the protocol always carry a `workspace`. `ult workspace <session> -` now means "back to default". Sessions from before this release are in `default`.
- The session list shows only the active workspace, named in the title bar: `ult ┃ api ┃ 3 sessions`. The app always starts in `default`. `w` is the workspace switcher: `enter` switches, `n` makes one (empty ones stay listed while you are in them), `a` moves a session in from another workspace, `d` sends one to `default`, `D` (twice) dissolves a workspace into `default`, `r` renames it.
- A new session starts in the workspace being shown. The tabs while attached follow the same rule, so `default` has tabs too.
- A session that is blocked in a workspace you are not looking at is flagged in the title bar (`◆ 1 in api`), and the next-session key switches to it.

## [0.1.6] - 2026-11-09

Leaving the scrollback viewer takes you back into the session.

### Fixed

- After the mouse wheel (or `^B [`) opened the scrollback viewer from an attached session, `Esc` left you in the session list and the session had to be reopened. It now goes back into the session.

## [0.1.5] - 2026-11-09

The mouse wheel works while attached, the session list shows the active workspace, and leaving ult leaves the terminal clean. `ult service restart` now picks up a new binary.

### Added

- The session list's title bar shows the workspace of the selected session after `ult`, like `ult ┃ au ┃ 2 sessions`.
- The mouse wheel works while attached in the TUI. It used to reach the shell as arrow keys (`^[[A`). Now the wheel opens the scrollback viewer, unless the program uses the mouse itself (nvim, `claude`), which then gets it. The terminal keeps plain clicks while attached: hold Shift (Option on macOS) to select text, or set `mouse = off` to leave the wheel to the terminal.

### Fixed

- `ult service restart` ran whatever binary the service file named, so after an upgrade `ult doctor` kept reporting the old daemon build. It now rewrites the service file when it points at a different ult, then starts that one.
- Leaving ult no longer leaves pieces of the TUI in your shell. A program that left its alternate screen while attached (a replayed editor, `claude`) dropped the terminal onto the main screen, and the TUI drew there. In the TUI the program's alternate-screen switches are now emulated, so the terminal never leaves it; `ult attach` takes a program that is still in its alternate screen out of it on detach. Detaching also turns off mouse reporting, bracketed paste and the other modes the program set, as tmux does.

## [0.1.4] - 2026-11-09

Editors such as nvim no longer overlap the status bar.

### Fixed

- Editors (nvim, vim) no longer draw under the status bar. A terminal that reports its size in-band (mode 2048) or answers the text-area size query told the program the full height; ult now answers for the reduced size instead.

## [0.1.3] - 2026-11-09

The leader key is now `^B`, so detaching works on a Mac out of the box. Sessions can be grouped into workspaces that show as tabs.

### Added

- Workspaces: a named group of sessions, local and remote together. `ult new --workspace NAME`, `ult workspace <session> <name|->`, a `workspace` field on every session in `ult ls --json` and the protocol (`docs/PROTOCOL.md`). Sessions started from inside a workspace join it.
- A workspaces screen (`w` in the list): every workspace with its sessions, machines, state and last activity; create, add sessions, remove, rename, ungroup, attach and kill from it.
- Tabs: while attached, the status row lists the workspace's running sessions. `^B 1` to `^B 9`, `^B .` and `^B ,` switch between them.

### Changed

- The default leader key is `^B` instead of `^Space`: `^B d` detaches, `^B l` lists, `^B n` makes a new session. macOS uses `^Space` for its input-source shortcut, so detach never reached ult there. Press the leader twice to send `^B` to the program. Keep the old key with `prefix = ctrl-space` in the config; a `prefix` you already set is unchanged.

### Fixed

- `ult attach` ignored the `prefix` setting and always used the default; it now follows the config like the TUI does.

## [0.1.2] - 2026-11-09

Pick a folder instead of typing it: the new-session dialog gets a folder browser that also works for remote machines. Release notes are now structured, and each release publishes a feed for the website.

### Added

- Folder browser in the new-session dialog. Press `^O` on the Directory field to choose from the directories your sessions already use, or browse the machine's folders: `enter` opens a folder, `backspace` goes up, `space` uses the folder you are in, `.` shows hidden folders, `~` goes home. It works for remote machines too; they need ult v0.1.2 as well.
- A `dirs` request in the daemon protocol (`docs/PROTOCOL.md`), also forwarded by `ult bridge` for the GUI.
- Release notes list what changed by section, with install instructions, a download table, the signing key fingerprint and a full-changelog link.
- Each stable release publishes `releases.json` (and `CHANGELOG.md`) to the public repository, so the ulab24.com site can show every release's notes.

### Security

- `dirs` returns folder names only, never files. It accepts absolute or `~` paths, caps a listing at 1000 entries, and is refused for agent session tokens.

## [0.1.1] - 2026-11-09

### Added

- `transparent = on` in the config: the TUI draws no background of its own (base and status bars use the terminal's), so a transparent or blurred terminal shows through.

## [0.1.0] - 2026-11-08

First release. Everything built so far is in this one entry.

- Core: `ult daemon` on a private Unix socket with a single-instance lock; framed protocol with size and depth limits; crash-safe journal (fsynced checksummed records, atomic snapshots, clean-stop marker, scrollback ring with torn-tail repair); sessions on PTYs in their own process group; recovery after `kill -9` or power loss with restart policies `ask`, `auto`, `never`.
- CLI: `new`, `ls`, `attach`, `detach`, `kill`, `resume`, `skip`, `stop`, `version`, `config path|show`, `remote-info`, `mute|unmute`.
- TUI: session list across machines, detail panel, filter, new-session and kill dialogs, help, machines view, recovery view, read-only scrollback viewer with search, attach view with one status row (`^Space d|l|n|[|j`); warm dark and light themes, OSC 11 detection, 16/256/truecolor, `NO_COLOR`; motion with `ULT_MOTION=0` and an ASCII fallback.
- Agents: status (working, blocked, idle, finished) from hooks (Claude Code) or PTY activity; `ult hook`, `ult install-hooks|remove-hooks` (merge, backup, idempotent, `--dry-run`); resume per kind; desktop notifications (notify-send, osascript); `y`/`n` approve when the prompt is recognised.
- Remote machines over the system ssh (`machine NAME = user@host`): merged list, `machine:session` targets, `ult new --machine`, a dropped link never ends a session and recovers by itself.
- Agent-driven sessions: `ult mcp` (eight `ult_*` tools) and `ult spawn|status|read|send|approve|wait|close|revoke|policy`; ownership, depth 3, 8 live children, rate limits, human-attach pause, audit log, enforced in the daemon.
- Hardening: `ult service install|uninstall|status|restart` (systemd user unit, launchd agent), `ult doctor [--json]`, fuzz targets in the gate, soak test with goroutine and fd leak checks, independent review with fixes.
- GUI bridge: `ult bridge` serves all machines to the native GUIs on one private socket (`docs/BRIDGE.md`).
- Release pipeline: `make check` gate, `make build-all` for linux and darwin (amd64, arm64), `install.sh`, workflows `check`, `release` and `scan`.
- Docs: design, plan, user guide, configuration reference, the protocol as built, ADRs, GUI plan.
