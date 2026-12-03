# polecat-claude-plugins

Public Claude Code plugins maintained by [Polecat](https://polecat.com).

## Setup

Add this marketplace to your Claude Code environment (one-time):

```bash
claude plugin marketplace add polecat-dev/polecat-claude-plugins
```

You can later update the marketplace with:

```bash
claude plugin marketplace update polecat-claude-plugins
```

(Note that after initial install we no longer need the prefix.)

## Plugins

### polecat-x

A skill for querying the PolecatX API for risk and reputation event data: entity search, events, questions about events and read-only SQL. It can also create and manage your private entities and theme sets, and publish shareable reports.

```bash
claude plugin install polecat-x@polecat-claude-plugins
```

See [plugins/polecat-x/README.md](plugins/polecat-x/README.md) for setup and what data the plugin sends.

### polecat-repvault

A skill for querying the RepVault GraphQL API for reputation and media analytics, and for drafting portfolios and taxonomies for you to review.

```bash
claude plugin install polecat-repvault@polecat-claude-plugins
```

See [plugins/polecat-repvault/README.md](plugins/polecat-repvault/README.md) for setup and what data the plugin sends.

## Licence

The files in this repository are licensed under the [MIT licence](LICENSE).
The licence does not cover the Polecat name or logos, including the plugin
icons, which remain the property of Polecat Intelligence Ltd.

The plugins connect to Polecat services. Using them requires a Polecat account,
and access to Polecat services is governed by your agreement with Polecat.

## Support

Contact Polecat at <support@polecat.com>.
