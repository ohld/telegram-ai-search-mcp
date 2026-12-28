# Telegram AI Search (MCP)

Web search barely sees Telegram. This MCP server searches 100+ public Telegram channels and chats about AI: about 500,000 messages, roughly 17,000 new ones a week. Your agent gets short dated answers, with links to the posts.

**Website and setup: [okhlopkov.com/mcp](https://okhlopkov.com/mcp/)** · [По-русски](#по-русски)

Ask your agent:

- How do I control Claude Code and Codex from my phone?
- How do people split work between Claude Code and Codex?
- What changed in Claude Code this week?

Most messages are in Russian. Ask in any language, your agent translates.

## Connect

Endpoint: `https://mcp.okhlopkov.com/mcp` (Streamable HTTP, OAuth). Free. A browser window opens and you sign in with Telegram. No Telegram API keys, and the server cannot read your own chats. Always-on context cost: under 250 tokens in Claude Code (measured in December 2026).

**Claude Code**

```sh
claude mcp add -t http -s user ohld https://mcp.okhlopkov.com/mcp
claude mcp login ohld
```

or as a plugin:

```sh
claude plugin marketplace add ohld/telegram-ai-search-mcp
claude plugin install telegram-ai-search@ohld
```

then run `/mcp` in Claude Code, pick `ohld` and sign in.

**Codex**

```sh
codex mcp add ohld --url https://mcp.okhlopkov.com/mcp
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/ohld/telegram-ai-search-mcp
```

**Cursor and other clients**

```json
{
  "mcpServers": {
    "ohld": { "url": "https://mcp.okhlopkov.com/mcp" }
  }
}
```

Client that only runs local servers: `npx -y mcp-remote https://mcp.okhlopkov.com/mcp`.

## Tools

| Tool | What it does |
| --- | --- |
| `community_search` | Finds what people wrote about a question: short dated claims and the messages behind them |
| `community_whats_new` | Lists what is new or changed in the AI tools you name |
| `community_feedback` | Sends back whether the answer helped, so the search improves |

## What it covers

- 110 public Telegram channels about AI and 6 public chats, December 2026. It does not search all of Telegram.
- Posts from channels and from [@ohld_chat](https://t.me/ohld_chat) come with a link. Messages from the other chats come with a date but no link.
- Search queries and your Telegram ID are logged. Details: [privacy policy](https://okhlopkov.com/privacy/).

The server is hosted; this repository holds its description and the install manifests, not the server code. Made by [Dan Okhlopkov](https://okhlopkov.com). Questions: [@ohld_chat](https://t.me/ohld_chat) or an issue here.

## По-русски

Обычный поиск почти не видит Telegram. Этот MCP ищет по 100+ открытым каналам и чатам про ИИ: около 500 тысяч сообщений, 17 тысяч новых в неделю. Агент получает короткие ответы с датами и ссылками на посты: какие сейчас лимиты, как люди делят работу между Claude Code и Codex, что сломалось после обновления.

Бесплатно, нужен только вход через Telegram. Отправь своему агенту:

> Подключи мне MCP по инструкции okhlopkov.com/mcp

Тот же поиск без установки: бот [@fiztehbot](https://t.me/fiztehbot).
