# Accounts, data, and recovery

[Back to the README](../README.md)

## Connect and switch accounts

- **GitHub.com.** Run `gh auth login` for each account. Review Desk follows the CLI’s active account until you select one in the dashboard.
- **GitLab.com or self-managed GitLab.** Run `glab auth login` for GitLab.com or `glab auth login --hostname git.example.com` for a self-managed instance. The GitLab CLI supports one account per host, shown as `username@host`. If there’s no GitHub.com sign-in, Review Desk starts with the first signed-in GitLab account.

Switch accounts from the sidebar account menu, **Settings → GitHub & GitLab**, or the command palette. Review Desk remembers your selection independently of `gh auth switch`. Queues, drafts, notes, actions, AI results, and history are scoped to each account.

An action already being sent finishes before the switch. Queued actions for the previous account stay saved and resume when you switch back. AI runs and history imports already in progress finish under the account that started them. Notifications, badges, and automatic reviews follow the active account. A tab on another account can still show its data and change local triage. Switch back to that account before sending reviews, editing review drafts, or starting AI tasks.

### GitLab review behavior

- **Discovery.** MRs appear in the inbox and My PRs through review requests, assignments, authorship, and mentions from GitLab to-do items. Add MRs you’ve only commented on manually if they don’t appear. GitLab keeps reviewers listed after their review. Review Desk uses activity since the request to decide when they’ve responded.
- **Drafts and approvals.** Review comments are GitLab draft notes. Finishing publishes them with the summary and any drafts you began in GitLab. Replies post immediately. Approvals target the commit you reviewed, and GitLab rejects them if the head has moved.
- **Request changes.** GitLab 19.2 or later supports this verdict in the Finish sheet. On older instances, use **Comment** and spell out the changes you need.
- **Viewed files and CI.** Review Desk stores viewed state locally and resets it when a file’s diff changes. CI displays jobs from the head pipeline. Review Desk polls running pipelines to catch updates that don’t change an MR’s update time.
- **Self-managed instances.** Requests use the host’s `glab` configuration, including custom ports, HTTP, separate API hosts, private CAs, and client certificates. Instances served under a path also work when the configured API endpoint includes that path.

## Activity and recovery

Open **Activity** from the status bar or command palette to inspect queued writes, saved content, links, and recovery options. GitHub actions are saved to a SQLite outbox before the editor closes. A queued review is read-only across tabs. An inbox review advances when the queue accepts it, and a standalone PR stays open.

Queued actions continue when you close the browser and keep the server running. After a server restart, unsent actions resume and interrupted actions are checked. The worker checks the account and reviewed commit, honors rate limits, and checkpoints confirmed steps. If a request might have reached the forge and its result can’t be verified, Activity marks it **Unconfirmed** for you to inspect.

Cancel a queued action from Activity before sending starts. Cleaning up a partial GitHub pending review requires confirmation and preserves its GitHub content before restoring the local draft. Replies attached to a GitHub pending review are labeled as pending. Viewed-file updates sync in the background and report failures in Activity.

## Credentials and local access

Review Desk uses `gh api` and `glab api` with saved CLI sign-ins. For an explicitly selected GitHub account, the server reads its token with `gh auth token --user` and passes it to the CLI, keeping it in memory for up to a minute. The browser receives no forge credentials. For GitLab, `glab` handles the token, and Review Desk checks the sign-in around reads and before writes.

GitLab requests run with an explicit host from a private empty directory. Review Desk ignores environment overrides for forge credentials and endpoints. Automatically generated GitLab posts suppress quick actions.

The server binds to `127.0.0.1`, checks hosts and origins, and requires a per-launch session token for writes. Markdown blocks raw HTML and remote images, pages block framing, and error messages redact tokens and keys. The UI shows who will post each action. [Automatic AI posting](ai-reviews.md#post-findings-to-the-pr) is opt-in.

## Find and back up your data

The active folder appears in **Settings → Data & privacy**. It contains cached PRs, notes, drafts, actions, receipts, triage, AI results, and history in SQLite. Notes and drafts are stored unencrypted.

| Platform | Default folder                                                     |
| -------- | ------------------------------------------------------------------ |
| macOS    | `~/Library/Application Support/Review Desk`                        |
| Linux    | `$XDG_DATA_HOME/review-desk` or `~/.local/share/review-desk`       |
| Windows  | `%LOCALAPPDATA%\Review Desk` or `<home>\AppData\Local\Review Desk` |

`pnpm start` and `pnpm dev` share the default folder across checkouts. Demo and end-to-end tests use `.data-demo/` and `.data-e2e/`. Set `REVIEW_DESK_DATA_DIR` to override the location. Relative paths resolve from the repository root.

- **Back up or start fresh.** Stop the server, then copy the data folder for a backup or rename it to start with an empty folder.
- **Before upgrades.** Schema migrations save a database backup under `<data>/backups/`. Review Desk keeps the newest three managed backups. Move any file blocking the `backups/` folder aside before upgrading. Backups from earlier versions in the data folder root are unmanaged.
- **Run a second instance.** Give `pnpm start` its own `REVIEW_DESK_DATA_DIR` and `REVIEW_DESK_PORT`. A data folder can be used by one server at a time. Vite uses a fixed UI port in development.
- **Stop the server.** Ctrl+C gives active writes and AI runs up to 20 seconds to reach a safe point. A second Ctrl+C exits immediately. Review Desk checks interrupted work at startup.

### Move from the old `.data/` folder

On a supported first startup, Review Desk moves the checkout’s `.data/` directory into the default data folder as a single rename and leaves `.data-moved-to.txt` with the destination. It may wait up to 30 seconds for older AI agents. If the destination already holds a database, Review Desk uses it and reports the old folder as ignored.

Automatic migration stops on Windows, across disks, when the destination contains files without a database, when there are symlinks in the old data, or when an agent is still running. Stop Review Desk and its agents. Move `.data/` to the destination while that destination is absent, or set `REVIEW_DESK_DATA_DIR=.data` to keep using the old folder.

To undo the move, stop the server and agents, move the data folder back to `.data/` if that path is free, and start with `REVIEW_DESK_DATA_DIR=.data`. Older builds start from their checkout’s `.data/` and may need a pre-migration backup.

## Run as a macOS service

Build with `pnpm build`, then use `pnpm service install` to start Review Desk as a launchd agent at login. It uses the current Node executable, resolved shell paths, and your login session’s sign-ins. Reinstall after switching Node or moving the checkout.

| Command | Action |
| --- | --- |
| `pnpm service status` | Check launchd, server availability, Linear, and the last native notification |
| `pnpm service check` | Test CLI discovery, forge and Codex sign-ins, and Keychain access as the service |
| `pnpm service restart` | Restart gracefully after rebuilding |
| `pnpm service uninstall` | Stop the agent and remove its plist |

The plist is at `~/Library/LaunchAgents/dev.reviewdesk.server.plist`. Logs are in `~/Library/Logs/Review Desk/` and rotate at 10 MB. Launchd retries a failed start every 10 seconds. Stop the service before starting another instance on its data folder.

<details>
<summary>Check the macOS service after installing</summary>

1. Log out and back in, and confirm the service syncs with your existing sign-ins with the terminal closed.
2. Run a review or AI task with each provider you use.
3. Restart during a Codex run and confirm it resumes. Restart during a Claude run and confirm it cancels cleanly and a new run works. Restart during a queued write and verify its final state in Activity.
4. Install terminal-notifier and enable native notifications. Close the app windows, get two notifications for different PRs, and click the older one to confirm it opens the right PR.

</details>

## Sync and diagnostic logs

Sync uses a fingerprint to decide which PRs to refresh, with a full check every 30 minutes and a refresh on opening a PR. A search failure leaves tracked items in place. Closed and merged PRs leave once their status is confirmed.

The server writes structured measurements to `<data>/logs/review-desk.log`. It records timings, counts, status codes, route templates, and named forge operations. It omits PR content, diffs, repository filenames, branch names, URLs, logins, and tokens. Logs rotate at about 10 MB, keeping five older files.

Set `REVIEW_DESK_LOG_LEVEL=debug` for every request, forge call, and 10-second event-loop sample. Run `pnpm log:summary "<data>/logs/review-desk.log"` from the repository root to check route p95 against 100 ms and event-loop p99 against 50 ms. The summary marks undersampled routes as undecided and notes dropped records.
