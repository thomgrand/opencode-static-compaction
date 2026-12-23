# opencode-static-compaction

A small [OpenCode](https://opencode.ai) plugin that compacts sessions at a **static token threshold** — the same trigger point for every model, zero agent involvement.

OpenCode's automatic compaction threshold varies with each model's effective context window and `compaction.buffer`, rather than providing a fixed cross-model token threshold. This plugin reads the session transcript before agent-loop model dispatches, sums OpenCode context-sized usage from the latest qualifying assistant record, and requests OpenCode compaction when that value reaches `soft` (default `128000`). It does not summarize, prune, or rewrite the transcript itself; OpenCode applies its configured summary or provider-native compaction behavior.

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

Substitute the clone's actual absolute path for `/absolute/path/to/opencode-static-compaction`.

`plugins` entries accept npm package specs, npm-compatible Git specs (`github:...`, `git+ssh://...`), absolute paths, relative paths resolved from the config file containing the entry, and `file:` URLs. Configured local paths must be directories, and bare `~/` is not expanded in this config. The object form is only needed to set `soft`; a plain string entry uses the default threshold.

Alternatively, drop a copy of the repo into a plugins auto-discovery directory:

```text
~/.config/opencode/plugins/static-compaction/   # global (index.ts inside)
.opencode/plugins/static-compaction/            # per-project
```

Updates: run `git pull` in a local clone, or run `opencode plugin update` for Option A. Changes under watched config directories reload automatically; unwatched local dependencies may require `opencode service restart`. A bare `github:...` install stays on its installed revision until explicitly updated; branch and `semver:` ranges can follow updates automatically. If restrictive `plugin.use` policy is enabled, allow the exact Git/URL source; wildcards other than bare `*` do not allow Git/URL plugins.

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

OpenCode keeps a recent tail beside the summary, budgeted by `compaction.keep.tokens` (default `15000`, a non-negative integer). The budget covers the newest estimated rendered messages up to the configured limit; it is not an exact verbatim/token-preservation guarantee. Long tool output can be shortened and attachment data replaced by a description. Set `keep.tokens` to `0` for no tail; if the newest message alone exceeds the budget, OpenCode summarizes it rather than retaining it as a tail.

```jsonc
"compaction": { "keep": { "tokens": 15000 } }
```

For project-local configuration, put the plugin snippet in that project's `.opencode/opencode.jsonc`. Plugin arrays from applicable config files are applied from lowest to highest precedence instead of replacing one another.

Temporarily disable (plugin id is `static-compaction`):

```jsonc
{ "plugins": ["*", "-static-compaction"] }
```

## Use

Work normally. Before agent-loop model dispatches, the plugin reads the session transcript and requests compaction when the recorded value reaches `soft`. OpenCode then applies its configured summary/native compaction and retained-tail behavior. Manual compaction remains available through `session.compact`.

Verify the plugin is loaded:

```sh
opencode plugin list
```

## Interplay with OpenCode's native compaction

- Leave `compaction.auto` on (default) as a backstop, not a guaranteed earlier trigger. OpenCode uses its own prompt estimate and model-specific ceiling; this plugin uses the latest recorded assistant usage sum. Background compaction is on by default, and summary requests—including unused summaries—cost tokens.
- The effective automatic-compaction window is `min(limit.input, limit.context)` when both exist (or the one available). The default reserve is 15%, with a 16k minimum for windows of at least 32k; `compaction.buffer` accepts a percentage or token count and overrides that reserve. Provider-specific caps can further reduce the window, and no usable window means no automatic trigger.
- The plugin sums `input + output + reasoning + cache.read + cache.write` from the latest assistant record with `output > 0`. These are OpenCode context-sized usage fields, with billing calculated separately; native auto-compaction also estimates unmeasured messages. The plugin's value is therefore neither a session-wide billed total nor a full next-request estimate.
- The plugin can overshoot `soft` between checks. Its counter reads `0` before the first response, while a compaction is running, and immediately after one completes, but not after a failed compaction; these values do not guarantee that the next request fits.
- Summary compaction uses `agents.compaction.model` when configured, otherwise the session model. Provider-native compaction uses the session model.
- Fixed instructions, tools, the summary, and the retained tail still consume context, so choose `soft` with headroom.

## Requirements

OpenCode V2 with the V2 plugin API (`ctx.options`, `ctx.session.hook("context")`, `ctx.session.context`, and `ctx.session.compact`). The used APIs are present in 2.0.24 and 2.6.7; `@opencode/plugin` is pinned to exactly `2.6.7` for development/type checking, not as a newly established minimum runtime.
