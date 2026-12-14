---
name: metagente
description: Write, fix, review and run Metagente agents (.ag files) and their metagente.toml settings. Use whenever the task involves a .ag file, the `metagente` command, or building an AI agent in the Metagente 4GL language (tools, MCP, A2A, link, remote, think).
---

# Metagente

Metagente is a small 4GL for AI agents, run by a single binary called `metagente`. An agent is a text
file ending in `.ag`. Settings (model, keys, addresses, security) live in `metagente.toml`, never in the agent.

This skill targets **Metagente 0.1.5**. You did not learn this language in training. It is NOT Python, YAML
or any language you know. Write only what this file and `references/syntax.md` show. Never guess syntax.

## Workflow (always)

1. Before writing, read `references/syntax.md` if you need anything beyond the cheat sheet below.
2. Start from the closest file in `examples/` and adapt it.
3. Run `metagente check FILE.ag` from the folder that holds `metagente.toml`. It exits 0 when clean and 1
   when it finds a problem. Every problem names the line and gives a `Fix:`. Apply the fix and check again
   until it prints `No problems found`.
4. Only then run it: `metagente run FILE.ag MESSAGE key=value ...`.
5. If `metagente` is not on PATH, say so and ask where the binary is (or build it: `cargo build --release`
   in the Metagente repository gives `target/release/metagente`). Do not hand over unchecked code as if it
   were checked.

`check` proves syntax, declarations, links, parameters and settings. It does not call tools or the model,
so a `think` or an MCP call can still fail at `run`.

## The shape of an agent

```text
agent Weather
  goal "Answer questions about the weather"        # required, one per agent
  tool weather from mcp "npx -y weather-mcp"       # declarations: tool, link, remote, accepts
  accepts ask city                                 # a message and its values; this comment is its description
  on ask                                           # one handler per accepted message
    forecast = weather.forecast city: city
    reply "In {city} it will be {forecast.summary}"
```

- Indentation is exactly **two spaces** per level. No tabs, no four spaces.
- Order inside an agent: `goal`, then declarations, then handlers.
- A file may hold several agents. `metagente run` uses the first one unless you add `--agent Name`.
- An agent can use only what it declares. Every `on X` needs an `accepts X`.
- The values listed in `accepts` are already names inside the handler.

## Cheat sheet

Declarations:

| Line | Meaning |
|------|---------|
| `goal "text"` | Purpose. Required. |
| `tool file` / `tool file "data/"` | `file.read path:`, `file.write path: text:` (inside the project folder, or only that folder) |
| `tool http` | `http.get url:`, `http.post url: body:` give a record with `status`, `text`, `json` |
| `tool state` | `state.set key: value:`, `state.get key:` (memory of the running process: kept between requests under `serve`, gone after each `run`) |
| `tool clock` | `clock.now` gives a record with `text` and `unix`; `clock.wait seconds:` |
| `tool env "NAME" "NAME"` | `env.get name:` for the listed variables only |
| `tool NAME from mcp "command or address"` | An MCP server, called as `NAME.action` |
| `link Name` / `link Name from "path.ag"` | Another Metagente agent, called as `Name.message` |
| `remote Name at "https://..."` | A remote A2A agent, called as `Name.message` |
| `accepts message value value` | A message the agent understands. Values separated by spaces, no commas. |

Statements:

| Statement | Meaning |
|-----------|---------|
| `name = expression` | Keep a value |
| `target.action key: value key: value` | Call a tool, linked agent or remote agent. May end with `within 30 seconds`. |
| `reply expression` | Answer and finish the handler (nothing after it runs) |
| `think "prompt"` | Ask the model; it may use the declared tools. `think "..." using NAME` picks a named model. |
| `if condition` / `otherwise` | Choose |
| `for item in list` | Repeat |
| `fail "message"` | Stop with an error |

Values and tests: text `"..."` with `{name}` and `{record.field}` filled in, `\n` for a line break; many-line
text between `"""` and `"""`; numbers `3`, `2.5`; `yes`, `no`, `nothing`; lists `["a", "b"]`; `@parameters.name`
(text from `[parameters]` in `metagente.toml`). Tests: `is`, `is not`, `is more than`, `is less than`,
`contains`, combined with `and`, `or`, `not`. `nothing`, `""`, `[]`, `no` and `0` count as false.

## What does NOT exist (the mistakes you will be tempted to make)

Each of these was run against Metagente 0.1.5 and is refused by `check`.

| Do not write | Write instead |
|--------------|---------------|
| `else`, `elif`, `otherwise if x` | `otherwise` on its own line, then a nested `if` one level in |
| `==`, `!=`, `>`, `<` | `is`, `is not`, `is more than`, `is less than` |
| `true`, `false`, `null`, `None` | `yes`, `no`, `nothing` |
| `+`, `-`, `*`, `/`, counters | No arithmetic. Use an MCP tool, a linked agent, or `think` |
| `a + b` to join text | `"{a}{b}"` |
| Adding to a list | Build text instead: `report = "{report}\n- {item}"` |
| `list[0]`, `record["x"]` | Only dotted fields: `record.x`. No indexing. |
| `( ... )` around conditions or arguments | No parentheses anywhere |
| `tool.action(key="v")`, commas between arguments | `tool.action key: "v" other: 2` |
| `accepts ask a, b` | `accepts ask a b` |
| `'single quotes'` | `"double quotes"` |
| `while`, `return`, `def`, `function`, `try` | `for item in list`, `reply`, a linked agent, nothing (errors cannot be caught) |
| Negative literals like `-1` | Not available in a literal |
| `tool x from mcp "..." within 60 seconds` | `within` only at the end of a **call** line: `x.action key: v within 60 seconds` |
| A model name, key or provider in the `.ag` file | `metagente.toml` only |
| An `on message` with no `accepts message` | Add the `accepts` line |
| Using `file.read` without `tool file` | Declare every tool, link and remote you call |

Also: the words `agent`, `and`, `at`, `contains`, `fail`, `for`, `from`, `goal`, `if`, `in`, `is`, `link`,
`mcp`, `no`, `not`, `nothing`, `on`, `or`, `otherwise`, `remote`, `reply`, `think`, `tool`, `within`, `yes`
should not be used as names. An argument value is a single value (text, number, list, name, call), not a
comparison. A `"""` text keeps every space and line break exactly as typed, so its continuation lines are
usually written at column 0 (see `examples/thinker.ag`).

## Where the 0.1.5 binary differs from `references/syntax.md`

`references/syntax.md` is the official reference, copied unchanged. Tested against the 0.1.5 binary:

- The reference shows `within N seconds` at the end of a `tool NAME from mcp` line. Metagente 0.1.5 refuses
  it ("I did not expect `within` here"). Put `within` on the call line, or raise `[runtime] timeout_seconds`.
- The reference documents only `\n` as an escape. `\"` inside a one-line text also works in 0.1.5
  (`reply "say \"hi\""` prints `say "hi"`), but it is undocumented: prefer a `"""` text when you need quotes.

When the reference and `metagente check` disagree, `metagente check` wins.

## Patterns

Decide, with a nested choice:

```text
if n is more than 10
  reply "big"
otherwise
  if n is less than 0
    fail "I need a positive number"
  otherwise
    reply "small"
```

Collect results in a loop (there is no list append):

```text
report = "Weather report:"
for city in ["Lisbon", "Porto", "Faro"]
  answer = Weather.ask city: city
  report = "{report}\n- {city}: {answer}"
reply report
```

Guard an input, then let the model write:

```text
if not question
  fail "I need a question"
reply think "Answer in two sentences: {question}"
```

"Make a function": put the job in another agent and `link` it. Its `reply` is the value the caller gets.

Rule of thumb: arithmetic, databases and anything that needs a library go in an MCP tool; a decision
between steps goes in an agent; judging or writing text goes to `think`.

## Commands

```text
metagente new NAME                                  # starter NAME.ag and metagente.toml
metagente check FILE.ag                             # look for problems without running
metagente run FILE.ag MESSAGE key=value ...         # run; add --agent Name for a file with several agents
metagente serve FILE.ag --a2a 8080                  # A2A agent, called elsewhere with `remote`
metagente serve FILE.ag --mcp 9000                  # MCP tools at http://HOST:9000/mcp, named Agent.message
metagente serve FILE.ag --mcp stdio                 # MCP over standard input and output
metagente --version
```

`run` sends every `key=value` as text. To send a list, call the agent from another agent.
`metagente.toml` is looked for in the folder where you start `metagente`, then upward, not next to the
`.ag` file. Run from the project folder.

## Read more when needed

| Need | File |
|------|------|
| Every word, the EBNF grammar, every error message | `references/syntax.md` (the official reference, copied from the repository) |
| `metagente.toml`: `[llm]`, `[llm.NAME]`, `[runtime]`, `[serve]`, `[parameters]`, `[version]`, `[secure]`, `[network]`, `[auth]` | `references/config.md` |
| MCP tools, `link`, `remote`, serving agents, https, tokens | `references/interop.md` |
| Working agents to copy from | `examples/` (all pass `metagente check` on 0.1.5; see `examples/README.md`) |
