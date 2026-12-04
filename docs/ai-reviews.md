# AI reviews

[Back to the README](../README.md)

## Connect an agent

Install and sign in to the Codex CLI (`codex`) or Claude Code (`claude`), then open **Settings → AI agents** to check what Review Desk detected. Codex uses your ChatGPT sign-in through `codex app-server` and requires subscription authentication. The settings page shows plan usage and reset times. See the [CLI subscription guide](codex-claude-subscription-guide.md) for sign-in details.

Review Desk sends PR content to the selected provider. Agents run in private scratch folders without forge credentials. Codex uses read-only mode with connectors, plugins, browsing, web search, hooks, and MCP servers disabled. Claude Code runs with tools and MCP servers disabled.

Choose a model, provider, and effort per supported task in Settings. Codex is the default for assist tasks and the provider for full reviews, which default to high effort. Two AI tasks can run at once. Extra tasks wait in order. When the Codex plan limit is reached, new runs wait and a run that reaches the limit midway stops. Review Desk reports a Codex credit balance decrease when it can detect one.

## Use AI assist

| Action | What you get |
| --- | --- |
| **Brief** (`B`) | A summary, risks, files to read closely, and questions. On a PR you already reviewed, it also checks whether each of your threads was addressed. |
| **Suggest comments** (`Shift+B` in the workspace) | Line-anchored suggestions that you can accept individually into your draft. |
| **Draft summary** in **Finish review** | A summary based on the diff, pending comments, and any completed full review of the current head. Apply it when you’re ready. |

## Run a full review

1. Open a PR and click **Run review**. Codex reads the complete change, surrounding code, and relevant tests using repository snapshots from the merge base and exact head. It reads repository code and tests without executing them.
2. Read the report, including its findings and coverage. Snapshots have a 100 MB compressed limit. Symlinks, submodules, and files beyond the extraction limit are reported as coverage gaps.
3. Select findings and click **Prepare GitHub review** or **Prepare GitLab review**. Edit the summary, choose a verdict, and submit from **Finish review**. The review body contains your selected findings and a concise account of what was checked. Detailed coverage stays in Review Desk. When there are no blocking findings, the sheet starts on **Approve** and you can change it.

The report stays in the dashboard by default. Select [**Post findings to the PR**](#post-findings-to-the-pr) only if you want completed reviews to publish automatically.

### Reuse saved work

Preparation and summary generation continue when you navigate away. Return to see progress, reopen a prepared review with your edits, or apply a saved summary. The report shows the commit, generation time, and freshness. Changes to the commits, target base, or discussion can make a review stale. Summaries also depend on the verdict, draft comments, and any newer full review. Review Desk checks current forge data before applying saved results.

Preparing again replaces the prepared portion of your draft and preserves independent comments and surrounding text. If you edited the prepared content, confirm replacement and find the previous copy under **Saved drafts before replacement** in the Finish sheet. A failed or stopped replacement leaves the previous completed result available.

### Pause or recover a run

**Pause** preserves a Codex run’s thread and exact inputs. **Resume** checks that the PR and task inputs are still current, then continues the run. **Stop** discards its checkpoint. Changed inputs require a new run.

On shutdown, Review Desk saves running and queued Codex work and resumes it after reconnecting. User-paused tasks stay paused. A missing workspace can be rebuilt from the saved commits, and an answer already in the thread can be recovered directly. Work interrupted before a checkpoint may repeat. Claude runs and older runs without checkpoints need a new run after interruption.

Paused and recoverable runs keep their workspace. Completed and discarded runs remove it after the agent exits. Startup cleans orphaned folders under `<data>/ai-runs/`. If saving a finished review fails, use **Resume** when a checkpoint is available or start a new review.

## Automatic reviews

In **Settings → Automation**, enable **Review requested PRs automatically**. It applies to new direct requests, team requests, assignments, re-requests, and manually added PRs. Drafts wait until they’re ready. Requests that were already waiting when you enabled the option are skipped, and requests received while the server was stopped are picked up on sync.

If new commits arrive during an automatic review, Review Desk stops it and waits for five minutes without a push before starting on the latest head. A new push restarts the wait. Inbox rows and the review panel show the restart and its timing. The same check covers commits discovered near the end of a run or after recovery.

A manually started or paused review takes priority. Starting your own review during the wait clears the pending restart. Turning automation off also clears pending restarts. Automatic reviews use your Codex plan and notify you when a report is ready.

## Post findings to the PR

In **Settings → Automation**, **Post findings to the PR** publishes newly completed full reviews from your account. It applies to both manual and automatic runs. Each post contains the summary, findings, and reviewed commit.

| Setting | Behavior |
| --- | --- |
| **Post findings to the PR** | Posts one conversation comment. |
| **Approve when there are no blocking findings** | Approves only when every changed file was available in the snapshots. Drafts, your own PRs, and reviews with incomplete coverage get a comment with the reason. GitHub’s comparison lists up to 300 files. GitLab uses its stored diff version. |
| **Resolve threads before approving** | Resolves open threads that the review read. Threads opened later are left alone. |

On GitHub, approval includes the summary in its review body. On GitLab, approval and its summary are separate steps in Activity. The summary is tied to the recorded approval. If GitLab refuses it, the worker can retry the summary after rechecking the MR. If the approval was withdrawn or replaced, the remaining work waits in Activity.

### Checks before sending

Review Desk saves the publication decision with the finished review. Before each step, it checks the active account, applicable settings, exact reviewed diff, target branch, merge base, and discussion. A change before sending skips the post. A change partway through leaves the next step in [Activity](operations.md#activity-and-recovery). Full reviews that finish after you switch accounts stay in the dashboard. Previously queued posts wait until you switch back.

If a step may have been sent and the response was lost, the worker checks the forge before trying again. Ambiguous thread resolutions and GitLab approvals wait for you in Activity. Open the full review panel to see whether it commented, approved, or skipped posting, along with the reason and any forge link. Reviews already completed when you enable posting, as well as failed or stopped reviews, stay in the dashboard.

Discussion checks include the latest 50 conversation comments and other reviewers’ verdicts. Edits to older conversation comments or another reviewer’s review text are outside the check. GitLab reads the target branch last, so other changes made during that final read are caught on the next check.

Settings saved before the approval and resolution switches were introduced retain their earlier behavior. Automatic approvals queued by earlier versions require review in Activity, unless GitLab confirms that both the approval and summary already landed.
