<div align="center">

# WIP-WALL

Your assigned GitLab issues and merge requests, docked beside the transcript as a Claude Code mod.

<p>
<img alt="Claude Code mod" src="https://img.shields.io/badge/Claude_Code-mod-D97757?style=flat&logo=claude&logoColor=white">
<img alt="macOS" src="https://img.shields.io/badge/macOS-Ghostty%20%7C%20iTerm2-6e7681?style=flat&logo=apple&logoColor=white">
<img alt="GitLab" src="https://img.shields.io/badge/GitLab-glab-FC6D26?style=flat&logo=gitlab&logoColor=white">
</p>

<table>
<tr>
<td align="center"><img src="docs/pane.png" width="380" alt="The WIP-WALL pane showing sample cards: Working, Mentions, Requests and a project section"></td>
<td width="24"></td>
<td align="center"><img src="docs/pane-compact.png" width="380" alt="The same pane after pressing [c]: one line per card"></td>
</tr>
<tr>
<td align="center"><sub><b>Cards</b> (default)</sub></td>
<td></td>
<td align="center"><sub><b>Compact</b> (press <code>[c]</code>)</sub></td>
</tr>
</table>

</div>

Every card is an issue coloured by its `Status::` label, with its merge request, pipeline and review state under the title. Press a card and Claude opens in your local clone of that project: in a new terminal window, a tab or a split, or right where you are. Press a card whose Claude is still running and it comes to the front; press one whose Claude has exited and the same session resumes.

## Highlights

| | |
| --- | --- |
| **Working** | Cards with an open window or tab, plus the card of the session you are in, sit at the top whatever the filters say. |
| **Mentions** | Pending `mentioned` and `directly_addressed` to-dos, so nobody waits on you unseen. |
| **Requests** | Merge requests waiting for your review: unreviewed, review started or unapproved. |
| **MR state** | Pipeline, approvals, conflicts, open threads, stale and blocked, as one coloured line per merge request. |
| **Branches** | `↓` marks an issue that already has a local branch named after it. |
| **Filters** | Project, repo, status, last update, and a `Sort` row: `default` order (by status) or `latest` first. |
| **Dismiss** | `✕` hides a card until it next changes. |
| **Themes** | Seven themes on `[t]` in the terminal, each checked for readable contrast. The desktop app uses its own colours, light or dark. |

## Setup

Do these in order.

1. **Check the requirements.**
   - macOS with [Ghostty](https://ghostty.org) or [iTerm2](https://iterm2.com) (other terminals do not work). The terminal is picked from `WIP_WALL_TERMINAL` (`ghostty` or `iterm2`), else the one saved with `/wip-wall setup terminal ghostty|iterm2|auto`, else iTerm2 when `LC_TERMINAL` is `iTerm2` or `TERM_PROGRAM` is `iTerm.app`, else Ghostty. Inside tmux set `WIP_WALL_TERMINAL` if you use iTerm2.
   - Claude Code with mod support (tested on 2.1.311)
   - [`glab`](https://gitlab.com/gitlab-org/cli): `brew install glab`
   - your project clones under one folder (see Where your clones live)
2. **Log in to GitLab.** `glab auth login`. For a self-hosted GitLab, log in to that host.
3. **Get the code and install the mod.**
   ```sh
   git clone https://github.com/klaokamol/wip-wall.git
   cd wip-wall
   ./wip-wall.sh
   ```
   By hand instead of `wip-wall.sh`, from inside the clone:
   ```sh
   claude plugin marketplace add "$PWD"
   claude plugin install wip-wall@wip-wall-local
   ```
4. **Restart `claude`** (or run `/reload-plugins`). The pane does not open by itself until a clone folder is set (step 7); run `/wip-wall` to open it. After that it opens only in sessions started inside that folder, and `/wip-wall` opens it anywhere. Until `glab`, GitLab login and the clone folder all pass, the pane shows only the setup checklist: no filters, no cards, and nothing is fetched from GitLab or scanned on disk. These three are checked again on every `/wip-wall`.
5. **Run `/wip-wall setup`.** The pane shows a checklist: `glab` found, GitLab login, your terminal installed, terminal control allowed, and your clone folder with how many clones it matched. Each line that fails says what to run. If `GitLab login` says `no host`, run `/wip-wall setup host <host>` (a bare host such as `gitlab.example.com`), which saves it and checks again.
6. **Allow terminal control.** If your terminal is running during step 5, macOS may ask whether your terminal may control it: allow it. If it is not running, macOS asks on the first card you open.
7. **Set the clone folder.** Run `/wip-wall setup ~/path/to/clones` (the folder that holds your work clones; the choice is remembered). `Clone folder` turns ✓ and shows how many clones matched. Pick the narrowest folder that holds them: a wider one scans more and opens the pane in sessions that have nothing to do with GitLab.
8. **Press `[done]`, then run `/wip-wall`.** `[done]` appears once the three checks pass. Your real issues, merge requests and mentions load (running `/wip-wall setup <folder>` that fixes the last failing check loads them straight away). Ghostty rows only warn: they never block the pane.
9. **Press a card** to open Claude in its clone (see Opening a card).

`/wip-wall mock` shows sample cards instead and fetches nothing, so you can look around once the mod is installed (after step 4).

Later: `./wip-wall.sh uninstall` removes the mod. Update with `./wip-wall.sh update` from the clone (it runs `git pull --ff-only`, then removes and installs the mod again, so a new version is picked up even though `plugin.json` keeps one version number), then restart `claude` or run `/reload-plugins`. Your clone folder, theme and view settings are kept in the plugin store, not in the install, so they survive it. To try it for one session without installing: `claude --plugin-dir /path/to/wip-wall`.

## Using the pane

### Opening a card

Press a card's title. Its last row becomes a chooser:

```
open: [window] [tab] [split] [here] [×]
```

| Place | What happens |
| --- | --- |
| `window` | A new terminal window in the card's clone. |
| `tab` | A new tab in the front window. |
| `split` | A split to the right of the focused terminal, in the front window's selected tab. |
| `here` | Only when this session is already in that clone: the card's link goes into your prompt (or `/resume <id>` when the card has a saved session). |

The places always read `here`, `split`, `tab`, `window`; the last one you chose is drawn bold. A new Claude starts with the card's link typed into the prompt and not submitted; you press Enter yourself.

### Markers

`[i]` in the header shows this legend under it.

| Marker | Meaning |
| --- | --- |
| `○` | No session yet |
| `◎` | A saved session you can resume |
| `◉` | Claude is open in a window or tab |
| `●` | The session you are in (it pulses) |

A Claude you started by hand on a branch named after an issue claims that card, so other panes show it in Working. A card you pressed `[here]` is never taken over by the branch.

### Header

| Button | What it does |
| --- | --- |
| `[i]` | Show or hide the marker legend |
| `[c]` | One line per card instead of boxes |
| `[t]` | Cycle themes: `catppuccin`, `neon`, `tokyo-night`, `rose-pine`, `gruvbox`, `cyberpunk`, `latte` (terminal only) |
| age (`[1m ago]`) | When the board was fetched; press it to refresh |

Working, Mentions, Requests and every project section fold with their `[hide]` / `[show]`. Only one session shows the pane at a time: a second Claude started by hand in a split stays bare, and `/wip-wall` there opens a pane anyway.

### Commands

| Command | What it does |
| --- | --- |
| `/wip-wall` | Open and refresh the pane |
| `/wip-wall setup [folder]` | Check this machine and, with a folder, choose where your clones live |
| `/wip-wall mock` | Show sample cards, fetch nothing |

## Where your clones live

WIP-WALL searches one folder for git clones up to three folders below it (`root/group/subgroup/repo`; `node_modules` is skipped) and matches each clone's `origin` remote to a GitLab project. It uses the first of these that is set:

1. `$WIP_WALL_ROOT`
2. the folder you chose with `/wip-wall setup <folder>`

There is no default: until one is set, the pane says `clone root or sessions folder unknown` and the checklist shows `Clone folder` as ✗.

Folder names do not matter: a clone is found by its remote url, so a project whose clone is missing, or whose remote could not be read, gets a "No local clone" toast instead of opening in the wrong repository.

## Settings

| Variable | Default |
| --- | --- |
| `WIP_WALL_GLAB` | `glab` on `PATH` (also looks in `/opt/homebrew/bin` and `/usr/local/bin`) |
| `WIP_WALL_HOST` | the host chosen with `/wip-wall setup host <host>`, then `GITLAB_HOST`, then `glab config get host` |
| `WIP_WALL_ROOT` | the folder chosen with `/wip-wall setup <folder>`; no other default |

`WIP_WALL_ROOT` wins over a chosen folder, which suits a shell profile.

<details>
<summary><strong>Permissions</strong>: what it reads, runs and stores</summary>

<br>

WIP-WALL is a mod: it runs inside your Claude Code session with your own rights and asks for none of its own.

**GitLab (read only).** It calls `glab api` with your `glab` login, so it can see exactly what your account can see. It reads your assigned issues, your assigned merge requests and the merge requests waiting for your review (two GraphQL queries, including pipeline, approvals and recent notes) and your pending `mentioned` and `directly_addressed` to-dos. It never writes to GitLab: no comments, no label changes, no to-do changes. It talks only to your configured GitLab host.

**Your machine.**

- `find` under the clone root (depth 4) for `.git` folders, and `git` to read each clone's `origin` url and local branch names. No file contents are read. After every prompt you submit it runs one `git branch` in the session's folder, to follow a branch switch.
- `find` and `stat` under `~/.claude/projects` for the names and times of saved session transcripts, `ps` to see which Claude session ids are running, and Claude Code's own `sessions/<pid>.json` files to match a running `claude` to its session id, so a card knows whether its session is open or resumable.
- `osascript` to open or focus Ghostty or iTerm2 windows and tabs, and `open` to show a link in your browser (http and https only). The first use triggers a macOS Automation prompt. `/wip-wall setup` also asks your terminal its name, only when it is already running, to check that control is allowed; it never starts it. It also runs `glab auth status` to check your login.

**Claude sessions it starts.** Pressing a card runs `claude --session-id <id>` in the card's clone, with the card's url typed into the prompt (or `/resume <old id>` when the card already had a session). You press Enter yourself; nothing is submitted for you. The new session has your normal Claude Code permissions. For a mention, the typed url comes from whoever mentioned you, so treat it as you would any link a colleague sends before pressing Enter.

**What it stores.** Claude Code keeps, across sessions, which cards you dismissed, which Claude session belongs to which card, which session currently shows the pane, your pane choices (theme, where to open, folds, the legend, compact rows, sort), the clone folder and GitLab host you chose in setup and a cache of the last board (card titles, labels, branches) so the pane draws before the first refresh. It writes nothing else to disk and sends nothing anywhere except the GitLab requests above.

</details>

<details>
<summary><strong>Troubleshooting</strong></summary>

<br>

| What you see | Fix |
| --- | --- |
| `glab not found` | `brew install glab`, or set `WIP_WALL_GLAB` to its path |
| `GitLab host unknown` | `glab auth login`, run `/wip-wall setup host <host>`, or set `WIP_WALL_HOST` |
| `clone root or sessions folder unknown` | none of the default folders exist: run `/wip-wall setup ~/path/to/clones`, or set `WIP_WALL_ROOT` |
| `No local clone of <project> under <root>` | clone the project under that root; if you moved or renamed it on GitLab, run `git remote set-url origin <new url>` in the clone |
| Pane is blank | run `/wip-wall`; if it stays blank, run `claude --debug` and look for a `wip-wall:` line |
| A card will not open | check `glab auth status` and that your terminal may be controlled (System Settings, Privacy and Security, Automation) |
| Board looks old | the age button in the header shows when it was fetched; press it to refresh |

</details>

## Development

```sh
claude plugin validate .                        # manifest, hooks and the state contract
claude plugin test .                            # every *.test.ts / *.test.tsx under the folder
npx -y -p typescript@5.9.3 tsc --noEmit -p .    # typecheck; must print nothing
claude --plugin-dir .                           # load the mod for one session
```

`CLAUDE.md` describes the architecture and the engine's gotchas.

## License

MIT, see `LICENSE`.
