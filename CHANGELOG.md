# Changelog

## 1.0.3

- In Claude, the server is named `bagful` again, as in 1.0.1, so that is what you choose in `/mcp`. If you allowed Bagful's tools in Claude Code with 1.0.2, it may ask you again. The server's address and what your assistant can do are unchanged.

## 1.0.2

- The plugin carries keywords, so that people find it when they search a directory for a shopping or grocery list.
- In Claude, the server is now named `Bagful`, with a capital B, so that is what you choose in `/mcp`. If you allowed Bagful's tools in Claude Code before, it may ask you again. The server's address and what your assistant can do are unchanged.

## 1.0.1

- The Claude plugin and the ChatGPT and Codex plugin now sit in folders of their own, `plugins/bagful` and `openai/bagful`, so that Anthropic's directory reads only Claude's files. Claude's icon moved to `.claude-plugin/icon.png`. The server, `https://api.bagful.app/mcp`, and what your assistant can do are unchanged.

## 1.0.0

- The first release: Bagful's server, `https://api.bagful.app/mcp`, in one plugin for Claude, ChatGPT and Codex. You sign in with your Bagful account, and your assistant can show your lists, read one, and add, update, check off and remove items.
