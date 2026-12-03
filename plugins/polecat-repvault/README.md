# RepVault for Claude

[Polecat](https://polecat.com) delivers Strategic External Intelligence: two
decades of measured, comparable evidence on the outside world. RepVault
measures how media and stakeholders talk about companies, people and issues
over time.

This plugin lets Claude query RepVault for you: reputation impact over time,
the drivers and topics behind it, top headlines, and stakeholder activity. It
can also draft portfolios (groups of companies or stakeholders) and taxonomies
(sets of topics) for you to review.

You need a Polecat account with RepVault access.

## What's included

- **Polecat MCP server** (`https://api.polecat.com/mcp`), a remote server run
  by Polecat. Nothing is installed or run on your machine.
- **`query` skill**: tells Claude how to use the server, and how to call the
  RepVault GraphQL API (`https://api.polecat.com/api/graphql`) with `curl` for
  larger pulls.

## Setup

```bash
claude plugin marketplace add polecat-dev/polecat-claude-plugins
claude plugin install polecat-repvault@polecat-claude-plugins
```

Then run `/mcp` and sign in to the `polecat` server with your Polecat account
(OAuth).

## Example prompts

- "How has L'Oréal's reputation impact changed over the last 12 months, and
  what drove the biggest drops?"
- "What were the top headlines about Tesla last week, and which topics drove
  them?"
- "Build a portfolio of our main chip suppliers: TSMC, Samsung Electronics,
  Intel and GlobalFoundries." (Claude creates an unpublished draft for you to
  review and publish in Polecat Hub.)

## Data and privacy

**What is sent to Polecat.** Everything goes to `api.polecat.com` over HTTPS:

- your Polecat sign-in (OAuth) and short-lived API keys
- what Claude asks for on your behalf: GraphQL queries, which include
  company, stakeholder and topic names or IDs, and date ranges
- changes to draft portfolios and taxonomies, if you ask for them

**What changes in your account.** Claude can only edit drafts. It cannot
publish them. Each change is recorded against your user and marked as made by
an agent. You review and publish drafts yourself in Polecat Hub.

**What is stored on your machine.**

- A temporary API key in `$TMPDIR/repvault_auth` (owner-readable only). Keys
  are read-only, expire after 1 hour, and Claude deletes the file when the job
  is done.
- Query results Claude saves for analysis, in temporary files.

Data you see from RepVault is also sent to Claude as part of your
conversation, as with any tool Claude uses.

Privacy policy: <https://api.polecat.com/privacy>

## Licence

This plugin's files are licensed under the
[MIT licence](https://github.com/polecat-dev/polecat-claude-plugins/blob/main/LICENSE).
The licence does not cover the Polecat name or logos, including the plugin
icon. Using the plugin requires a Polecat account, and access to Polecat
services is governed by your agreement with Polecat.

## Support

Contact Polecat at <support@polecat.com> or visit <https://polecat.com>.
