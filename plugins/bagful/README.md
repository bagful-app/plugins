# Bagful

Bagful is a shared shopping list: fill it and shop it together, on your phone or on the web. Connect Bagful to your AI assistant, and it can read your lists and add, update, check off and remove items for you.

This plugin connects your AI assistant to Bagful's server at `https://api.bagful.app/mcp`. It brings no skills, commands or hooks: only the server, which you sign in to with your Bagful account.

## Tools

- **Show lists** lists your shopping lists.
- **Get list** reads one list with its items.
- **Add items** puts items on a list.
- **Update items** changes items already on a list.
- **Check items** checks items off, or puts them back on the list.
- **Remove items** deletes items from a list.

Show lists and Get list only read. Remove items is marked as one that deletes, so your assistant can ask you before it runs.

## Before you install

If you already connected Bagful by hand, as a custom connector in Claude or as a custom MCP server in ChatGPT, remove it first, so that your assistant does not list Bagful twice.

## Claude Code

```sh
/plugin marketplace add bagful-app/plugins
/plugin install bagful@bagful
```

On Claude Code 2.1.275 or later, one line does both: `/plugin install bagful --marketplace bagful-app/plugins`. Then run `/mcp`, choose `bagful` and sign in with your Bagful account. To stay on one release, add the marketplace as `bagful-app/plugins#v1.0.0`.

## claude.ai, Claude Desktop and Cowork

1. On the plugins page, choose **Add**, then **Add marketplace**, and enter `bagful-app/plugins`.
2. Install Bagful from the marketplace.
3. On Bagful's plugin page, connect Bagful under **Connectors** and sign in with your Bagful account.

## Codex

```sh
codex plugin marketplace add bagful-app/plugins
```

Then open `/plugins` in Codex, install Bagful and sign in with your Bagful account. In the ChatGPT desktop app, install Bagful from the **Plugins** tab and connect it when the app asks.

## ChatGPT workspaces

A workspace admin imports the marketplace: in the Admin Console, open the workspace, choose **Plugins**, then **Add** and **Import marketplace**, and enter `https://github.com/bagful-app/plugins`. Members then install Bagful from the workspace's plugins and sign in with their own Bagful account. ChatGPT may mark an imported plugin **Desktop only**; it then runs in the ChatGPT desktop app, not on chatgpt.com.

## Help

Ask a question or share an idea in the [Discussions](https://github.com/bagful-app/plugins/discussions) of Bagful's marketplace on GitHub, or write to Bagful through the [contact page](https://bagful.app/contact).

## Who runs the server

Bagful runs the server your assistant connects to. Read more on [Bagful's website](https://bagful.app), in the [privacy policy](https://bagful.app/privacy) and the [terms](https://bagful.app/terms), or [get in touch](https://bagful.app/contact).
