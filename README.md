# opencode-static-compaction

A small [OpenCode](https://opencode.ai) plugin that requests compaction at a fixed token threshold across models.

OpenCode's automatic threshold varies with each model's effective context window and `compaction.buffer`. This plugin instead reads the transcript before model dispatch, sums OpenCode context-sized usage from the latest qualifying assistant record, and requests compaction at `soft` (default `128000`). OpenCode handles summary or provider-native compaction; the plugin does not rewrite the transcript.

## Install

No build step or npm package is required.

**OpenCode-managed:**

```sh
opencode plugin add github:thomgrand/opencode-static-compaction
```

**Local clone:**

```sh
git clone https://github.com/thomgrand/opencode-static-compaction.git ~/tools/opencode-static-compaction
```

Point `plugins` at the clone's absolute path (`~/` is not expanded in plugin entries):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    { "package": "/absolute/path/to/opencode-static-compaction", "options": { "soft": 128000 } }
  ]
}
```

Entries also accept npm/Git specs, config-relative paths, and `file:` URLs; local paths must be directories. Auto-discovery also works:

```text
~/.config/opencode/plugins/static-compaction/
.opencode/plugins/static-compaction/
```

Update with `opencode plugin update` or `git pull`; some local setups need `opencode service restart`. Restrictive `plugin.use` policies may require an exact-source allow rule. Verify with `opencode plugin list`.

## Configure

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    { "package": "github:thomgrand/opencode-static-compaction", "options": { "soft": 128000 } }
  ]
}
```

`soft` is a number of tokens and defaults to `128000`. A plain string plugin entry uses that default.

`compaction.keep.tokens` (default `15000`) bounds the retained tail; it does not guarantee exact token preservation. Set it to `0` for no tail; an oversized newest message may be summarized.

```jsonc
"compaction": { "keep": { "tokens": 15000 } }
```

Project config belongs in `.opencode/opencode.jsonc`; plugin arrays apply from lowest to highest precedence. Disable the plugin with:

```jsonc
{ "plugins": ["*", "-static-compaction"] }
```

## Native compaction

- Keep `compaction.auto` on as a backstop. Background compaction is default; summaries, including unused ones, cost tokens.
- The effective window is `min(limit.input, limit.context)` when both exist. The default reserve is 15% (16k minimum for windows of at least 32k); `compaction.buffer` overrides it, and provider caps may lower the window.
- The plugin sums `input + output + reasoning + cache.read + cache.write` from the latest assistant with `output > 0`. These context-sized values are not billed totals or a full next-request estimate.
- The counter can overshoot `soft` and reads `0` before the first response, while compaction is running or after it completes, but not after failure. Leave headroom for instructions, tools, the summary, and the tail.
- Summary compaction uses `agents.compaction.model` or the session model; provider-native compaction uses the session model.

## Requirements

OpenCode V2 with `ctx.session.hook("context")`, `ctx.session.context`, and `ctx.session.compact`. Development uses `@opencode/plugin` 2.6.7; this does not raise the runtime minimum.
