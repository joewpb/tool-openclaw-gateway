# OpenClaw Config Anatomy

Key sections of `~/.openclaw/openclaw.json` with common pitfall points.

## Gateway Section

```json
{
  "gateway": {
    "mode": "local",
    "auth": {
      "mode": "token",
      "token": "5eb4c9...de91"
    },
    "port": 18789,
    "bind": "loopback",
    "tailscale": {
      "mode": "serve",
      "resetOnExit": true
    }
  }
}
```

**Critical:** When `tailscale.mode` is `"serve"`, `bind` MUST be `"loopback"` (or `"custom"` with `customBindHost: "127.0.0.1"`). Any other value crashes the gateway.

## Channels Section

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "groups": {
        "*": { "requireMention": true }
      },
      "botToken": "${TELEGRAM_BOT_TOKEN}"
    }
  }
}
```

**Env var ref:** `TELEGRAM_BOT_TOKEN` — must be set in the systemd environment or `.env` file.

## Skills Section (with env var refs)

```json
{
  "skills": {
    "entries": {
      "goplaces": { "apiKey": "${GOOGLE_PLACES_API_KEY}" },
      "openai-whisper-api": { "apiKey": "${OPENAI_API_KEY}" },
      "sag": { "apiKey": "${SAG_API_KEY}" },
      "tavily": {
        "enabled": true,
        "config": { "webSearch": { "apiKey": "${TAVILY_API_KEY}" } }
      }
    }
  }
}
```

**Pitfall:** Skills with `${...}` apiKey refs will crash the gateway if the env var isn't set. Remove unused skills rather than leaving broken refs.

## Models Section

```json
{
  "models": {
    "mode": "merge",
    "providers": {
      "kimi": {
        "baseUrl": "https://api.kimi.com/coding/",
        "api": "anthropic-messages",
        "models": [{
          "id": "kimi-for-coding",
          "name": "Kimi Code",
          "reasoning": true,
          "input": ["text", "image"],
          "contextWindow": 262144,
          "maxTokens": 32768
        }]
      }
    }
  }
}
```

## Agents Section

```json
{
  "agents": {
    "defaults": {
      "workspace": "/home/hermes/.openclaw/workspace",
      "model": { "primary": "kimi/kimi-for-coding" }
    },
    "list": [
      { "id": "main" },
      { "id": "scout", "name": "Scout", "workspace": "..." },
      { "id": "scribe", "name": "Scribe", "workspace": "..." },
      { "id": "reach", "name": "Reach", "workspace": "..." },
      { "id": "dev", "name": "Dev", "workspace": "..." }
    ]
  }
}
```

## Recovery Files

- `~/.openclaw/openclaw.json.last-good` — last known valid config snapshot
- `~/.openclaw/openclaw.json.bak` — most recent backup
- `~/.openclaw/openclaw.json.clobbered.*` — configs that doctor deemed invalid (saved for forensic review)
- `~/.openclaw/logs/config-audit.jsonl` — JSONL audit trail of every config write
- `~/.openclaw/logs/stability/openclaw-stability-*.json` — startup failure snapshots
