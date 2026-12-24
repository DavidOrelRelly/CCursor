<p align="center">
  English | <a href="README_CN.md">中文</a>
</p>

<p align="center">
  <img src="ccursor.png" width="120" alt="Cursor++" />
</p>

<h1 align="center">Cursor++</h1>

<p align="center">
  <strong>Bring Your Own Key for Cursor IDE</strong>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@cometix/ccursor"><img src="https://img.shields.io/npm/v/@cometix/ccursor" alt="npm" /></a>
</p>

---

## What is Cursor++?

Cursor++ lets you use **your own LLM API keys** (Anthropic, OpenAI, Google Gemini, or any OpenAI-compatible provider) with [Cursor IDE](https://cursor.com), bypassing the official subscription. It runs a local BYOK server inside Cursor's extension host, intercepts ConnectRPC/REST traffic, and routes LLM requests to your configured providers.

---

## Quick Start

```bash
# Install
npx @cometix/ccursor install

# Restart Cursor, then open the Cursor++ sidebar panel to configure providers

# Uninstall
npx @cometix/ccursor uninstall

# Check installation status
npx @cometix/ccursor status
```

---

## Features

- **BYOK Mode Toggle** — Sidebar one-click switch between BYOK and official Cursor
- **Multi-Provider** — Anthropic, OpenAI (Chat + Responses API), Google Gemini, or any compatible endpoint
- **Full Agent Mode** — Tool calling, multi-turn conversations, auto-summarization, checkpoint persistence
- **Model Config UI** — Visual provider/model management with thinking level, context limits, variant display
- **Error Banner** — LLM errors surface as Cursor's native retry banner with retryable/non-retryable classification
- **Per-Window Logging** — Each window gets its own log stream, colored output in LogOutputChannel
- **Hot-Reload** — Config changes take effect without restarting Cursor
- **24 Agent Tools** — Shell, Read, Grep, Glob, Edit, Write, Task, MCP, etc.
- **Hub Integration** — Device authorization via LinuxDO Connect

---

## How It Works

```
Cursor IDE
  │
  ├─ inject-patch (renderer)
  │   └─ intercept ConnectRPC + REST → route to BYOK server
  │
  ├─ always-local-patch (extension host)
  │   └─ rewrite http/https.request + hot-reload from routes.json
  │
  └─ Cursor++ Extension (BYOK Server @ 127.0.0.1:39831)
      ├─ Fastify + ConnectRPC (27 services)
      ├─ LLM: Anthropic / OpenAI / Gemini SDK
      ├─ Agent: multi-round tool-calling orchestrator
      └─ Config: ~/.ccursor/providers.json + routes.json
```

All patches create backup files and are fully reversible via `uninstall`.

---

## Configuration

Config files are stored in `~/.ccursor/`:

| File | Purpose |
|---|---|
| `providers.json` | LLM provider endpoints, API keys, and model definitions |
| `routes.json` | BYOK mode toggle + redirect whitelist |
| `cursor.db` | Conversation persistence (SQLite) |

### Provider Example

```json
{
  "providers": [
    {
      "id": "my-anthropic",
      "name": "Anthropic",
      "type": "anthropic",
      "baseUrl": "https://api.anthropic.com",
      "auth": { "kind": "apiKey", "value": "sk-ant-..." },
      "models": [
        {
          "id": "claude-sonnet-4",
          "apiModel": "claude-sonnet-4-20250514",
          "displayName": "Claude Sonnet 4",
          "thinking": true,
          "thinkingLevel": "medium",
          "contextTokenLimit": 200000,
          "defaultOn": true
        }
      ]
    }
  ]
}
```

---

## Platform Support

| Platform | Status |
|---|---|
| macOS (ARM / Intel) | ✅ |
| Linux | ✅ |
| Windows | ✅ |

Requires **Cursor IDE** + **Node.js >= 18**.

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Cannot sign in after install | Toggle BYOK OFF in sidebar panel, then sign in normally |
| Model not found | Add the model in the sidebar panel or edit `~/.ccursor/providers.json` |
| LLM 401/403/404 | Check API key and base URL in providers.json |

---

## Issues & Feedback

Source code for the extension (`Cursor++/`) and the installer (`installer/`) lives in this repository, licensed under AGPL-3.0-or-later.

- [Submit an Issue](https://github.com/CometixSpace/CCursor/issues)
- [LinuxDO Discussion](https://linux.do/t/topic/1926833)

---

<p align="center">
  <a href="https://ccursor.cometix.dev">Hub</a> · <a href="https://www.npmjs.com/package/@cometix/ccursor">npm</a>
</p>


## Contribution Stats

```
📊 Last 30 days
├── PRs opened: 47
├── PRs merged: 42 (89%)
├── Issues filed: 23
├── Issues resolved: 19 (83%)
└── Active contributors: 12

🏆 Top contributors (90 days)
1. @DavidOrelRelly — 14 merged PRs
2. @dev42 — 9 merged PRs
3. @open-source — 7 merged PRs
```

Join them! Start with a [good first issue](https://github.com/DavidOrelRelly/CCursor/issues?q=label%3A%22good+first+issue%22).


## Testing Strategy

```
      ┌─────────────────────┐
      │  E2E Tests (1%)       │ ← Critical user flows, slow
      ├─────────────────────┤
      │  Integration (19%)    │ ← DB, HTTP, cache, medium speed
      ├─────────────────────┤
      │  Unit Tests (80%)     │ ← Pure logic, fast < 30ms each
      └─────────────────────┘
```

### CCursor's split
| Layer | Tool | Speed | Coverage Target |
|-------|------|-------|-----------------|
| Unit | JUnit 5 + Mockito | 30s total | 80% |
| Integration | Testcontainers | 3min | 60% |
| E2E | RestAssured + Selenium | 10min | Critical paths only |

### Example — Unit test
```java
@Test
givenOrderExists_whenProcess_thenTotalCalculated() {
    Order order = new Order(List.of(itemA, itemB));
    assertEquals(129.99, pricingService.calculate(order));
}
```

### Example — Integration test
```java
@Testcontainer @DynamicPropertySource @Test
void givenApi_whenCreateOrder_thenPersisted() {
    // spins up Postgres via Testcontainers
    ResponseEntity<Order> resp = rest.post("/api/v1/orders", order);
    assertEquals(201, resp.getStatusCode().value());
}
```


## 🙏 Acknowledgements
Thanks to these awesome open-source projects:
- https://github.com/xxx/xxx
- https://github.com/xxx/xxx
## 📄 License
![License-MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
[MIT](https://opensource.org/licenses/MIT)
