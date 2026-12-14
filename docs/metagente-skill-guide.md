# Metagente skill for Claude Code: user guide

This guide shows how to install the `metagente` skill in Claude Code, how to create a Metagente project
with GitHub Spec Kit, and how to go from the specification to running code.

The skill teaches Claude Code the Metagente 0.1.5 language. Without it, the model does not know the
language and invents syntax. With it, Claude Code writes `.ag` files and `metagente.toml`, checks each one
with `metagente check`, and fixes them until no problems are left.

## 1. What is in the skill

The skill files live in the Metagente repository, in the `docs/skill-claude/metagente` folder. Note that the
skill is one level below `docs/skill-claude`: the folder to install is `metagente`, the one that holds
`SKILL.md`.

```text
docs/skill-claude/
└── metagente/
    ├── SKILL.md                 rules, language summary, what does not exist, workflow
    ├── references/
    │   ├── syntax.md            the official language reference (a copy of docs/syntax.md)
    │   ├── config.md            every section of metagente.toml
    │   └── interop.md           link, remote, serve, MCP, https and tokens
    └── examples/
        ├── hello.ag             the smallest agent
        ├── notes.ag             file, state, clock, if, for
        ├── team.ag              two agents joined with link
        ├── web.ag               http
        ├── thinker.ag           think and named models (using)
        ├── remote.ag            remote agents (A2A)
        ├── mcp-tool.ag          an MCP tool that already exists
        ├── metagente.toml       settings for the examples
        └── README.md            what each example shows and how it was verified
```

Three rules of the skill apply to every project:

1. Every `.ag` file goes through `metagente check` before it is called done.

2. Claude Code does not write code in another language, and does not create an MCP server, a script or a
   wrapper, unless you ask for that file by name.

3. When a requirement does not fit the language, it stops and asks instead of working around it.

## 2. Prerequisites

| Tool | What for | How to check |
|------|----------|--------------|
| Metagente 0.1.5 | Check and run the agents | `metagente --version` |
| Claude Code | Generate the code | `claude --version` |
| uv | Install Spec Kit | `uv --version` |
| git | Spec Kit works with branches | `git --version` |
| A model key | Only for agents that use `think` | `echo $ANTHROPIC_API_KEY` |

The `metagente` binary must be on the PATH. The skill tells Claude Code to run `metagente check`, and
without the binary it cannot verify what it wrote.

## 3. Install the skill in Claude Code

Installing means copying the `docs/skill-claude/metagente` folder of the Metagente repository into the Claude Code
skills folder. There is nothing else to configure.

If you do not have the repository yet:

```bash
git clone https://github.com/cleuton/metagente.git
```

There are two places to install it. In the commands below, copy the inner `metagente` folder, not
`skill-claude`. The installed folder is called `metagente`, which is the name of the skill.

**Personal**, for all your projects:

```bash
mkdir -p ~/.claude/skills
cp -r metagente/docs/skill-claude/metagente ~/.claude/skills/metagente
```

**In the project**, for everyone who works on that repository, and it travels with git. Run it inside
your project folder, replacing the path with the place where the Metagente repository was cloned:

```bash
mkdir -p .claude/skills
cp -r /path/to/metagente/docs/skill-claude/metagente .claude/skills/metagente
```

On Windows (PowerShell):

```powershell
Copy-Item -Recurse metagente\docs\skill-claude\metagente "$HOME\.claude\skills\metagente"
```

Check the installation:

```bash
ls ~/.claude/skills/metagente      # or .claude/skills/metagente
# SKILL.md  examples  references
```

The `SKILL.md` file must sit directly inside `skills/metagente/`, not one folder below.

Open Claude Code, type `/` and look for `metagente` in the list. The skill is also loaded by itself when
the task mentions Metagente, an `.ag` file or the `metagente` command.

To update, pull the new version of the repository, delete the installed folder and copy it again:

```bash
cd metagente && git pull && cd ..
rm -rf ~/.claude/skills/metagente
cp -r metagente/docs/skill-claude/metagente ~/.claude/skills/metagente
```

## 4. Create the project with GitHub Spec Kit

Install the Spec Kit CLI once:

```bash
uv tool install specify-cli
```

Create the project, already set up for Claude Code:

```bash
specify init my-project --integration claude
cd my-project
```

In older versions of the CLI the option is called `--ai claude`. To use a folder that already exists, go
into it and run `specify init --here --integration claude`.

Copy the skill into the project **after** the `init`, because it also writes to `.claude/`. If the skill
is already installed in `~/.claude/skills`, this step is optional:

```bash
mkdir -p .claude/skills
cp -r /path/to/metagente/docs/skill-claude/metagente .claude/skills/metagente
```

Save the starting point in git. If Claude Code generates something you do not want, you can go back:

```bash
git add -A
git commit -m "Spec Kit and the metagente skill"
```

## 5. From the specification to the code

Open Claude Code in the project folder:

```bash
export ANTHROPIC_API_KEY=...       # only if the agents use think
claude
```

Inside the session, type `/speckit` to see the commands your version installed. The order is always the
same: constitution, specify, clarify, plan, tasks, analyze, implement.

### 5.1 Constitution: the rules of the project

This is the most important step. The planning phase picks the technology, and without a clear rule Claude
Code may pick Python or TypeScript. Use this text as it is:

```text
/speckit.constitution

1. One language. All the code of this project is Metagente 0.1.5: .ag files and one
   metagente.toml. No other kind of code file may exist in the repository.

2. No other languages. It is forbidden to create, generate or suggest code in Python,
   TypeScript, JavaScript, Go, Java, Rust, shell or any other language. This covers
   tools, MCP servers, test scripts, build scripts, validators, wrappers and examples.
   There are no exceptions.

3. Only tools that already exist. The agents use only the built in tools of Metagente
   (file, http, state, clock, env), think, and other Metagente agents through link or
   remote. Declaring `tool ... from mcp` is forbidden.

4. No workarounds. If a requirement cannot be met with item 3, stop and ask me. The
   only accepted ways out are: change the requirement, or let think handle it. Never
   create a tool to fill the gap.

5. One agent, one job. Each agent lives in its own .ag file, has a single goal and can
   be run by itself with `metagente run`.

6. Settings outside the agents. The model, the names of key variables, addresses and
   time limits live only in metagente.toml. No key is ever written in a file.

7. Verification. An .ag file is done only when `metagente check` answers "No problems
   found". The tests are `metagente check` and `metagente run` commands documented in
   the README and run by hand. There are no test files.

8. Skill. Follow the metagente skill for the syntax. Where the skill and
   `metagente check` disagree, `metagente check` wins.
```

If your project needs an MCP server that already exists, change item 3 and name the server.

### 5.2 Specify: what the system does

Describe what the agents do and why, without talking about technology. A complete example, a README
reviewer with four agents:

```text
/speckit.specify

README Reviewer: a team of four agents that evaluates the README of a project and
delivers a report with improvements.

Why: maintainers of open source projects do not have a first time reader at hand. I
want a quick and repeatable review, from the point of view of someone who has never
seen the project.

Who uses it: the maintainer, from the terminal. The README to review is inside the
project folder.

The agents:
- Reader: receives the path of a file and gives back its text. If the text is empty,
  it stops with a message that names the file.
- Critic: receives the text of a README and judges it as a first time visitor would,
  on five fixed criteria, in this order:
  1. In 10 seconds, is it clear what the project does?
  2. Are the installation steps complete and in the right order?
  3. Is there a minimal example that works by copying and pasting?
  4. Is it clear who the project is for, and who it is not for?
  5. Is it clear how to ask for help or contribute?
  It answers with five lines, one per criterion: good, fair or weak, and one sentence
  that justifies it.
- Editor: receives the text and the evaluation and writes at most five suggestions,
  from the most important to the least important. Each suggestion says where to
  change, the text ready to paste, and why in one sentence. No generic advice.
- Coordinator: receives the path of the README, calls the Reader, the Critic and the
  Editor in that order, builds the report, saves it in REVIEW.md and answers with a
  three line summary and the name of the saved file.

Rules:
- The whole project is pure Metagente: only .ag files and metagente.toml. Code in
  Python or in any other language is forbidden, and so is creating tools or MCP servers.
- The original README is never changed.
- The only file written is REVIEW.md, in the project folder, and only at the end,
  after the three agents have answered. If any of them fails, nothing is written.
- The report has three parts, in this order: evaluation, suggestions, date and time.
- The report is written in the same language as the README.
- Each agent can be called by itself.
- When a file does not exist or an agent fails, Metagente's own error message is
  enough. Errors do not need to be handled or translated.

Acceptance criteria, all verified by hand in the terminal:
- With a README that has no installation section, criterion 2 comes out as "weak" and
  the first suggestion deals with it.
- With a path that does not exist, the message names the path and REVIEW.md is not
  created.
- With an empty file, the Reader stops and REVIEW.md is not created.
- Running twice replaces REVIEW.md.

Out of scope: rewriting the README, reading files outside the project folder, numeric
scores, counts, opening issues, a web interface, automated tests.
```

### 5.3 How to write a spec that fits Metagente

Metagente 0.1.5 is small on purpose. A spec that asks for what the language does not do is what leads the
generator to create tools on the side. Before running `specify`, check:

| The spec asks for | Metagente 0.1.5 | Write it like this |
|-------------------|-----------------|--------------------|
| Adding, counting, averages | Has no arithmetic | Grades in words (good, fair, weak), or let `think` estimate |
| Building a list little by little | Does not add items to lists | A fixed number of items, or accumulated text |
| Handling an error and going on | Errors are not caught | "Metagente's own message is enough" |
| Reading files from anywhere | `tool file` reads only inside the project folder | "The file is in the project folder" |
| Remembering between runs | `tool state` lives only while the process runs | Write to a file, or serve the agent with `metagente serve` |
| Listing a folder, reading a PDF, querying a database | There is no built in tool | Take it out of scope, or allow an existing MCP server in the constitution |
| Automated tests | There is no test framework | "Verified by hand with `metagente check` and `metagente run`" |

### 5.4 Clarify, plan, tasks and analyze

```text
/speckit.clarify
```

Answer the questions. If one of them suggests an external tool, answer no.

```text
/speckit.plan Pure Metagente 0.1.5, as the constitution says. Four .ag files joined with
link and one metagente.toml.
```

Read the plan before going on. It must list only `.ag` files, `metagente.toml` and a README. If any other
language shows up, fix it there, before generating tasks.

```text
/speckit.tasks
```

Every task that creates or changes an `.ag` file must end with `metagente check`. If it does not, ask:
"add `metagente check` as the done criterion of every task that touches an .ag file".

```text
/speckit.analyze
```

It checks that the spec, the plan and the tasks say the same thing and respect the constitution.

### 5.5 Implement: generate the code

```text
/speckit.implement
```

Claude Code writes the agents, runs `metagente check` on each one and fixes what `check` points out.
Metagente's messages give the line, the problem and the fix, and that is what lets the loop close by
itself.

## 6. Check and run the result

Check it yourself, in the project folder:

```bash
ls                                  # only .ag files, metagente.toml, README and the Spec Kit folders
metagente check coordinator.ag      # No problems found
```

Run it:

```bash
cp /path/to/README.md target.md     # the file must be inside the project folder
metagente run coordinator.ag review path=target.md
cat REVIEW.md
```

Each agent by itself:

```bash
metagente run reader.ag read path=target.md
metagente run critic.ag judge text="# My project ..."
```

The message names (`review`, `read`, `judge`) and the file names are the ones Claude Code chose. They
appear in the `accepts` lines of each file and in the generated README.

Go through the acceptance criteria of the spec, one by one, and only then commit:

```bash
git add -A
git commit -m "README Reviewer in Metagente"
```

## 7. Common problems

**Claude Code created a file in Python or another language.** The constitution did not forbid it, or the
spec asked for something the language does not do (see the table in section 5.3). Inside Claude Code:

```text
Delete all code that is not .ag or metagente.toml, and the tasks that created it.
List which requirements of the spec led you to write that tool, without implementing anything.
```

Change the spec at the requirement it points to and run the flow again from `plan`.

**The skill was not used.** Check that the `docs/skill-claude/metagente` folder was copied to
`.claude/skills/metagente/` or `~/.claude/skills/metagente/` and that `SKILL.md` sits directly inside it.
Mention Metagente in the constitution and in the plan: that is what makes the skill load.

**`metagente: command not found`.** The binary is not on the PATH. Claude Code cannot check the code and
should say so. Install Metagente or tell it where the binary is.

**`I did not expect within here`.** `within N seconds` was written on the `tool ... from mcp` line. In
0.1.5 it is accepted only at the end of a call: `x.action key: value within 60 seconds`.

**`... is outside the folder this agent may use`.** The agent tried to read or write outside the project
folder. Copy the file inside, or declare the folder: `tool file "data/"`.

**`there is no parameter called ...`**, or the wrong model was used. `metagente` looks for
`metagente.toml` in the folder where it was started, and in the folders above it. Run it from the project
folder.

**`the language model could not answer: the variable ... is not set`.** Export in the terminal the key
variable named in `metagente.toml`.

## 8. Command summary

```bash
# once
git clone https://github.com/cleuton/metagente.git
mkdir -p ~/.claude/skills
cp -r metagente/docs/skill-claude/metagente ~/.claude/skills/metagente
uv tool install specify-cli

# per project
specify init my-project --integration claude
cd my-project
mkdir -p .claude/skills                                                # optional: the skill inside the project
cp -r /path/to/metagente/docs/skill-claude/metagente .claude/skills/metagente
git add -A && git commit -m "Spec Kit and the metagente skill"
export ANTHROPIC_API_KEY=...
claude
```

```text
/speckit.constitution   rules: only Metagente, no other language
/speckit.specify        what the agents do and why
/speckit.clarify        settle open questions
/speckit.plan           pure Metagente 0.1.5, one .ag file per agent
/speckit.tasks          tasks, each one ending in metagente check
/speckit.analyze        check consistency
/speckit.implement      generate the code
```

```bash
metagente check coordinator.ag
metagente run coordinator.ag review path=target.md
```
