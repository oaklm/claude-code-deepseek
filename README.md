# How to use Claude Code with DeepSeek, and what 100 steps cost

Claude Code can run on other models. You keep the same tool and commands, and only the model behind it changes. Here is how to do that with DeepSeek.

*This guide is by [OakLM](https://oaklm.com), the API it uses. DeepSeek's own API works with Claude Code too, and [their guide is here](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code).*

## 1. Get a key

Open [Get your API key](https://oaklm.com/#keys). Add $5 of credit or more, save your sign-in code and create the key. The credit never expires.

## 2. Start Claude Code

You need Node.js 22 or newer. On Windows, use WSL.

```bash
npm install -g @oaklm/cli
oak claude
```

Paste your key when it asks. It opens Claude Code on DeepSeek V4.1 Flash 1214. Your usual `claude` command keeps its own settings and account.

Codex and OpenCode work the same way with `oak codex` and `oak opencode`.

### Without the launcher

Saved provider settings can send your key to the wrong service. If the block finds a conflict or cannot check a linked project, it stops before starting Claude Code and names the file or folder. Use `oak claude` instead.

If your organization manages Claude Code, check with your administrator first. Before sending a message, use `/status` to check that the base URL is `https://api.oaklm.com`.

On macOS, Linux or WSL, run this line in Bash or Zsh and paste your API key when prompted. The terminal hides it.

```bash
printf 'Paste your OakLM API key, then press Enter: '; read -rs OAKLM_API_KEY; echo; export OAKLM_API_KEY
```

In a project folder you trust, run the whole block in the same terminal. It starts one Claude Code session with OakLM and leaves your settings files unchanged.

```bash
(
  set -e
  [ "$OAKLM_API_KEY" ] || { echo 'Not started. Run the key prompt first.'; exit 1; }
  names='ANTHROPIC_|CLAUDE_CODE_(API_KEY|EXTRA_BODY|OAUTH|SUBAGENT_MODEL|USE)|apiKeyHelper|customHeadersHelper|forceLogin'
  dir=$(pwd -P)
  linked=
  set -- "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/settings.json" "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.config.json" "${CLAUDE_CONFIG_DIR:-$HOME}/.claude.json"
  while [ "$dir" ]; do
    set -- "$@" "$dir/.claude/settings.json" "$dir/.claude/settings.local.json"
    if [ -f "$dir/.git" ]; then linked=${linked:-$dir}; fi
    dir=${dir%/*}
  done
  gitdir=$(command env -u GIT_DIR -u GIT_COMMON_DIR git rev-parse --git-common-dir 2>/dev/null) || gitdir=
  if [ "$gitdir" ]; then
    set -- "$@" "$gitdir/../.claude/settings.json" "$gitdir/../.claude/settings.local.json"
  elif [ "$linked" ]; then
    echo "Not started. git cannot find the main checkout of $linked, where Claude Code also reads settings. Use Oak instead: https://oaklm.com/with/claude-code"
    exit 1
  fi
  for dir in /etc/claude-code '/Library/Application Support/ClaudeCode'; do set -- "$@" "$dir/managed-settings.json" "$dir/managed-settings.d"; done
  for who in "" "$USER/"; do set -- "$@" "/Library/Managed Preferences/${who}com.anthropic.claudecode.plist"; done
  for file in "$@"; do
    [ -e "$file" ] || continue
    if [ -f "$file" ]; then
      LC_ALL=C command grep -Eq -- "$names" "$file" && found=0 || found=$?
      [ $found = 1 ] && continue
    fi
    help='Use Oak instead, which works beside that file: https://oaklm.com/with/claude-code'
    case $file in /etc/* | /Library/*) help='Ask whoever manages this computer first.' ;; esac
    echo "Not started. $file can set another API, key or model. $help"
    exit 1
  done
  unset ANTHROPIC_API_KEY CLAUDE_CODE_EXTRA_METADATA $(command env | LC_ALL=C command sed -nE "s/^(($names)[A-Za-z0-9_]*)=.*/\1/p")
  export ANTHROPIC_BASE_URL=https://api.oaklm.com
  export ANTHROPIC_AUTH_TOKEN="$OAKLM_API_KEY"
  export ANTHROPIC_MODEL=deepseek-v4.1-flash-1214
  export ANTHROPIC_DEFAULT_FABLE_MODEL=$ANTHROPIC_MODEL
  export ANTHROPIC_DEFAULT_OPUS_MODEL=$ANTHROPIC_MODEL
  export ANTHROPIC_DEFAULT_SONNET_MODEL=$ANTHROPIC_MODEL
  export ANTHROPIC_DEFAULT_HAIKU_MODEL=$ANTHROPIC_MODEL
  export CLAUDE_CODE_MAX_CONTEXT_TOKENS=1000000
  export CLAUDE_CODE_MAX_OUTPUT_TOKENS=16384
  exec env claude --settings '{"env":{"ANTHROPIC_BASE_URL":"https://api.oaklm.com"}}'
)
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

The same model can also read every pull request on GitHub: [pull-request-review](https://github.com/oaklm/pull-request-review) leaves one comment with the bugs it found and what the review cost.

## What works

Reading and editing files, running commands, sub-agents, MCP tools and `/compact`. The model also reads screenshots and other pictures (PNG, JPEG, WebP and GIF). Paste one, or name the file. PDFs do not work.

We would use it for reading code, small fixes, tests and scripts, and keep a bigger model for the hard problems. Check every change before you keep it.

For a careful review, give it one file at a time. On a very large one it can think until its reply is full. OakLM then asks it once more without thinking, so you get an answer, and your request log marks it, because such an answer can be less careful.

The model is sometimes busy. A request that fails before any answer text arrives is free, and `/model` shows the other models you can use.

## Questions

### Is there a monthly plan for DeepSeek in Claude Code?

OakLM has 30-day plans for $19, $49 and $99. They work in Claude Code, Codex and OpenCode with every model on [our list](https://oaklm.com/models). They are our own plans, not DeepSeek's. [Pricing](https://oaklm.com/pricing) shows how much each one pays for.

### Do I need an email address?

No. You sign in with a random 16-digit code. Save it, because nobody can reset a lost one. The company that handles your payment may ask for your name and email, so a payment is not anonymous.

### Where can I ask something else?

See the [docs](https://oaklm.com/docs) or write to support@oaklm.com. Never post your API key in an issue.

*OakLM is not affiliated with Anthropic, OpenAI, OpenCode or DeepSeek.*
