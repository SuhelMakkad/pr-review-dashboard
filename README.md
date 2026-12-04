# Review Desk

A keyboard-first workspace for GitHub pull requests and GitLab merge requests. See what needs your attention, review exactly what changed since your last pass, and submit comments and reviews through your CLI account. The dashboard runs locally.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/inbox-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/inbox.png">
  <img src="docs/screenshots/inbox.png" alt="Review Desk inbox showing follow-ups, first reviews, and the selected pull request">
</picture>

## Try the demo

From the repository root, with **Node.js 24** and **pnpm 10**:

```bash
pnpm install --frozen-lockfile
pnpm demo
```

Open [127.0.0.1:4319](http://127.0.0.1:4319) to explore a fictional review queue. The demo works without a GitHub, GitLab, or AI sign-in.

## Connect your account

1. Sign in with the GitHub CLI (`gh auth login`) or GitLab CLI (`glab auth login`). For self-managed GitLab, add `--hostname git.example.com`.
2. From the repository root, install dependencies if needed, then build and start the app.

   ```bash
   pnpm install --frozen-lockfile
   pnpm build
   pnpm start
   ```

3. Open [127.0.0.1:4317](http://127.0.0.1:4317). Keep the server running for background sync. Chrome and Edge can install Review Desk from the address bar.

## Your first review

1. **Pick a PR.** The inbox puts follow-ups ahead of first reviews. Use **Add PR** to paste a link for something outside your queue.
2. **Read the diff.** Press `Enter` to open the selected PR. **Since your review** shows what changed after your last review, even after a rebase or force push.
3. **Leave feedback.** Select lines and press `C` to draft a comment. Choose **Finish review** to comment, approve, or request changes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/review-workspace-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/review-workspace.png">
  <img src="docs/screenshots/review-workspace.png" alt="Review workspace showing the Since your review diff, a changed-file tree, and an inline discussion">
</picture>

Use **My PRs** to see what’s blocking your own changes and **Insights** to see how long reviews take. Press `?` for shortcuts or `⌘K` / `Ctrl+K` for the command palette.

## Guides

| Guide | What it covers |
| --- | --- |
| [Review workflow](docs/review-workflow.md) | Inbox, shortcuts, My PRs, Insights, Linear, and notifications |
| [AI reviews](docs/ai-reviews.md) | Codex and Claude Code setup, AI assist, full reviews, and optional posting |
| [Accounts, data, and recovery](docs/operations.md) | Account switching, GitLab behavior, Activity, backups, and the macOS service |
| [Development](docs/development.md) | Local development, tests, migrations, benchmarks, and prompt evaluation |
