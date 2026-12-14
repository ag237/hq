# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions are not yet tagged.

## [Unreleased]

### Added
- Worker instructions in layers: base `worker-brief.md`, profile `worker-extra.md`, and now per-repo `profiles/<name>/repos/<repo>.md` for worktree workers. Documented in the README (order, later layers win).
- `HQ_BRANCH_TEMPLATE` (profile) and `spawn-worker --branch NAME`; the branch is recorded as an optional 7th `board.tsv` column (older rows keep working and fall back to the lowercased issue id). `hq revive` recreates a missing worktree on the recorded branch.
- `reap-worker` deletes the remote branch when git can prove it merged, or with `--delete-remote`, warns about other local/remote branches that mention the issue id, and can be re-run on a `done` row.
- Built-in pure-bash timeout when neither `timeout` nor `gtimeout` exists (stock macOS), used by the push check and `bin/sync`; the push check also sets an ssh `ConnectTimeout`.
- Remote workers: `spawn-worker --remote NAME`, `bin/remote-task` (HMAC-signed POST, nonce, re-signed retries), `bin/remote-status` (ssh status query), `@NAME` board rows handled by `hq up/status/park/revive` and `reap-worker`, profile files `remotes/NAME.env`, and remote-aware `/dispatch`, `/checkin`, `/review`, `/park`, `/revive`.
- `hq autostart show [launchd|systemd]` prints the autostart unit without installing it.
- `hq init --issue-example`, `--prompt`; `hq init` asks for the user name and example issue id when run in a terminal.
- `hq init --remote` and `hq doctor` (with `HQ_SYNC=on`) check that git can push to origin without a prompt (`ls-remote` plus a
  `push --dry-run`; never pushes). `bin/sync` prints the same diagnosis when it exits 2.
- `hq adopt` warns when the session later moved to a different directory than the one it started in.
- `/checkin` overwrites a one-line `heartbeat` in the state dir (kept untracked by `bin/sync`, so no commits) and `hq status` shows it with its age.
- `/checkin` sends one push when a worker has waited on you for over 60 minutes (plan approval, permission prompt, question), deduplicated via the day's log; none for workers idle after a reported DONE.

### Changed
- `hq init` cleans an unusable default user name (an apostrophe in `git config user.name` or `$USER`, as in O'Brien) instead of exiting 2; an explicit `--user-name` is still validated. An invalid name typed at the prompt is asked again.
- The macOS launchd agent logs to `~/Library/Logs/hq/autostart.log` and uses a fixed `PATH` (extend it in `~/.config/hq/env`)
  instead of the `PATH` at the time `hq autostart on` ran. `autostart on` warns about tools it would not find.
- The profile template allows the Linear tools under both `mcp__linear-server__*` and `mcp__claude_ai_Linear__*`, and its Backup
  line no longer claims the app repo is what `bin/sync` pushes.
- `profile.env` values written by `hq init` are validated and quoted (a name with a space no longer breaks sourcing).

### Removed
- The six `git -C * ...` allow rules from `claude/settings.json`: Claude Code warns about a `*` ahead of the last word, and a `*`
  mixed with a trailing `:*` never matches. `tests/policy.sh` now rejects both shapes.

### Fixed
- A new worktree worker could start from an old commit or another branch: without `origin/HEAD`, hq used the local `HEAD`, and a failed fetch was silent. A new branch now starts from the remote's default branch (asked of the remote, so a missing or out-of-date `origin/HEAD` does not matter), and the base and commit are printed. A failed or hung fetch warns and still creates the worktree (no prompts; `HQ_GIT_TIMEOUT`, default 60s). An existing branch is not moved, with a note if it is behind. `reap-worker` finds the default branch the same way, and the `--ops` brief's `git worktree add` now names a base.

## [0.1.0] - 2026-11-22

First public snapshot.

### Added
- `hq` launcher: `up` (default), `init`, `doctor`, `config`, `status`, `down`, `park`, `revive`, `find`, `adopt`, `autostart on|off|status`.
- Long-running `pm` agent and slash commands `/dispatch /park /revive /standup /review /checkin /eod`.
- Workers as independent `claude` sessions in tmux windows with pinned session ids: ops workers (no worktree) and worktree workers (own branch, ends in a PR), `--read-only`.
- Rebuild after reboot: the PM and every `active` worker are resumed from the board; `park`/`revive`/`done` keep session ids so old sessions can be brought back; `hq find` and `hq adopt` pull in sessions that predate hq.
- Models: `HQ_PM_MODEL` / `HQ_WORKER_MODEL` in the profile, `spawn-worker --model` (remembered per worker), `spawn-worker --plan` (plan mode on `opusplan`).
- Profiles (`profiles/_template`) with `{{placeholders}}`, including `{{USER_NAME}}`; `hq init` creates one locally.
- Separate private state repo (`hq init --state-repo DIR --remote URL`) and `bin/sync`, which commits and pushes only that repo and never forces.
- Folder-trust handling for new worktrees (`bin/trust-path`), systemd user unit and launchd agent for autostart.
- Quiet check-ins via the `PushNotification` tool.
- Tests: `tests/lint.sh`, `tests/run.sh` (sandboxed end-to-end), `tests/secrets.sh` (secret disclosure), `tests/policy.sh` (allowlist and input fuzzing); CI on Linux and macOS with gitleaks, actionlint and zizmor.
- `SECURITY.md`, `CONTRIBUTING.md`, MIT license, Dependabot for workflow actions, pre-push hook.

### Security
- Issue ids, repo names and session ids are validated and shell-quoted before reaching paths, branch names or tmux commands.
- Template values are escaped when rendered; `bin/sync` refuses to commit credential-shaped changes; lint output never prints a matched secret.
- State directory is owner-only (`700`); the generated permission allowlist is small and read-only (`git branch` limited to `--list` and `--show-current`), enforced by tests.

### Fixed
- Scripts run on bash 3.2 and BSD tools (no `readlink -f`, `flock`, `date -Is`; portable locking).
