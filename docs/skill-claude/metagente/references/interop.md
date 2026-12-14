# Agents with tools and other agents (Metagente 0.1.5)

Four ways to reach something outside the handler. All are called the same way: `Name.action key: value`.

| Declaration | What it reaches | Called as |
|-------------|-----------------|-----------|
| `tool NAME from mcp "command"` | An MCP server started as a local program (stdio) | `NAME.tool_name key: value` |
| `tool NAME from mcp "http://host:port/mcp"` | An MCP server at an address | `NAME.tool_name key: value` |
| `link Name` / `link Name from "path.ag"` | Another Metagente agent, loaded in the same process | `Name.message key: value` |
| `remote Name at "http://host:port"` | An A2A agent served elsewhere | `Name.message key: value` |

## MCP tools

```text
agent Vectors
  goal "Do simple vector math with a tool written in another language"
  tool calc from mcp @parameters.calc_command
  accepts average values        # a list of numbers
  on average
    r = calc.mean values: values
    reply r.result
```

- The name after `tool` is yours (`calc`). The action is the tool name the server announces (`mean`).
  Action names may contain dashes or dots and are written as they are: `github.create-issue title: "Hi"`.
- The argument names must be the ones the tool's schema announces. A missing or unknown one is refused.
- A tool that answers with structured content gives a record: reach its fields with a dot (`r.result`).
  Check the server's output schema for the field names; do not assume `result`.
- A slow tool: end the **call** with `within 60 seconds` (`r = calc.mean values: values within 60 seconds`),
  or raise `[runtime] timeout_seconds`. In 0.1.5 `within` is refused on the `tool ... from mcp` line itself.
- A command is split on white space. Keep it relative to the project folder, and put the command in
  `[parameters]` so each computer can change it:

  ```toml
  [parameters]
  calc_command = ".venv/bin/python server.py"
  ```

- Common servers used in the samples: `"uvx mcp-server-fetch"` (read web pages),
  `"npx -y @modelcontextprotocol/server-filesystem ."` (list and read files), `"uvx markitdown-mcp"`
  (convert PDF and DOCX to text).
- When the agent uses `think`, the model may call the declared tools by itself. Name the tool in the prompt:
  `think "Use the fetch tool to read https://en.wikipedia.org/wiki/{city} and ..."`.
- A stdio tool must print only protocol messages to its standard output; anything else goes to standard error.

## link: an agent calls an agent

```text
agent Planner
  goal "Plan a trip using the weather"
  link Weather
  accepts plan city
  on plan
    answer = Weather.ask city: city
    reply "Pack for this: {answer}"
```

- `link Name` looks in this order: the same file, a file next to the calling file, the project's `agents/`
  folder. `link Name from "path.ag"` uses that path exactly.
- The target is found when the line runs, so the other file can change without touching the caller.
- `check` verifies that the target exists and accepts the message with those values.
- The linked agent's `reply` is the value the caller gets. This is how you "make a function".
- Agents that call each other in a circle stop with a clear message.
- A linked agent runs in the context of the caller: it reads the caller's `metagente.toml` and parameters.
- Lists can be passed between agents: `Vectors.average values: [2, 4, 4]`.

## remote: an agent on another process or computer (A2A)

Serve the target:

```text
metagente serve weather.ag --a2a 8080
```

Call it:

```text
agent Trip
  goal "Ask a remote weather agent"
  remote Bob at @parameters.weather_address
  accepts plan city
  on plan
    forecast = Bob.ask city: city within 120 seconds
    reply "Bob says: {forecast}"
```

- The local name (`Bob`) is yours; the message (`ask`) must be one the remote agent accepts.
- The card is at `http://HOST:PORT/.well-known/agent-card.json`. A file with several agents also serves
  each at `/agents/Name/.well-known/agent-card.json`; `--agent Name` picks the top-level one.
- A remote agent that thinks or uses tools is slow: add `within N seconds` to the call.
- Serving is local only unless `--public` is added.

## An agent as an MCP tool

```text
metagente serve facts.ag --mcp 9000        # prints MCP: http://127.0.0.1:9000/mcp
metagente serve facts.ag --mcp stdio       # for programs that start Metagente themselves
```

Every message an agent accepts becomes one tool named `Agent.message`. Another Metagente agent calls it as
`name.Agent.message`:

```text
agent Asker
  goal "Ask the Facts tool"
  tool kb from mcp "http://127.0.0.1:9000/mcp"
  accepts ask topic
  on ask
    reply kb.Facts.lookup topic: topic
```

The comment on an `accepts` line becomes the tool's description, so write one for every served message.

## https

Write `https://` in the address (`remote`, `tool ... from mcp`, `http.get`). To serve over https:

```text
metagente serve weather.ag --a2a 8443 --tls-cert certs/dev-cert.pem --tls-key certs/dev-key.pem
```

To make https mandatory for a name, list it under `[secure]` in `metagente.toml` (see `config.md`). A
self-signed certificate is trusted only through `[network] ca_file` (or, for development,
`allow_self_signed`).

## Tokens

`[auth]` in `metagente.toml` protects served messages with a bearer token checked by a program of yours.
No `.ag` file changes. See `config.md`.

## Which one to use

- Arithmetic, databases, files in other formats, anything that needs a library: an **MCP tool**.
- A decision between steps, or a reusable step: another **agent** with `link`.
- The same, but on another process, computer or language: **`remote`** (A2A) or the agent served with `--mcp`.
- Judging or writing text: **`think`**.

## Typical problems at run time

| Message | Cause | Fix |
|---------|-------|-----|
| `there is no parameter called ...` | `metagente` was started outside the folder of `metagente.toml` | Run from the project folder |
| `I could not start the tool server ...: No such file or directory` | The MCP command does not exist there | Install or build the tool; keep the path relative to the project |
| `` `calc.mean` did not finish within 30 seconds `` | Slow or stuck tool | `within 60 seconds`, or raise `[runtime] timeout_seconds` |
| `the tool ... failed` with a type message | A list was sent as text from the command line | Send the list from another agent |
| `agent X does not accept the message ...` | Wrong message name, or the wrong agent was picked | Use a message from its `accepts`; add `--agent Name` |
| `the message ... needs a value for ...` | A value of `accepts` was not sent | Send `key=value` for every value |
