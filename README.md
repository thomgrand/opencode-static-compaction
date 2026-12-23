# opencode-static-compaction

A small [OpenCode](https://opencode.ai) plugin that compacts sessions at a **static token threshold** — the same trigger point for every model, zero agent involvement.

OpenCode's auto-compaction threshold varies with each model's effective window and `compaction.buffer`, so it has no fixed cross-model token threshold. This plugin measures OpenCode context-sized usage before every model dispatch and requests compaction at `soft` (default 128000). OpenCode handles compaction and the retained tail; the plugin does not rewrite the transcript itself.

## Install

The plugin loads straight from this repository — no build step, no npm package required.

**Option A — let OpenCode manage it (clones from git for you):**

```sh
opencode plugin add github:thomgrand/opencode-static-compaction
```

To also set the threshold, use the object form of the entry (see below) with `"package": "github:thomgrand/opencode-static-compaction"`.

**Option B — clone it yourself (edit locally, update with `git pull`):**

```sh
git clone https://github.com/thomgrand/opencode-static-compaction.git ~/tools/opencode-static-compaction
```

Then point a `plugins` entry at the clone — global in `~/.config/opencode/opencode.jsonc`, or per project (below):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    { "package": "/absolute/path/to/opencode-static-compaction", "options": { "soft": 128000 } }
  ]
}
```

`plugins` entries accept npm/Git specs, absolute paths, relative paths (resolved from the config file), and `file:` URLs. Local paths must be directories; bare `~/` is not expanded. The object form is only needed to set `soft` — a plain string entry runs with the default threshold.

Alternatively, drop a copy of the repo into a plugins auto-discovery directory:

```text
~/.config/opencode/plugins/static-compaction/   # global (index.ts inside)
.opencode/plugins/static-compaction/            # per-project
```

Updates: `git pull` in the clone or `opencode plugin update` for Option A. Some local setups need `opencode service restart`; restrictive `plugin.use` policies may require an exact-source allow rule.

## Configure the threshold

The threshold is a plugin option in `opencode.jsonc` (the object form of a `plugins` entry):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    { "package": "github:thomgrand/opencode-static-compaction", "options": { "soft": 128000 } }
  ]
}
```

| Option | Type | Default | Meaning |
| --- | --- | --- | --- |
| `soft` | number (tokens) | `128000` | Ask OpenCode to compact when the session reaches this many tokens. Same value applies to every model. |

`compaction.keep.tokens` (default `15000`) bounds the retained tail rather than guaranteeing an exact token count. Set it to `0` for no tail; an oversized newest message may be summarized:

```jsonc
"compaction": { "keep": { "tokens": 15000 } }
```

Per-project configuration: put the plugin snippet in `.opencode/opencode.jsonc`; plugin arrays apply from lowest to highest precedence. No extra config file.

Temporarily disable (plugin id is `static-compaction`):

```jsonc
{ "plugins": ["*", "-static-compaction"] }
```

## Use

Nothing to learn. Work normally; when the context reaches `soft`, the plugin asks OpenCode to compact. OpenCode applies its summary/native compaction and retained-tail behavior. Manual compaction is still `<leader>c` (`session.compact`).

Verify the plugin is loaded:

```sh
opencode plugin list
```

## Interplay with OpenCode's native compaction

- Leave `compaction.auto` on as a backstop, not a guaranteed earlier trigger. Background compaction is default and summaries cost tokens. The window uses `min(limit.input, limit.context)` when both exist, a 15% default reserve (16k minimum for windows of at least 32k), and any `compaction.buffer` override; provider caps may lower it.
- One step of overshoot past `soft` is possible. The plugin sums `input + output + reasoning + cache.read + cache.write` from the latest assistant with `output > 0`; these context-sized values are not billed totals or a full next-request estimate. Usage reads 0 before the first response, while compaction is running or after success, but not after failure.
- Summary compaction uses `agents.compaction.model` when set, otherwise the session model; provider-native compaction uses the session model.
- Fixed instructions, tools, the summary, and the retained tail still consume context, so choose `soft` with headroom.

## Requirements

OpenCode v2 (uses `ctx.session.hook("context")`, `ctx.session.context`, and `ctx.session.compact`). Development uses `@opencode/plugin` 2.6.7; this does not raise the runtime minimum.
