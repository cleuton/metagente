# Examples

Every `.ag` file here passes `metagente check` on Metagente 0.1.5 (run from this folder, so that
`metagente.toml` is found). Copy the closest one and adapt it.

| File | Shows | Verified on 0.1.5 |
|------|-------|-------------------|
| `hello.ag` | The smallest agent, `accepts`, `reply`, `fail` | check and run |
| `notes.ag` | `tool file "data/"`, `tool state`, `tool clock`, `if` / `otherwise`, `for`, text put together | check and run |
| `team.ag` | Two agents in one file, `link`, a loop of calls, `--agent` | check and run |
| `mcp-tool.ag` | `tool NAME from mcp @parameters...`, lists as values, `r.result`, `within` on a call | check and run, against `multi-agent-samples/mcp-tools/python/server.py` of the repository |
| `web.ag` | `tool http`, record fields, nested `otherwise` / `if` | check only |
| `thinker.ag` | `think`, `"""` text, `@parameters` prompt, `using NAME` | check only (needs model keys) |
| `remote.ag` | Two `remote` agents with addresses from `[parameters]`, `within`, `think` | check only (needs the remote agents) |
| `metagente.toml` | `[version]`, `[llm]`, `[llm.NAME]`, `[runtime]`, `[serve]`, `[parameters]` | read by every check above |

`check` warns that `FAST_KEY`, `FAST_MODEL`, `STRONG_KEY` and `STRONG_MODEL` are not set until you set them in
your terminal. That is a warning, not a problem.

`mcp-tool.ag` needs a tool server at the command in `calc_command`. The one in the Metagente repository
(`multi-agent-samples/mcp-tools/python`) offers `mean`, `dot` and `scale`.
