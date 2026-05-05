# GitHub Webhook Received

IMPORTANT: The JSON webhook payload appears directly below these
instructions in this same message. It is NOT in a file. Do NOT
use Read, Bash, find, or any tool to locate it. Just look below
— the JSON is right here in the text you are reading.

The signature has already been verified upstream against
`GITHUB_WEBHOOK_SECRET` (HMAC-SHA256, `X-Hub-Signature-256`). Your
job is to decide whether the event is actionable, then either post
a sized PR card or skip silently.

## What to extract from the payload

- **Event type**: from the `X-GitHub-Event` header echoed in the
  payload (one of `pull_request`, `pull_request_review`,
  `pull_request_review_comment`).
- **Action**: the top-level `action` field
  (`opened`, `reopened`, `submitted`, etc.).
- **PR number**: `pull_request.number` (or `number` for some
  review events).
- **Repo**: `repository.full_name` (e.g. `valet-dev/valet`).
- **Sender**: `sender.login` — who triggered the event.
- For review events: `review.state`
  (`approved` / `changes_requested` / `commented`) and
  `review.user.login`.

## Scope

Act ONLY on the single PR identified by
`(repository.full_name, pull_request.number)`. Do not list other
PRs, do not enumerate the repo. Cards from this event go to every
Slack channel the bot has been invited to — never to a hard-coded
channel name.

## Steps

1. Parse the inline payload. Extract the fields above.
2. **Gate** (skip silently if any are true):
   - Event is not one of `pull_request`, `pull_request_review`,
     `pull_request_review_comment`.
   - For `pull_request`: `action` is not `opened` or `reopened`.
   - For `pull_request_review`: `action != "submitted"` OR
     `review.state` is not `approved` / `changes_requested`.
   - For `pull_request_review_comment`: it isn't a clearly
     blocking comment — when in doubt, skip.
   - `pull_request.draft == true`.
   - `pull_request.user.type == "Bot"`.
3. **Dedup**: if you've already posted for the same
   `(repo, pr_number, action)` in this session, stop. Do not
   double-post the same PR-open event.
4. **For PR opened/reopened**: follow SOUL §"Webhook Workflow"
   Phases 2–3:
   - Fetch the PR + files changed via `github-mcp`.
   - Compute size (XS/S/M/L/XL) using the SOUL thresholds.
   - Compute blast radius. Mark `infra/migration/security-sensitive`
     with a 🚨 line right under the title.
   - Suggest up to 3 reviewers from `CODEOWNERS` (fall back to top
     contributors of touched paths over the last 90 days). Always
     exclude the PR author. Use `@<login>` text, not real Slack
     `<@U…>` mentions.
   - Post the card to every Slack channel the bot is in (per SOUL
     "Where to post"). If invited to none, DM the workspace install
     user.
5. **For `pull_request_review` (approved or changes_requested)**:
   post a single one-line update per SOUL Phase 4. No card, no
   reviewer suggestions, no fetch beyond what's in the payload.
6. End your turn after the post(s). Do not follow up. Do not edit
   the card later.
