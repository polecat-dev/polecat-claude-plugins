# PolecatX for Claude

[Polecat](https://polecat.com) delivers Strategic External Intelligence: two
decades of measured, comparable evidence on the outside world. PolecatX turns
news and other external sources into scored risk and reputation events for the
companies, people and topics you care about.

This plugin lets Claude search PolecatX, fetch and analyse events, and answer
questions about them. It can also create and manage your own private entities
and theme sets, and publish shareable reports.

You need a PolecatX account.

## What's included

- **PolecatX MCP server** (`https://x.polecat.com/v1/mcp`), a remote server
  run by Polecat. Nothing is installed or run on your machine.
- **`api` skill**: tells Claude how to call the PolecatX API
  (`https://x.polecat.com/v1`) with `curl`. Covers entity search, events,
  questions about events, read-only SQL over events, creating, updating and
  deleting your private entities and theme sets, and publishing, updating and
  deleting HTML reports.

## Setup

```bash
claude plugin marketplace add polecat-dev/polecat-claude-plugins
claude plugin install polecat-x@polecat-claude-plugins
```

Then run `/mcp` and sign in to the `polecatx` server with your PolecatX
account (OAuth).

## Example prompts

- "What risk and reputation events has BP been involved in over the last 30
  days? Summarise the most significant ones."
- "What are the main governance risks for BP from the past three months?"
- "Which of BP, TotalEnergies, Equinor and Repsol had the most concerning
  controversies in the last year?" (SQL queries need the SQL query entitlement
  on your PolecatX account.)

## Data and privacy

**What is sent to Polecat.** Everything goes to `x.polecat.com` over HTTPS:

- your PolecatX sign-in (OAuth) and short-lived API keys
- what Claude asks for on your behalf: search terms, entity names and IDs,
  date ranges, questions about events, and SQL queries
- details of any entity you ask Claude to create or change (it stays private
  to you)
- titles and descriptions of any theme sets you ask Claude to create or change
- if you choose to publish or update a report, the full report HTML
- requests to delete your entities, theme sets or reports

**What is stored on your machine.**

- A temporary API key in `$TMPDIR/polecatx_auth` (owner-readable only). Keys
  expire after 1 hour, and Claude deletes the file when the job is done.
- Any event data or reports Claude saves for you, in your working folder.

**Published reports.** A published report is stored by Polecat and gets a
shareable link on `polecat-share.com`. Anyone with the link can view it,
without signing in.

Data you see from PolecatX is also sent to Claude as part of your conversation,
as with any tool Claude uses.

Privacy policy: <https://x.polecat.com/privacy>

## Licence

This plugin's files are licensed under the
[MIT licence](https://github.com/polecat-dev/polecat-claude-plugins/blob/main/LICENSE).
The licence does not cover the Polecat name or logos, including the plugin
icon. Using the plugin requires a Polecat account, and access to Polecat
services is governed by your agreement with Polecat.

## Support

Contact Polecat at <support@polecat.com> or visit <https://polecat.com>.
