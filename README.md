# How to use Claude Code with DeepSeek, and what 100 steps cost

Claude Code can run on other models. You keep the same tool and commands, and only the model behind it changes. Here is how to do that with DeepSeek.

*This guide is by [OakLM](https://oaklm.com), the API it uses. DeepSeek's own API works with Claude Code too, and [their guide is here](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code).*

## 1. Get a key

Create an account on [oaklm.com](https://oaklm.com), then create an API key in the console. Top-ups start at $5, and the credit never expires.

## 2. Start Claude Code

You need Node.js 22 or newer. On Windows, use WSL.

```bash
npm install -g @oaklm/cli
oak claude
```

Paste your key when it asks. It opens Claude Code on DeepSeek V4.1 Flash 1214. Your usual `claude` command keeps its own settings and account.

Codex and OpenCode work the same way with `oak codex` and `oak opencode`.

### Without the launcher

For macOS, Linux and WSL, if you already have Claude Code. First run this line and paste your key. The terminal hides it.

```bash
printf 'Paste your OakLM API key, then press Enter: '; read -rs OAKLM_API_KEY; echo; export OAKLM_API_KEY
```

Then run these lines in the same terminal. They only count for that window.

```bash
export ANTHROPIC_BASE_URL=https://api.oaklm.com
export ANTHROPIC_AUTH_TOKEN="$OAKLM_API_KEY"
export ANTHROPIC_MODEL=deepseek-v4.1-flash-1214
export ANTHROPIC_DEFAULT_FABLE_MODEL=$ANTHROPIC_MODEL
export ANTHROPIC_DEFAULT_OPUS_MODEL=$ANTHROPIC_MODEL
export ANTHROPIC_DEFAULT_SONNET_MODEL=$ANTHROPIC_MODEL
export ANTHROPIC_DEFAULT_HAIKU_MODEL=$ANTHROPIC_MODEL
export CLAUDE_CODE_MAX_CONTEXT_TOKENS=1000000
export CLAUDE_CODE_MAX_OUTPUT_TOKENS=16384
claude
```

## What it costs

A step is one request: reading a file, running a command or writing an answer. In a longer session, most of the input is cached and much cheaper.

With 180,000 input tokens per step, 170,000 of them cached, and 600 output tokens, 100 steps cost about $0.05 on this model (31 December 2026). This is an example, not a promise. With less in the cache, you pay more. [Current prices](https://oaklm.com/models)

[OakLM or DeepSeek's own API](https://oaklm.com/compare/deepseek) compares both and says when DeepSeek is the better choice.

Two ways to see your own numbers:

- The [calculator](https://oaklm.com/calculator) shows what your hours or tokens cost on each model.
- [token-receipt](https://github.com/oaklm/token-receipt) adds up what Claude Code and Codex already used on your computer. Nothing leaves your computer.

```bash
npx @oaklm/receipt
```

## What works

Reading and editing files, running commands, sub-agents, MCP tools and `/compact`.

We would use it for reading code, small fixes, tests and scripts, and keep a bigger model for the hard problems. Check every change before you keep it.

The model is sometimes busy. A request that fails before any answer text arrives is free, and `/model` shows the other models you can use.

## Questions

See the [docs](https://oaklm.com/docs) or write to support@oaklm.com. Never post your API key in an issue.

*OakLM is not affiliated with Anthropic, OpenAI, OpenCode or DeepSeek.*
