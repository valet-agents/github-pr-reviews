# GitHub PR Reviews

Every PR opened gets sized, owner-suggested, and posted to Slack with blast radius — so reviews don't pile up.

## Prerequisites
- A [GitHub](https://github.com) Personal Access Token with read access to the repos you want monitored (a fine-grained PAT scoped to read-only Pull Requests, Issues, Contents, and Metadata is preferred; a classic PAT with `repo` scope also works)
- Admin access to the GitHub repo(s) so you can paste the agent's webhook URL into Settings → Webhooks after deploy
- A Slack workspace where you can install the agent's bot and invite it to one or more channels

<table>
  <tr>
    <td><strong>CHANNELS</strong></td>
    <td><code>slack</code> · <code>github-webhook</code></td>
  </tr>
  <tr>
    <td><strong>CONNECTORS</strong></td>
    <td><code>github-mcp</code></td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <br />
      <a href="https://valet.dev/deploy?from=github.com/valet-agents/github-pr-reviews">
        <img src="https://raw.githubusercontent.com/valet-agents/github-pr-reviews/main/.github/deploy-button.svg" alt="Deploy Agent →" height="40" />
      </a>
      <br /><br />
    </td>
  </tr>
</table>
