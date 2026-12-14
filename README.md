# hq

[![ci](https://github.com/ag237/hq/actions/workflows/ci.yml/badge.svg)](https://github.com/ag237/hq/actions/workflows/ci.yml)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**A project-manager agent for your Claude Code sessions.**

Running several `claude` sessions at once gets hard to track. `hq` puts one long-running `pm` agent in front of them:
you talk to the PM, it starts worker sessions (one tmux window each), checks on them quietly, keeps your issue tracker
current, and pings you only when something needs you. Workers can be parked and revived later, and the whole layout
rebuilds from disk after a reboot.

- **One conversation, many workers.** Ask the PM to work on an issue; it writes the brief and spawns the worker.
- **Built for long-running work.** Workers are ordinary interactive sessions you can attach to, park and revive, not one-shot jobs.
- **Rebuildable.** State lives on disk and in your tracker, so `hq` after a reboot resumes the PM and every active worker.
- **Private by construction.** The app repo holds no personal data; your profile and state live in a separate private repo.

## How it works

```
 you ──► tmux session "hq"
          ├─ window pm        claude --agent pm      reads the tracker, dispatches, reviews, briefs you
          ├─ window ISSUE-1   claude (ops worker)    runs in your working dir, no worktree
          ├─ window ISSUE-2   claude (worktree)      own git worktree + branch, ends in a PR
          └─ ...
 board.tsv   issue  repo  cwd  uuid  status  updated     (what the PM and `hq up` rebuild from)
 state repo  profiles/<name>/  state/<host>/            (private; pushed by bin/sync)
```

The PM never edits your repos. It delegates, tracks status in the issue tracker, and never merges: you merge.
Workers message the PM when done or blocked (`SendMessage`), and the PM answers or escalates to you.

## Requirements
Linux, macOS or WSL with `bash`, `git`, `tmux`, `python3` and the [`claude` CLI](https://docs.claude.com/en/docs/claude-code). `hq doctor` checks. Native Windows needs WSL.

## Quick start
```
git clone https://github.com/ag237/hq ~/work/hq     # any dedicated directory; its PARENT is the working dir (or pass --workdir)
~/work/hq/bin/hq init --name work --team ENG --state-repo ~/work/hq-state --remote <private repo URL>
$EDITOR ~/work/hq-state/profiles/work/pm-profile.md  # fill every CHANGEME: tracker, risky systems, PR flow, repo map
hq config && hq
```
Then tell the PM what to work on: "Work on ENG-123".

`hq init` checks requirements, creates a profile from `profiles/_template` (it asks how the PM should address you and for an
example issue id when run in a terminal and the flags `--user-name` / `--issue-example` are missing; without a terminal it uses
defaults), writes `~/.config/hq/env`, links `hq` into
`~/.local/bin`, and renders the config into `<workdir>/.claude/`. It refuses to use `$HOME` itself as the working
directory, because that would overwrite your global `~/.claude`. No access to the git host (for example a locked-down
work machine)? Download an archive of the repo (the GitHub "Download ZIP" or a `git archive` tarball), move it over and extract it instead of cloning.

## Daily use
```
hq                  build or resume everything, then attach to tmux session `hq`
hq status           board next to live tmux windows
hq park ISSUE       close the window, keep the session (not resumed on rebuild)
hq revive ISSUE     reopen by EXACT board id, conversation resumed (remote worker: sends a follow-up request)
hq find <term>      search board, briefs and old transcripts (any session, even ones from before hq)
hq adopt <uuid> ISSUE [cwd]   put an existing session on the board as parked (warns if it later moved to another directory)
hq config           re-render the PM agent, commands and settings after editing claude/ or a profile
hq doctor | init | down | autostart on|off|status|show
```
PM slash commands: `/dispatch /park /revive /standup /review /checkin /eod`. The PM runs `/checkin` on a loop and
pushes a phone notification (the `PushNotification` tool) only for blocked, stuck or gone workers and PRs ready to merge.

To restart the PM after changing its instructions: detach (`ctrl+b d`, or your tmux prefix), `hq down`, then `hq`.

## Workers
- `spawn-worker --ops ISSUE "<brief>"`: runs in the working dir, no worktree. For sysadmin, IaC and diagnosis.
- `spawn-worker <repo> ISSUE "<brief>"`: own worktree at `hq/worktrees/<repo>/<ISSUE>` on a branch named after the issue (or per `HQ_BRANCH_TEMPLATE` / `--branch`, see "Worker instructions"), ends in a PR.
- `spawn-worker --remote NAME ISSUE "<brief>"`: a **remote worker**, an external agent on another machine. Board row only (repo column `@NAME`), no tmux window. See "Remote workers" below.
- `--read-only` on either: investigation only. `--plan`: start in plan mode on the `opusplan` model (opus plans, sonnet executes); first start only, so a resumed worker doesn't re-enter plan mode.
- **Models:** `HQ_PM_MODEL` / `HQ_WORKER_MODEL` in `profile.env` (aliases like `opus`/`sonnet` or full IDs; empty = Claude Code's default). `spawn-worker --model <m>` pins one worker and is remembered across restarts. Restart the PM to pick up a change.
- **Board states:** `active` (resumed on rebuild), `parked` (window closed, session kept), `done` (worktree removed, session kept, still revivable).
- `reap-worker ISSUE [--force] [--delete-remote]` finishes a worker: removes the worktree and its branch, closes the window, marks the row `done`. See "Worker instructions" for what it does with remote branches.
- Background subagents are used only for quick read-only lookups; they die with the PM.

**Where a worktree starts.** A new branch starts from the remote's default branch as just fetched, never from what the local checkout has. hq asks `origin` which branch that is; if it gets no answer it takes `origin/HEAD`, `origin/main` or `origin/master` from the clone. `spawn-worker` and `hq revive` print the base and commit. A branch that already exists is checked out as it is (with a note if it is behind). If the fetch fails the worktree is still created, with a warning that the base may be old; a repo without an `origin` starts from its local `HEAD`, with a note. git cannot prompt during this, and each network step is limited to `HQ_GIT_TIMEOUT` seconds (default 60).

## Worker instructions and branch names
**Layers.** `spawn-worker` writes the worker's brief (`{{STATE}}/briefs/<ISSUE>.md`, which the worker is told to read) by stacking these layers, in this order. Layers 1 to 3 are rendered with the same `{{VAR}}` placeholders (`{{TEAM}}`, `{{USER_NAME}}`, `{{HOME_DIR}}`, `{{MEMORY_DIR}}`, `{{STATE}}`, `{{HQ_DIR}}`, `{{HQ_BIN}}`, `{{ISSUE_EXAMPLE}}`, `{{PROFILE}}`):

1. `worker-brief.md` in this repo: the built-in base rules (scope, never merge, secrets, checkpoints, done format, no attribution lines).
2. `profiles/<name>/worker-extra.md`: your environment's rules (cluster access, secrets conventions, PR flow, branch conventions). Optional.
3. `profiles/<name>/repos/<repo>.md`: rules for one repo, added only for a worktree worker on that repo (never for `--ops` workers). Optional. Use it for that repo's validation steps, branch or commit conventions and blast radius.
4. The assignment: the mode block (ops or worktree, plus `--plan`) and the PM's brief for this issue.
5. `--read-only`, when given, is stated last and overrides everything above it.

**Which layer wins:** the later one. Each layer may add to, or in plain words override, an earlier one ("this repo squash-merges", "branch names look like ..."). The repo layer is introduced with a line saying it wins over the general rules. A profile cannot remove the base rules, but it can say they do not apply; there is deliberately no second copy of the base to edit. A profile with none of the optional files gets exactly the brief it always did.

**Branch names.** A worktree worker's branch is, in order of precedence: `spawn-worker --branch NAME`, then `HQ_BRANCH_TEMPLATE` in the profile's `profile.env`, then the lowercased issue id. The template may use `{{ISSUE}}` (as given) and `{{issue_lower}}`, for example `HQ_BRANCH_TEMPLATE='jdoe/{{issue_lower}}'`. Use `--branch` when the tracker supplies a name per issue (Linear shows one on each issue). The result must be a valid git branch name (letters, digits, `. _ - /`). The branch is stated in the worker's brief and **recorded as an optional 7th column of `board.tsv`**; rows without it (older rows, `--ops`, adopted and remote rows) use the lowercased issue id. Do not ask a worker to create a differently named branch: it ends up with two, and one is left behind.

**What `reap-worker` cleans up.** It removes the worktree and the recorded branch. If the repo has an `origin`, it also fetches and:
- deletes `origin/<branch>` when git can prove it merged (its tip is an ancestor of the remote's default branch, found as described under "Where a worktree starts"), or when you pass `--delete-remote`;
- otherwise leaves it and prints the command (a squash or rebase merge cannot be proven, so check that the PR is merged and re-run `reap-worker ISSUE --delete-remote`: it is safe to re-run on a `done` row);
- warns, and never deletes, about other local or `origin/*` branches whose name mentions the issue id (matched on word boundaries, so `ABC-1` does not match `abc-12`), and about a worktree that was on a different branch than the one recorded.
A fetch or push failure only warns. A repo without an `origin` gets none of the remote steps.

## Remote workers
A remote worker is an agent that runs somewhere else and takes work from the tracker. hq hands it an issue, supervises it and reviews its PR the same way as a local worker, but it has no tmux window or worktree.
- **Config** (private profile): `profiles/<name>/remotes/<remote>.env` with `REMOTE_URL`, `REMOTE_SSH`, `REMOTE_STATUS_CMD`, `REMOTE_LABEL` and optionally `REMOTE_SECRET_FILE` (default `~/.config/hq/remotes/<remote>.secret`, mode 600, no trailing newline). See `profiles/_template/remotes/example.env.sample`. Keep real URLs, hosts and secrets out of this repo.
- **Hand-over:** the PM posts a tracker comment `[PM] brief nonce=<nonce> mode=<start|followup>` (brief below), then `remote-task --nonce <nonce> ISSUE start|followup` sends one HMAC-signed POST. `remote-task --new-nonce` makes a nonce. The body is `{"issue","mode","nonce"}`; headers are `X-Request-ID: <ISSUE>-<epoch>`, `X-Webhook-Timestamp`, and `X-Webhook-Signature-V2` = hex HMAC-SHA256 of `<timestamp>.<raw body>`. The secret is read from the file inside the process and never appears in argv or the environment. Each retry is re-signed with a fresh timestamp. The request is always sent directly, ignoring `HTTP(S)_PROXY`. Exit codes: 0 accepted/duplicate, 3 rejected (404), 4 rate-limited (429), 5 no connection, 6 gated (200 `status=ignored`: no run started).
- **Supervision:** `remote-status ISSUE` runs `REMOTE_STATUS_CMD status <request-id>` over ssh and prints one JSON line (keys `request_id`, `session_id`, `state` = none, working, stuck, finished or errored, `started`, `ended`, `end_reason`, `last_activity`, `last_activity_desc`, `tools`, `tokens`; times are ISO-8601 UTC or null). `remote-status --recent NAME` lists recent runs. The remote replies in the tracker with a first line `[LABEL] DONE <ISSUE> <PR url|none> nonce=<nonce>` (or `QUESTION`, `BLOCKED`, `CHECKPOINT`), carrying the nonce of the brief it worked on. Nonces are single-use (32 lowercase hex): `remote-task` records each nonce with its request id in `nonces.tsv` and never sends a second request id for one nonce, because `X-Request-ID` is not signed.
- **Board:** `ISSUE  @name  -  <last request id>  active|parked|done`. `hq up` skips these rows; `hq revive ISSUE --nonce N` sends a follow-up (post the `[PM] ... mode=followup` comment first; without `--nonce` it sends nothing and says so) (a run cannot be resumed or messaged: each request starts a new run); `hq park` and `reap-worker` only change the row and never stop the remote; `hq status` lists them as `remote:<name>`.

## Profiles, and the two repos
A **profile** is what differs between environments: the tracker and team key, your repo map, which systems are risky,
the PR flow, extra worker rules, and the extra permissions the PM gets (such as tracker MCP tools). It lives in
`profiles/<name>/` (`profile.env`, `pm-profile.md`, `worker-extra.md`, `settings.json`, and optionally `repos/<repo>.md` and `remotes/`); start from `profiles/_template`.

- **This repo is the app**: scripts, generic agent and command templates, and the profile template. It contains nothing about you, your employer or your tracker.
- **Your state repo is private and separate** (`--state-repo DIR`, a sibling directory, not a submodule): `profiles/<name>/` and `state/<hostname>/` (board, briefs, logs, session ids, per-worker model pins). `bin/sync` commits and pushes only that repo, to the origin you gave with `--remote`.
- Without `--state-repo`, the profile goes to `~/.config/hq/profiles/` and state to `~/.local/state/hq`, with sync off: nothing is backed up and nothing leaves the machine.
- Use one state repo per environment (for example personal and work), each with its own private origin. Only put work data in a repo your employer allows.

Local config is `~/.config/hq/env`: `HQ_PROFILE`, `HQ_WORKDIR`, `HQ_PROFILES_DIR`, `HQ_STATE_DIR`, `HQ_SYNC=on|off`, `HQ_GIT_TIMEOUT` (see "Where a worktree starts"). Profiles are looked up in
`HQ_PROFILES_DIR`, then `~/.config/hq/profiles/`, then this repo's `profiles/`.

## After a reboot
Run `hq`. It resumes the PM by its pinned session id, resumes every `active` worker (a fresh, re-briefed session if the
transcript is gone), and re-arms `/standup` and `/loop /checkin`. `hq autostart on` does this at login: a systemd user
unit on Linux/WSL, a launchd agent on macOS. Background processes a worker was running do not survive a reboot; its conversation does.

## Backup and sync
`bin/sync` commits and pushes the state repo (never forced; one pull-rebase retry; exit 2 means a human is needed). The PM
runs it from `/checkin` and `/eod`. It refuses to run if the state lives inside this app repo, refuses to commit anything
that looks like a credential, and `HQ_SYNC=off` disables it. Authentication is whatever git already uses on that machine.
`hq init --remote` and `hq doctor` (when `HQ_SYNC=on`) check that git can push to the origin without a prompt, using `git ls-remote`
and a `git push --dry-run` of a throwaway commit, so nothing is ever pushed to test it. If that fails, fix git's credentials first:
`gh auth setup-git` for GitHub over HTTPS, a credential helper for other HTTPS hosts, or an ssh key that is usable without a
passphrase prompt (loaded in `ssh-agent`).

## macOS (zsh)
Your login shell doesn't matter: every script starts with `#!/usr/bin/env bash`, so zsh just launches them.
- `brew install tmux git python3` (macOS already has `uuidgen`). `hq doctor` shows what's missing.
- Network timeouts (the push check in `hq doctor`/`hq init`, `bin/sync`, the worktree fetch) use `timeout` or `gtimeout` if present and a built-in bash fallback otherwise, so `brew install coreutils` is optional.
- The scripts avoid bash 4 features and GNU-only tools; CI runs the full test suite on macOS with its stock bash 3.2.
- Add `~/.local/bin` to your PATH for plain `hq`: `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && exec zsh`.
- Clone into a dedicated directory such as `~/work/hq`, not into `~`.
- `hq autostart on` writes a launchd agent (`~/Library/LaunchAgents/net.hq.up.plist`). launchd starts agents with a minimal
  environment, so the agent sets a fixed `PATH` (`~/.local/bin`, `/opt/homebrew/bin`, `/usr/local/bin`, the system dirs) instead
  of copying yours. If `tmux`, `git`, `python3` or `claude` live elsewhere, `autostart on` says so and prints the line to add to
  `~/.config/hq/env` (for example `PATH="$PATH:/some/dir"`; hq sources that file on every start). Output of a start at login goes to
  `~/Library/Logs/hq/autostart.log`. `hq autostart show` prints the agent without installing it. The generated plist is checked
  with Python's `plistlib` in the tests, but loading it with `launchctl` is not yet tested on a real Mac.

## Security and development
hq starts agents that can run commands, so read [SECURITY.md](SECURITY.md) for what it does and does not protect.
- `tests/lint.sh`: shellcheck (and gitleaks if installed), bash 3.2/macOS portability, credential and personal-data scan of the tree and history, workflow pinning. An optional machine-local `~/.config/hq/denylist` (one regex per line: your names, hosts, internal domains) is checked too and never committed.
- `tests/run.sh`: end-to-end tests in a sandbox (fake HOME, private tmux server, stub `claude`, local bare remote). Safe to run anywhere.
- `tests/secrets.sh`: secret-disclosure tests: the credential patterns, proof that environment secrets never reach files, process args, tmux, output or the synced remote, and that sync and lint never print a secret they find.
- `tests/policy.sh`: the permission allowlist stays small and read-only, input validators reject hostile input (fuzzed, per locale), LF line endings.
- `git config core.hooksPath hooks` runs all four before every push. CI runs them on Linux and macOS, plus gitleaks, actionlint and zizmor.
- Contributing: [CONTRIBUTING.md](CONTRIBUTING.md). History: [CHANGELOG.md](CHANGELOG.md). Design notes and lessons learned: [PORTING.md](PORTING.md).

## Layout
`bin/` scripts · `claude/` generic PM agent, commands and settings (templates with `{{placeholders}}`) ·
`profiles/_template/` start of a profile · `systemd/` autostart unit · `tests/` · `worktrees/` per machine, gitignored.

`<workdir>/.claude/{agents,commands,settings.json}` are generated: edit `claude/` or your profile, then `hq config`. The PM re-reads its instructions only when restarted.

## Testing tmux code
Use a private server and clean up by socket: `env -u TMUX HQ_SOCKET=hqtest ...`, then `tmux -L hqtest kill-server`. Never `kill-server` on the default socket.

## License
[MIT](LICENSE)
