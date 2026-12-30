# SentientMail plugin

Run your email marketing from the AI agent you already use. This plugin connects your agent to your [SentientMail](https://sentientmail.com) account and teaches it how to do the common jobs well.

## What it adds

- **The SentientMail connection**, a remote MCP server at `https://app.sentientmail.com/api/mcp`. You sign in through your browser, and there is no key to paste.
- **Five guides** (skills): prepare a campaign, build an audience, plan a test, follow up in SentientCRM, and set up a sending domain.

The plugin contains only text and configuration. It has no scripts, hooks or background processes.

## Before you connect it

- You need a SentientMail account.
- When you sign in, you choose what the agent may do. Most apps also let you pick which group of tools it sees. An account admin can change the tools or disconnect the app later in Settings, Connected apps.
- **Some tools act on real people.** With the matching permission, an agent can send email, publish a landing page or start a journey. Your account's approval setting decides whether a person reviews a send first, or whether the agent can send by itself.
- Your agent sends the requests you make, and the content they need, to SentientMail. What SentientMail returns, which can include contact details if you allow it, is handled by your AI provider under its own terms.

## Install in Claude Code

```text
/plugin install sentientmail --marketplace daxym76/sentientmail-plugin
```

## Connect without the plugin

Claude Code:

```bash
claude mcp add --scope user --transport http sentientmail https://app.sentientmail.com/api/mcp
```

Hermes:

```bash
hermes mcp add sentientmail --url https://app.sentientmail.com/api/mcp --auth oauth
```

Any other app that accepts a remote MCP server: add the address above and choose OAuth.

## Help

[Support](https://sentientmail.com/support.html) · [Privacy](https://sentientmail.com/privacy.html) · [Terms](https://sentientmail.com/terms.html) · [Full agent guide](https://app.sentientmail.com/llms.txt)
