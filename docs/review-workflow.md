# Review workflow

[Back to the README](../README.md)

## Triage the inbox

**Needs attention** puts follow-ups before first reviews. Follow-ups include new commits since your review, re-requests, replies in your threads, mentions, and dismissed reviews. The other queues are **Waiting on author**, **Caught up**, and **Snoozed**.

Use `E` to mark a PR done until new activity brings it back. Use `S` to snooze it to a preset or a time like `fri 2pm`. The URL retains the queue, filters, and selected PR so you can bookmark the view or return with Back.

### Add a PR to the queue

Review Desk tracks PRs that request your review, are assigned to you, that you’ve reviewed, or that mention you. To track another open PR, use **Add PR** in the inbox or paste its reference into the command palette. Use a PR or MR link, `owner/repo#123` for GitHub, or `group/project!123` for GitLab.

You can also open the PR directly by replacing the URL’s scheme and host with `http://127.0.0.1:4317` and choosing **Add to review queue** if prompted. A manually added PR joins first reviews and can receive [automatic AI review](ai-reviews.md#automatic-reviews). It stays tracked until it closes, merges, or you choose **Remove from queue**. PRs that also qualify through your account stay in the queue.

## Review changes

Press `Enter` from the inbox or open **Files** on a PR. The workspace shows a file tree, syntax-highlighted unified or split diffs, and inline review threads. Files you mark as viewed sync to GitHub. [GitLab keeps viewed state locally](operations.md#gitlab-review-behavior).

- **Catch up on changes.** When the branch moved after your review, the workspace opens **Since your review**. It shows new commits after a fast-forward and compares what you reviewed with the current code after a rebase or force push. Press `D` to switch to the full diff.
- **Comment and reply.** Select lines and press `C` to draft a comment. `R` replies to a thread and `Shift+R` resolves it. Replies and resolutions are sent immediately.
- **Finish the review.** Choose **Finish review**, select **Comment**, **Approve**, or **Request changes**, add a summary, and submit. If new commits arrive while you’re reviewing, Review Desk warns you, re-anchors drafts, and flags those on changed lines. Approving resolves open review threads before submitting. Follow queued submissions in [Activity](operations.md#activity-and-recovery).

## Track your PRs and review history

- **My PRs** groups your own changes by who needs to act, with blockers and next steps for each PR. You can re-request reviews from the dashboard. Waits longer than a day are flagged.
- **Insights** shows review volume and response times, how many requests waited past your target, queue trends, verdicts, and how long your PRs wait for a first review. Review Desk imports the last 90 days of GitHub review history and records activity as you work.

## Keyboard shortcuts

Press `?` for the keys available on the current screen. Open the command palette with `⌘K` on macOS or `Ctrl+K` on Windows and Linux.

| Where | Keys |
| --- | --- |
| Anywhere | `g i` inbox · `g m` My PRs · `g t` Insights · `g s` Settings · `z` undo |
| Lists | `j` / `k` move · `Enter` review · `o` open on the forge · `e` done · `s` snooze · `m` mark replies seen · `n` note · `/` filter · `b` AI brief |
| Workspace | `n` / `p` files · `j` / `k` scroll · `c` comment · `v` viewed and next · `u` next unresolved thread · `r` reply · `Shift+R` resolve |
| Workspace views and actions | `d` full diff / since review · `Shift+D` split view · `t` go to file · `Shift+B` suggest comments · `⌘⇧↵` / `Ctrl+Shift+Enter` finish review |

## Connect Linear

On macOS, go to **Settings → Linear**, click **Connect Linear**, and approve read-only access. Ticket IDs in branch names and PR titles, and Linear links in the PR, appear as chips. The PR view shows each issue’s state, priority, and owner.

The OAuth connection uses Linear’s MCP server with PKCE, works in workspaces with personal keys turned off, and refreshes automatically. The macOS Keychain stores it as `review-desk.linear-oauth`. **Disconnect** removes the connection.

If your workspace allows personal API keys, you can store a key directly in the macOS Keychain:

```bash
security add-generic-password -U -s review-desk.linear -a api-key -w
```

## Enable notifications

Go to **Settings → Notifications** and click **Allow notifications**. Choose which events to receive and set quiet hours. Review Desk shows a toast in the active app and a desktop notification otherwise. The badge counts PRs that need you.

On macOS, enable **Use macOS notifications when no window is open** if you want alerts with the browser closed while the server is running. Install [terminal-notifier](https://github.com/julienXX/terminal-notifier) 3 or later (`brew install terminal-notifier`) to open the specific PR from a notification. Without it, clicking opens Script Editor.
