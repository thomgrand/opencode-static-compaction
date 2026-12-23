# opencode-static-compaction

A small [OpenCode](https://opencode.ai) plugin that compacts sessions at a static token threshold — the same trigger point for every model, zero agent involvement.

OpenCode's auto-compaction threshold varies with each model's effective window and `compaction.buffer`, so the trigger point drifts per model. This plugin measures OpenCode's context-sized usage before every model dispatch and requests compaction at `soft` (default 128000). OpenCode handles compaction and the retained tail. The plugin never summarizes, prunes, or rewrites the transcript itself.

## Install

The plugin loads straight from this repository — no build step, no npm package required.

Option A — let OpenCode manage it (clones from git for you):

```sh
opencode plugin add github:thomgrand/opencode-static-compaction
```

To also set the threshold, use the object form of the entry (see below) with `"package": "github:thomgrand/opencode-static-compaction"`.

Option B — clone it yourself (edit locally, update with `git pull`):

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

`plugins` entries accept npm/Git specs, absolute paths, relative paths resolved from the config file containing the entry, and `file:` URLs. Local paths must be directories. The object form is only needed to set `soft`. A plain string entry runs with the default threshold.

Alternatively, drop a copy of the repo into a plugins auto-discovery directory:

```text
~/.config/opencode/plugins/static-compaction/   # global (index.ts inside)
.opencode/plugins/static-compaction/            # per-project
```

Updates: `git pull` in the clone or `opencode plugin update` for Option A. Changes under watched config directories reload automatically, unwatched local dependencies may require `opencode service restart`.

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

`compaction.keep.tokens` (default `15000`) bounds the retained tail rather than guaranteeing an exact token count. Set it to `0` for no tail,oversized newest message may be summarized:

```jsonc
"compaction": { "keep": { "tokens": 15000 } }
```

Per-project configuration: put the plugin snippet in `.opencode/opencode.jsonc`. Plugin arrays apply from lowest to highest precedence. No extra config file.

Temporarily disable (plugin id is `static-compaction`):

```jsonc
{ "plugins": ["*", "-static-compaction"] }
```

## Use

The plugin should automatiaclly kick-in while you work normally. When the context reaches `soft`, the plugin asks OpenCode to compact, OpenCode applies its summary/native compaction and retained-tail behavior. Manual compaction is still `/compact` (`session.compact`).

Verify the plugin is loaded:

```sh
opencode plugin list
```

## Interplay with OpenCode's native compaction

- Leave `compaction.auto` on as a backstop. Background compaction is on by default, and summaries cost tokens even when unused. The effective window uses `min(limit.input, limit.context)` when both exist. The default reserve is 15%, with a 16k minimum for windows of at least 32k. `compaction.buffer` overrides the reserve, and provider caps may lower the window.
- One step of overshoot past `soft` is possible. The plugin sums `input + output + reasoning + cache.read + cache.write` from the latest assistant with `output > 0`. Billing is separate, and unmeasured messages are not included. Usage reads 0 before the first response and immediately after successful compaction. It also reads 0 while compaction is running. Failed compaction leaves the previous usage in place.
- Summary compaction uses `agents.compaction.model` when set and falls back to the session model. Provider-native compaction always uses the session model.
- Fixed instructions, tools, the summary, and the retained tail still consume context, so choose `soft` with headroom.

## Requirements

OpenCode v2 (uses `ctx.session.hook("context")`, `ctx.session.context`, and `ctx.session.compact`). Development uses `@opencode/plugin` 2.6.7 for type checking. This does not raise the runtime minimum. See the guides for [compaction](https://opencode.ai/docs/compaction/) and [plugins](https://opencode.ai/docs/plugins/).
