# smoove for Claude

Connect Claude to your smoove account to review campaign results, look up a contact’s history, and prepare email and SMS campaigns. The [plugin guide](plugins/smoove/README.md) includes examples in English and Hebrew, permission details, and the actions that publish or send immediately.

## Install

**Claude** — Open **Plugins** and select **smoove** when it is available in your directory. Under **Connectors**, choose **Connect** and sign in to the smoove account you want to use.

**Claude Code** — Add the smoove marketplace, then install the plugin.

```sh
claude plugin marketplace add smoove-io/ai-plugins
claude plugin install smoove@smoove
```

Start a new session and use `/mcp` to sign in. Account operations require a paid smoove plan.

## Included skills

| Skill | Example |
| --- | --- |
| [Contact communication history](plugins/smoove/skills/communication-line-presenter/SKILL.md) | Show the last 30 days of communication for dana@example.com. |

Use a contact from your own account in place of the example address.

## License

[Apache License 2.0](LICENSE) · [Copyright and trademark notice](NOTICE)
