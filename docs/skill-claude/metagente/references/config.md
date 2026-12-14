# metagente.toml (Metagente 0.1.5)

Everything that changes from one computer to another lives here: the model, the names of key variables,
addresses, time limits, security. An `.ag` file never names a provider, a model or a key, and cannot weaken
anything set here.

Metagente looks for `metagente.toml` in the folder where it was **started**, then in the folders above it.
It does not look next to the `.ag` file. An agent loaded with `link` uses the `metagente.toml` of the agent
that loaded it.

`metagente new NAME` writes a complete, commented file. Prefer starting from that.

## Contents

- [version] minimum version
- [llm] the default model
- [llm.NAME] named models (0.1.5)
- [runtime] time limits
- [serve] ports and certificates
- [parameters] texts read as @parameters.name
- [secure] names that must use https
- [network] certificates and proxy
- [auth] bearer tokens for served messages

## [version]

```toml
[version]
minimum = "0.1.5"     # three whole numbers; a floor, not a range
```

An older Metagente refuses the project instead of running it wrongly. Use `"0.1.5"` whenever the project
has `[llm.NAME]` or `using`; Metagente warns when a named model is set without it.

## [llm]: the default model

Needed only when an agent uses `think`. Without it, `think` stops at `run` with "this agent needs a language
model to think, and none is set up" (`check` does not complain).

```toml
[llm]
provider = "anthropic"               # "anthropic", "openai" or "openai-compatible"
model = "claude-sonnet-5-5"          # the model name the provider gives you
api_key_env = "ANTHROPIC_API_KEY"    # the NAME of the variable that holds the key, never the key
# base_url = "http://127.0.0.1:11434/v1"   # another address: a gateway, or a local model (Ollama)
```

A local model through Ollama:

```toml
[llm]
provider = "openai-compatible"
base_url = "http://127.0.0.1:11434/v1"
model = "llama3.1:8b"
api_key_env = "OLLAMA_KEY"           # any variable; the value is not checked by Ollama
```

The environment variables `METAGENTE_LLM_PROVIDER` and `METAGENTE_LLM_MODEL` override `[llm]` only.

## [llm.NAME]: named models (new in 0.1.5)

Sub-tables of `[llm]`. Chosen in the agent with `think "..." using NAME`. A `think` without `using` still
uses `[llm]`.

```toml
[version]
minimum = "0.1.5"

[llm.fast]
provider = "anthropic"          # required: "anthropic" or "openai" only
model_env = "FAST_MODEL"        # the NAME of a variable holding the model name (or: model = "...")
api_key_env = "FAST_KEY"        # the NAME of the variable holding the key

[llm.strong]
provider = "openai"
model_env = "STRONG_MODEL"
api_key_env = "STRONG_KEY"
```

| Setting | Required | If left out |
|---------|----------|-------------|
| `provider` | yes | an error |
| `model` | `openai`: this or `model_env` | `anthropic`: `claude-sonnet-5-5` |
| `model_env` | see `model` | the file's `model` |
| `api_key_env` | no | `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` |

Rules:

- `model` or `model_env`, never both.
- No `base_url`: a named model always goes to the official address. For another address use `[llm]`.
- No key in the file: `key`, `api_key`, `token`, `secret`, `password` are refused.
- The nickname starts with a letter, has at most 24 letters, digits, `_` or `-`, and is not `provider`,
  `model`, `api_key_env`, `base_url`, a word of the language, or `using`.
- In the agent the nickname is a plain word: `using fast`. Not quoted, not a parameter, not a variable.
- `check` verifies every `using` nickname and warns about unset variables of a model that is used.
- While `metagente serve` runs, an edit of the models needs a restart.

## [runtime]

```toml
[runtime]
timeout_seconds = 30      # how long a tool call may take (one call can override with `within N seconds`)
think_max_steps = 10      # how many steps `think` may take with its tools
```

Raise both for agents whose `think` uses tools many times (reading several files, fetching pages).

## [serve]

```toml
[serve]
a2a_port = 8080
bind = "127.0.0.1"                 # this computer only; `--public` opens it up
# tls_cert = "certs/dev-cert.pem"  # with a certificate and a key, every port answers https only
# tls_key = "certs/dev-key.pem"
```

The flags `--a2a`, `--mcp`, `--tls-cert`, `--tls-key` of `metagente serve` win over this section.

## [parameters]

Texts the agents read as `@parameters.name`, wherever a quoted text is accepted (`goal`, `tool`, `link`,
`remote`, `think`, `reply`, `fail`, a call value, a list, a comparison).

```toml
[parameters]
reader_address = "http://127.0.0.1:8081"
calc_command = ".venv/bin/python server.py"
prompt1 = """
You are a recruiter. Read the resume in {resume} ...
"""
```

- Every value must be text. `retries = 3` is an error; write `retries = "3"`.
- Used as text (`think`, `reply`, `fail`, a call value), `{name}` inside the value is filled in from the
  handler's names. In a declaration (`goal`, `tool`, `link`, `remote`) the value is used exactly as written.
- A parameter that does not exist is an error, and `check` reports it.
- Use parameters for addresses, MCP commands and long prompts, so the `.ag` files do not change between
  computers.

## [secure]

```toml
[secure]
agents = ["Bob", "Researcher"]   # agents you call with `remote`, and agents you serve (case sensitive)
tools  = ["weather", "http"]     # tools reached over an address; "http" is the built in tool
llm    = false                   # true: the model address must be https
```

A listed name called over `http://` is refused before any connection opens. A listed agent is served over
https only (it needs `tls_cert` and `tls_key`) and may only make https calls, also through `link`. A tool
that runs as a local program (stdio) cannot be listed.

## [network] and [network.proxy]

```toml
[network]
ca_file = "certs/dev-ca.pem"       # trust one more authority and keep checking (preferred)
# allow_self_signed = false        # development only; prints a warning on every run
# self_signed_hosts = ["127.0.0.1"]
# llm_allow_self_signed = false    # the same, for the language model only

[network.proxy]
url = "http://proxy.company.com:3128"   # no user name or password inside the address
username_env = "PROXY_USER"             # the NAME of a variable
password_env = "PROXY_PASSWORD"
no_proxy = ["localhost", "127.0.0.1"]
pass_to_tools = false                   # true: give the proxy settings to stdio tool programs
```

With no `url`, the usual `HTTPS_PROXY`, `HTTP_PROXY` and `NO_PROXY` variables are used.

## [auth] (served messages that need a bearer token)

```toml
[version]
minimum = "0.1.4"

[auth]
validator = "python3 validator.py"       # your program: token on standard input, exit 0 = accepted
protect = ["Planner.plan", "Worker.*"]   # Agent.message, or Agent.* for every message of an agent
forward = ["Researcher", "kb"]           # remote agents and http(s) tools that receive the caller's token
cache_seconds = 30                       # 0 to 300 (default 0)
timeout_seconds = 5                      # 1 to 60 (default 5)
```

A protected message answers 401 without an accepted token. No `.ag` file changes. `protect` without
`validator`, or an entry that matches no declared message, is an error.

## Keys

A key is never written in `metagente.toml`. The file holds the **name** of an environment variable, and the
key stays in the shell. Agents cannot read those variables: `tool env` refuses them even when declared.
