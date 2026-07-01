# Local MCP server to connect Telegram and send messages  

### Quick start
Register a new bot with Telegram Botfather
```
npm i
sendkit init --telegram-bot-token "<bot-token>"
sendkit telegram "<chat-id>" "Hello from SendKit"
```

Expected JSON output:

```json
{
  "ok": true,
  "chatId": "<chat-id>",
  "messageId": 123
}
```

### Structure  

| Package | Role |
| --- | --- |
| `packages/core` | Shared schemas and operations. |
| `packages/cli` | Human/script CLI adapter. |
| `packages/local-mcp` | Local MCP stdio server adapter for AI clients. |
| `apps/remote-mcp` | Remote MCP HTTP adapter for deployed clients. |
| `skills/sendkit` | Agent-facing usage instructions. |
