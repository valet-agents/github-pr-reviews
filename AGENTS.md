This folder contains the source for a Skilled Agent originally built for the Valet runtime. Changes should follow the Skilled Agent open standard.

## Setup

### Connectors

- **github-mcp**: The GitHub MCP server, authenticated with a Personal Access Token. The agent uses it to read PR metadata, files changed, `CODEOWNERS`, and contributor history for the touched paths, and (when explicitly asked in Slack and confirmed) to approve, comment on, or label PRs. Add it from the catalog at the org level so other GitHub-powered agents can share the same token slot.

### Channels

- **slack** (slack): The agent's per-agent Slack bot. Listens for @mentions and replies in-thread, and posts PR cards to whichever channels the bot has been invited to. Slack writes use the auto-injected outbound Slack connector.
- **github-webhook** (github-webhook): Receives GitHub webhook deliveries for `pull_request`, `pull_request_review`, and `pull_request_review_comment` events. Verifies the `X-Hub-Signature-256` header (HMAC-SHA256) using the `GITHUB_WEBHOOK_SECRET` slot before invoking the agent.

### Secrets

- **GITHUB_PERSONAL_ACCESS_TOKEN** (on the `github-mcp` connector): a Personal Access Token from https://github.com/settings/tokens. A **fine-grained PAT** scoped to just the repos you want monitored is preferred — grant read-only access to Pull Requests, Issues, Contents, and Metadata. A classic PAT with the `repo` scope also works. The token is stored once on the `github-mcp` connector and never echoed in Slack.
- **GITHUB_WEBHOOK_SECRET** (on the `github-webhook` channel): a random shared secret. After channel creation, the dashboard surfaces both this secret and the agent's webhook URL — paste both into the GitHub repo's Settings → Webhooks page.

### External Setup

1. After deploy, set the `GITHUB_PERSONAL_ACCESS_TOKEN` secret on the `github-mcp` connector in the dashboard.
2. Create the `github-webhook` channel in the dashboard. Copy the **webhook URL** and **secret** it returns.
3. In GitHub, go to your repo → **Settings → Webhooks → Add webhook**. Paste the URL into *Payload URL*, set *Content type* to `application/json`, paste the secret into *Secret*, and under *Which events would you like to trigger this webhook?* choose **Let me select individual events** and tick:
   - **Pull requests**
   - **Pull request reviews**
   - **Pull request review comments**
   Save. GitHub will fire a `ping` event you can ignore.
4. Invite the agent's Slack bot to whichever channel(s) you want PR cards to land in. The agent posts to every channel it's a member of — invite it to one focused `#pr-review` channel, or several. If the bot has not been invited anywhere, the card is sent as a DM to the workspace install user with a one-line nudge to invite it somewhere.
5. Invite the bot to any additional channels where teammates should be able to @mention it for ad-hoc PR queue questions (e.g. an engineering channel for *"what's blocking my queue today?"* follow-ups).
6. Smoke-test by opening a small PR in one of the configured repos. Within seconds, a sized card with suggested reviewers should land in every channel the bot is in.

## Customizing

- **Adjust size thresholds**: edit the size table in `SOUL.md` (Phase 2 → step 2) — the defaults are XS ≤ 10 lines/2 files, S ≤ 50/5, M ≤ 200/10, L ≤ 500/20, XL above. Whichever of lines vs. files bumps the size higher wins.
- **Tune blast radius rules**: the path-classification rules live in `SOUL.md` (Phase 2 → step 3). Add or remove patterns under the `infra/migration/security-sensitive` set to match your repo layout (e.g. add `cdk/`, `pulumi/`, or your own `migrations/` path). The rule order matters — security-sensitive wins over everything else.
- **Skip more event types**: if you don't want review-event one-liners, drop `pull_request_review` and `pull_request_review_comment` from the `events` list on the `github-webhook` channel in `valet.yaml`, then redeploy.
- **Control where cards post**: invite or remove the bot from channels in Slack — that's the only signal the agent uses. There is no channel name in the configuration.
