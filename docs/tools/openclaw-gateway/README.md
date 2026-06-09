# openclaw-gateway

Diagnose and repair OpenClaw gateway crashes, connection losses, config corruption, startup failures, and auto-compaction overflows. Use when the gateway won't start, Telegram disconnects, the web UI is unreachable, config gets corrupted during doctor --fix loops, or "Auto-compaction could not recover this turn" appears.

---

## Narrative

# OpenClaw Gateway Repair

Diagnose and fix OpenClaw gateway failures. Covers crash loops, config corruption, systemd misconfiguration, secret resolution errors, and Telegram reconnection.

## Diagnostic workflow

1. **Check gateway status** — `systemctl --user status openclaw-gateway`
2. **Check port** — `ss -tlnp | grep 18789` (should be on `127.0.0.1`, NOT `0.0.0.0` when Tailscale serve is active)
3. **Check stability logs** — `ls -lt ~/.openclaw/logs/stability/*.json | head -3` then `cat` the latest to see the error
4. **Check journal** — `journalctl --user -u openclaw-gateway --no-pager -n 30`
5. **Check config** — verify `~/.openclaw/openclaw.json` exists and is valid JSON

## Common failures and fixes

### gateway.bind conflict with Tailscale serve

**Symptom:** `gateway.bind must resolve to loopback when gateway.tailscale.mode=serve`

**Cause:** The systemd unit hardcodes `--bind 0.0.0.0` in ExecStart, which conflicts with the config's `tailscale.mode: serve`. The CLI flag overrides the config value.

**Fix:** Edit `~/.config/systemd/user/openclaw-gateway.service` — change `--bind 0.0.0.0` to `--bind loopback`. Then `systemctl --user daemon-reload && systemctl --user restart openclaw-gateway`.

### Config deleted during crash loops

**Symptom:** `openclaw.json` is missing, `cat: No such file or directory`. The `doctor --fix` loop can delete the config during repeated crashes.

**Fix:** Restore from backup:
```
cp ~/.openclaw/openclaw.json.last-good ~/.openclaw/openclaw.json
```
Then check that secrets use `${ENV_VAR}` references (not hardcoded tokens from a previous bot).

### Secret resolution failures (401/404 on Telegram API)

**Symptom:** `SecretRefResolutionError: Environment variable "TELEGRAM_BOT_TOKEN" is missing or empty` or `404 Not Found` on Telegram API calls.

**Check order:**
1. Verify `.env` file exists at `~/.openclaw/workspace/.env` and contains the correct tokens
2. Check the config references `${TELEGRAM_BOT_TOKEN}` (not a hardcoded token from another bot)
3. Verify `env.conf` has correct syntax: `EnvironmentFile=-/path/to/.env` (dash before path, NOT before key)
4. Confirm process has the vars: `cat /proc/$(systemctl --user show openclaw-gateway -p MainPID | cut -d= -f2)/environ | tr '\0' '\n' | grep TELEGRAM`

### EnvironmentFile syntax error

**Symptom:** systemd ignores the env file silently.

**Wrong:** `-EnvironmentFile=/path` (dash before key — invalid key)
**Correct:** `EnvironmentFile=-/path` (dash before path — makes missing file non-fatal)

### Wrong bot token hardcoded in config

**Symptom:** Telegram connects but immediately disconnects with 404s. Calling the API directly with curl works, but the gateway fails.

**Cause:** The restored config has a hardcoded token from a different bot (e.g., Hermes's bot token) instead of `${TELEGRAM_BOT_TOKEN}`.

**Fix:** Replace the hardcoded value in `openclaw.json` → `channels.telegram.botToken` with `${TELEGRAM_BOT_TOKEN}`.

### Skills with missing API keys

**Symptom:** `SecretRefResolutionError: Environment variable "GOOGLE_PLACES_API_KEY" is missing` or similar for `SAG_API_KEY`, `OPENAI_API_KEY`.

**Fix:** Remove the skill entries from `openclaw.json` → `skills.entries` that reference env vars not present in the environment. Only remove skills whose `apiKey` contains `${...}` references — real API keys are fine.

## Service management

```bash
# Restart
systemctl --user restart openclaw-gateway

# Hard reset after crash loop
systemctl --user stop openclaw-gateway
systemctl --user reset-failed openclaw-gateway
systemctl --user start openclaw-gateway

# Full reload after unit file edits
systemctl --user daemon-reload
systemctl --user restart openclaw-gateway
```

## Key paths

- Config: `~/.openclaw/openclaw.json`
- Last good backup: `~/.openclaw/openclaw.json.last-good`
- Env vars: `~/.openclaw/workspace/.env`
- Systemd unit: `~/.config/systemd/user/openclaw-gateway.service`
- Env drop-in: `~/.config/systemd/user/openclaw-gateway.service.d/env.conf`
- Stability logs: `~/.openclaw/logs/stability/`
- Config audit: `~/.openclaw/logs/config-audit.jsonl`

## Env Var Auto-Extraction

When the `.env` file is missing, extract required env var names from the config and populate them:

```python
import os, json, re
with open("/home/hermes/.openclaw/openclaw.json") as f:
    cfg = json.load(f)
refs = set()
for line in json.dumps(cfg).split('\n'):
    refs.update(re.findall(r'\$\{([A-Z_]+)\}', line))

with open("/home/hermes/.openclaw/workspace/.env", "w") as f:
    for var in sorted(refs):
        val = os.environ.get(var, "")
        if val:
            f.write(f"{var}={val}\n")
```

## Provider Endpoint Corruption

`doctor --fix` can corrupt provider base URLs. Verify:

```bash
python3 -c "
import json
with open('$HOME/.openclaw/openclaw.json') as f:
    d = json.load(f)
p = d.get('models',{}).get('providers',{})
for name, cfg in p.items():
    print(f'{name}: {cfg.get(\"baseUrl\",\"N/A\")}')
"
```

Common corruption: `api.kimi.com/coding/` → `api.moonshot.cn`. Test the endpoint directly before restarting:

```python
import json, urllib.request
with open("/home/hermes/.openclaw/agents/main/agent/auth-profiles.json") as f:
    auth = json.load(f)
key = auth["profiles"]["kimi:default"]["key"]
url = "https://api.kimi.com/coding/v1/messages"
data = json.dumps({"model":"kimi-for-coding","max_tokens":10,"messages":[{"role":"user","content":"hi"}]}).encode()
req = urllib.request.Request(url, data=data, headers={"Content-Type":"application/json","Authorization":f"Bearer {key}"})
with urllib.request.urlopen(req, timeout=15) as resp:
    print(f"Status: {resp.status} — OK")
```

## Stripping Broken Skill Env Refs

If skills reference `${...}` env vars that don't exist, remove them:

```python
import json
with open("/home/hermes/.openclaw/openclaw.json") as f:
    cfg = json.load(f)
skills_entries = cfg.get("skills", {}).get("entries", {})
for key in list(skills_entries.keys()):
    if "${" in str(skills_entries[key].get("apiKey", "")):
        del skills_entries[key]
with open("/home/hermes/.openclaw/openclaw.json", "w") as f:
    json.dump(cfg, f, indent=2)
```

## Compaction Configuration for Large Models

When using models with context windows ≥128K, the default `reserveTokensFloor` of 20,000 is too small — bootstrap files, system prompt, and compacted summaries fill nearly all of context, leaving no room for the response. Symptom:

> ⚠️ Auto-compaction could not recover this turn. To prevent this, increase your compaction buffer by setting agents.defaults.compaction.reserveTokensFloor to 20000 or higher.

**Config structure** (under `agents.defaults.compaction`):

```json
{
  "mode": "default",
  "reserveTokensFloor": 50000,
  "keepRecentTokens": 100000
}
```

**Valid `mode` values:** `"default"` or `"safeguard"` — NOT `"auto"`, `"manual"`, or `"off"`. Setting an invalid mode causes an immediate crash loop with `Invalid input (allowed: "default", "safeguard")`.

**Recommended values by context window:**

| Context Window | reserveTokensFloor | keepRecentTokens | Remaining for system + summary |
|---------------|-------------------|------------------|-------------------------------|
| 128K | 30,000 | 60,000 | 38K |
| 256K (Nemotron 3 Ultra) | 50,000 | 100,000 | 106K |
| 1M (Nemotron 3 Super) | 80,000 | 200,000 | 744K |

**Formula:** `context_window - keepRecentTokens - reserveTokensFloor = room for system prompt + bootstrap + compacted summary + new prompt`

If errors persist, bump `reserveTokensFloor` by 25K increments or reduce `keepRecentTokens` by 20K. After changing these, save `.last-good` and restart.

**Python helper to apply:**

```python
import json
with open("/home/hermes/.openclaw/openclaw.json") as f:
    cfg = json.load(f)
cfg.setdefault("agents", {}).setdefault("defaults", {})["compaction"] = {
    "mode": "default",
    "reserveTokensFloor": 50000,
    "keepRecentTokens": 100000
}
with open("/home/hermes/.openclaw/openclaw.json", "w") as f:
    json.dump(cfg, f, indent=2)
```

## Verifying Bot Token After .last-good Restore

After restoring from `.last-good`, check that token references use env var syntax:

```python
import json
with open("/home/hermes/.openclaw/openclaw.json") as f:
    cfg = json.load(f)
bt = cfg["channels"]["telegram"].get("botToken", "")
if not bt.startswith("${"):
    print(f"WARNING: hardcoded token ({bt[:12]}...) — replacing with env ref")
    cfg["channels"]["telegram"]["botToken"] = "${TELEGRAM_BOT_TOKEN}"
    with open("/home/hermes/.openclaw/openclaw.json", "w") as f:
        json.dump(cfg, f, indent=2)
```

Test a token directly: `curl -s "https://api.telegram.org/bot${TOKEN}/getMe" | python3 -m json.tool`

## References

- `references/config-anatomy.md` — Full config schema with common pitfall points

## Pitfalls

- **Never** delete `openclaw.json.last-good` — it's the only reliable recovery path after config corruption
- **Never** hardcode `--bind 0.0.0.0` when using Tailscale serve — use `loopback` and let Tailscale proxy
- The `doctor --fix` loop can be destructive during crash loops — it may delete the config file entirely
- Restoring from `.last-good` may bring back hardcoded tokens from a previous bot — always verify after restore
- Two different bots (Hermes + OpenClaw) share the same Telegram token env var name but use DIFFERENT tokens — never copy one bot's token to the other's config
- Systemd user services do NOT inherit the shell environment — all env vars must be in `.env` or `Environment=`. This is the #1 cause of `SecretRefResolutionError`.
- After 5 crashes in 60s, systemd stops trying (`StartLimitBurst=5`). Use `systemctl --user reset-failed openclaw-gateway` to clear.
- **OpenRouter model name mangling** — agent editing can produce malformed model IDs like `openrouter/autonvidia/nemotron-3-ultra-550b-a55b:free` (extra "auto" prefix). The correct format is `openrouter/<provider-slug>/<model-slug>`, e.g., `openrouter/nvidia/nemotron-3-ultra-550b-a55b:free`. Verify models exist on openrouter.ai before adding them.
- **OpenRouter 401 "User not found"** — even free models (e.g., `:free` suffix) require the OpenRouter account to have credits loaded. Add $1-$5 at openrouter.ai/credits to unlock all free models.
- **OpenRouter model in agents.defaults.models vs primary** — the model must appear BOTH in the `models` dict (registered) AND as the `model.primary` value (selected). Missing either causes fallback to `openrouter/auto`.
- **Compaction mode values** — only `"default"` and `"safeguard"` are valid. Setting `mode: "auto"`, `"manual"`, or `"off"` causes an immediate crash loop with `Invalid input (allowed: "default", "safeguard")`.
- **Missing compaction config on large models** — when `agents.defaults.compaction` is absent or empty, the default `reserveTokensFloor` of 20K is inadequate for models with ≥128K context windows. The gateway runs but auto-compaction fails silently until context overflow, producing "Auto-compaction could not recover this turn". Always set explicit compaction values for models ≥128K.

---

## Architecture

### Inputs

### Outputs

### Dependencies
_None specified_

### Data Flow

```mermaid
flowchart LR
    subgraph Inputs
    end

    subgraph Processing
        P[openclaw-gateway]
    end

    subgraph Outputs
    end

```


---

## Provenance

| Field | Value |
|-------|-------|
| Hermes Run ID | discovery |
| Payload Hash | c2139185ae35a7ccc1a54d8394117c98ed42b9f52d71ed6d56bc151c09522857 |
| Source Path | /home/hermes/.hermes/skills/devops/openclaw-gateway |
| Published At | 2026-06-08T23:56:32Z |
| Kind | tool |
| Destination | new_repo |