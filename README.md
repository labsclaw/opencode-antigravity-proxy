# opencode-antigravity-proxy

Use [antigravity-claude-proxy](https://github.com/badrisnarayanan/antigravity-claude-proxy) models directly in [opencode](https://opencode.ai) CLI.

## Prerequisites

- Node.js >= 18
- [opencode](https://opencode.ai) v1.17.11+
- [antigravity-claude-proxy](https://github.com/badrisnarayanan/antigravity-claude-proxy) running on `http://127.0.0.1:8080` (authenticated via Antigravity)

## Setup

Add to your `~/.config/opencode/opencode.json`:

```json
{
  "model": "anthropic/gemini-3.5-flash-extra-low",
  "provider": {
    "anthropic": {
      "options": {
        "baseURL": "http://127.0.0.1:8080/v1",
        "apiKey": "test"
      },
      "models": {
        "gemini-3.5-flash-extra-low": {
          "name": "Gemini 3.5 Flash (Antigravity)",
          "limit": { "context": 1048576, "output": 65536 },
          "modalities": { "input": ["text", "image"], "output": ["text"] }
        }
      }
    }
  }
}
```

The `apiKey` value is ignored — the proxy handles auth through your Antigravity session.

## Usage

```bash
# Run a prompt with the default model
opencode run "hello"

# Specify a model explicitly
opencode run "explain recursion" --model=anthropic/claude-sonnet-4-6

# Chat mode
opencode
```

## Available Models

Fetched from the proxy at `http://127.0.0.1:8080/v1/models`:

| Model ID | Type |
|---|---|
| `gemini-3.5-flash-extra-low` | Gemini 3.5 Flash |
| `gemini-3.5-flash-low` | Gemini 3.5 Flash |
| `gemini-3.1-flash-lite` | Gemini 3.1 Flash |
| `gemini-3.1-flash-image` | Gemini 3.1 Flash |
| `claude-opus-4-6-thinking` | Claude Opus 4.6 (thinking) |
| `gemini-2.5-flash-lite` | Gemini 2.5 Flash |
| `gemini-2.5-pro` | Gemini 2.5 Pro |
| `gemini-3.1-pro-low` | Gemini 3.1 Pro |
| `gpt-oss-120b-medium` | GPT OSS 120B |
| `gemini-2.5-flash-thinking` | Gemini 2.5 Flash (thinking) |
| `claude-sonnet-4-6` | Claude Sonnet 4.6 |
| `gemini-3-flash-agent` | Gemini 3 Flash (agent) |
| `gemini-2.5-flash` | Gemini 2.5 Flash |
| `gemini-3-flash` | Gemini 3 Flash |
| `gemini-3.1-pro-high` | Gemini 3.1 Pro |
| `gemini-pro-agent` | Gemini Pro (agent) |

Run `curl http://127.0.0.1:8080/v1/models` to get the latest list.

## How It Works

The proxy speaks the **Anthropic Messages API** (`POST /v1/messages`). opencode's built-in `anthropic` provider matches this protocol natively, so no plugin or adapter is needed.

The `baseURL` must end with `/v1` because opencode appends `/messages` to it when making requests.

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `POST /responses not found` | Using `provider: "openai"` | Switch to `provider: "anthropic"` |
| `POST /messages not found` | baseURL missing `/v1` suffix | Set `baseURL` to `http://127.0.0.1:8080/v1` |
| `model not found` | Wrong model ID | Check exact IDs from `http://127.0.0.1:8080/v1/models` |
| `401 Unauthorized` | Proxy not authenticated | Run proxy auth flow first |
| `Connection refused` | Proxy not running | Start `antigravity-claude-proxy` on port 8080 |

## Key Details

- **Provider**: `anthropic` (built-in, speaks Messages API)
- **Model prefix**: `anthropic/<model-id>` (e.g., `anthropic/gemini-3.5-flash-extra-low`)
- **baseURL**: `http://127.0.0.1:8080/v1`
- **apiKey**: any value (proxy handles auth)
