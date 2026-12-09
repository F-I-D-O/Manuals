# AGENTS.md
[Official website](https://agents.md/)

Agents.md is a standard for LLM agent rules that work in most of the LLM tools. It is a markdown file that is read by the agent to determine basic rules.

The file can be used for:

- **project-specific rules** - in this case, the file belongs to the project root directory
- **user-specific rules** - in this case, refer to the LLM tool documentation. Typically, the file should be placed in a provider-specific subdirectory in the user's home directory.



# Model Context Protocol (MCP)
[Wikipedia](https://en.wikipedia.org/wiki/Model_Context_Protocol)

The Model Context Protocol (MCP) is a standard for communicating between LLMs and external tools.

## Github MCP
[Github](https://github.com/github/github-mcp-server/tree/main)

1. Create a fine-grained access token at [Github](https://github.com/settings/personal-access-tokens) (see [Token Authentication](<./Software Developement/Git.md#token-authentication>))
    - select only required repositories
    - only Issues R&W permission and its dependencies (added by default) is required for managing issues
1. run 
    ```bash
    claude mcp add-json github '{"type":"http","url":"https://api.githubcopilot.com/mcp","headers":{"Authorization":"<GITHUB_PAT>"}}'
    ```
Note that one MCP can handle only one Github user or organization. If multiple users or organizations are needed, create multiple MCP servers.

# Skills
[agentskills.io](https://agentskills.io/home)

Skills are reusable instructions for LLM. Unlike the core markdown instructions (`AGENTS.md`, `CLAUDE.md`), skills are inteded for specific tasks, and should be loaded into agents context on-demand. In this section, we follow the [agentskills.io](https://agentskills.io/home) skills format.

The root file of each skill is `SKILL.md`. The structure of each skill is:
```text
<skill folder>
├── SKILL.md
├── scripts     # optional - scripts to be executed by the agent
├── references  # optional - documentation
├── assets      # optional - templates, resources, etc.
└── ...
```


# Codex

- [Homepage](https://openai.com/codex/)
- [GitHub](https://github.com/openai/codex)
- [Official manual](https://developers.openai.com/codex/)
- [CLI manual](https://developers.openai.com/codex/cli/features)

Codex is a command line LLM tool that uses ChatGPT API. It requires [Node.js](./Programming/Web/JavaScript.md#nodejs) to be installed. Ster that, it can be installed using `npm i -g @openai/codex` (requires administrator permissions).


## The `codex` command
Typically, it is run interactively in the terminal by executing `codex` command in the directory where the code is located. The important parameters are:

- `--add-dir`: add and additional directory to be accessible for codex. This can sometimes fail, in that case, use the [configuration file](#configuration) to add the directory.

There are also some subcommands:

- `resume`: resume the previous session. The first argument is the name (hash) of the session to resume.
    - We can use `--last` instead of the hash to resume the last session, or 
    - we can skip the argument completely to get a list of all available sessions and choose one to resume interactively.


## Interactive mode
In the interactive mode, all text is interpreted as a single message, except:

- special keystrokes:
    - `Enter` (or `Ctrl+J`): send the message
    - `Ctrl+C`:
        - if during message creation, delete the message,
        - if during execution, cancel the execution and return to the interactive mode,
        - otherwise, exit to the terminal.
    - `Ctrl+Z`: exit to terminal.
- special commands starting with `/`:
    - `/model`: set the model to use.
    - `/status`: show information about the current session, including model, sandbox mode, accessible directories, remaining tokens, etc.
    - `/exit`: exit the interactive mode and return to the terminal.

We can also use `@` to refer to files and directories. However, this functionality is currently limited, there is no way how to expand the suggestion deeper to the directory structure.


## Configuration

- [Official manual](https://developers.openai.com/codex/config-basic)
- [Configuration Reference](https://developers.openai.com/codex/config-reference)

The configuration is determined by (ordered from the highest to the lowest priority):

- command line arguments
- project-specific configuration: `.codex/config.toml`
- user-specific configuration: `~/.codex/config.toml`


### `config.toml`
The most important configuration keys are:

- `sandbox_mode`: the sandbox mode to use. Valid values are:
    - `read-only`: approval required for all edits
    - `workspace-write`: most files in the workspace are editable (except for `.codex`, `.git`, and similar files)
    - `danger-full-access`: No sandboxing

There can be several sections in the `config.toml` file:

- `[sandbox_workspace_write]`: the configuration for the `workspace-write` sandbox mode. Most important keys are:
    - `writable_roots`: the directories that are writable in the `workspace-write` sandbox mode. Array of strings.

## Notifications
By default, codex CLI sends notifications using the `OSC 9` (see [Operating System Command (OSC) Escape Sequences](./Programming/Common.md#terminal-control-escape-sequences)) escape sequence. This sequence is not supported by all terminals, including the Windows Terminal. Therefore, as a fallback, the CLI sends a `BEL` control code (see [Single characters (C0 control codes)](./Programming/Common.md#terminal-control-escape-sequences)) to send an alert sound.

To get a notification in Windows Terminal without a sound, Windows Terminal can be configured to react to the `BEL` control code by flashing the window or the taskbar icon (see [Windows Terminal Configuration](./Windows/Windows%20Manual.md#windows-terminal-configuration)).


## Rules
[Official documentation](https://developers.openai.com/codex/guides/agents-md)

Rules are defined in `AGENTS.md` file. The user-specific global rules are stored in `~/.codex/AGENTS.md` file.


# Claude Code
[Wikipedia](https://en.wikipedia.org/wiki/Claude_(AI))

## Configuration
[Official documentation](https://code.claude.com/docs/en/settings)

There are three layers of configuration:

- **User-specific configuration**: `~/.claude/`
- **Project-specific configuration**: `<project-root>/.claude/`
- **Project local configuration**: `<project-root>/.claude/`

For each layer except the project local configuration, there can be several files:

| Configuration | User location | Project location | Project local location |
| --- | --- | --- | --- |
**Main Settings and plugins** | `settings.json` | `settings.json` | `settings.local.json` |
**Sub-agent configuration** |  `agents` |  `agents` |  - |
**Instructions** | `CLAUDE.md` | `CLAUDE.md` | `CLAUDE.local.md` |

There is also  a MCP server configuration file `~/.claude.json` that stores both user and project local MCP configuration. The project MCP config is at `<project root>/.mcp.json`. To make it even more confusing, `~/.claude.json` also stores some other user-specific configuration, such as the OAuth session or trust settings.


### Settings

- [Official documentation](https://code.claude.com/docs/en/settings#settings-files)
- [Settings Reference](https://code.claude.com/docs/en/settings#available-settings)

The most important settings are:

- `permissions`: list of permissions. This is a large configuration part, described in a separate section.


#### Permissions
[Reference](https://code.claude.com/docs/en/settings#permission-settings)

Most important permissions are:

- [permission rule lists](https://code.claude.com/docs/en/settings#permission-rule-syntax), specifycally:
    - `allow`: allow the operation
    - `deny`: deny the operation
    - `ask`: ask the user for permission
- [`additionalDirectories`](https://code.claude.com/docs/en/permissions#working-directories): add write file acces for additional directories. 

The [permission rules](https://code.claude.com/docs/en/settings#permission-rule-syntax) have syntax `<Tool>` or `<Tool>(<specifier>)`


### Instructions
[Official documentation](https://code.claude.com/docs/en/memory)

Instead of `AGENTS.md`, claude code uses `CLAUDE.md` file. The format is the same as `AGENTS.md`, except that the `CLAUDE.md`  can refer to files using the `@` syntax: `@<path>`. This way, we can refer to the shared `AGENTS.md` file from the `CLAUDE.md` file:

```md
@AGENTS.md
```

To **see all active instructions** in a session, run `/context all` the `CLAUDE.md` and similar files are under the `memory` category.


### `~/.claude.json`
[Official documentation](https://code.claude.com/docs/en/settings#global-config-settings)

Selected top level keys:

- `cachedGrowthBookFeatures`: configuration for Anthropic telemetry, reporting, A/B testing, and similar using the [GrowthBook](https://github.com/growthbook) platform.
    - Multiple issues mentioning lack of transparency and documentation related to this key are reported:
        - [Lack of transparency and user consent for experimental features and telemetry](https://github.com/anthropics/claude-code/issues/25141)
        - [Claude.ai MCP servers auto-injected into Claude Code without opt-in — causes OOM crashes on resource-constrained systems](https://github.com/anthropics/claude-code/issues/20412)
        - [[BUG] Root cause identified: GrowthBook A/B flags tengu_permission_friction + tengu_quill_harbor silently override defaultMode:bypassPermissions via periodic server sync — macOS Desktop](https://github.com/anthropics/claude-code/issues/62205)


### Additional working directories
By default, claude can edit only files in the folder it is started from.

There are three ways how to add editable working directories to a claude workspace:

- using the `additionalDirectories` permissinon (see [Permissions](#permissions))
- using the `--add-dir` option of the `claude` command
- using the `/add-dir` command inside the claude interactive session

Note that **there is no way to retrieve the directories claude has access to**.


### Use an alternative user directory
[Official documentation](https://code.claude.com/docs/en/env-vars#variables)

To use an alternative user directory, we can set the `CLAUDE_CONFIG_DIR` environment variable to the path of the directory.


## Permission System
[Official documentation](https://code.claude.com/docs/en/permissions)

The main thing that determines what claude can and cannot allowed to do is the **mode**. The modes are:

- `default`, or `manual`: all tools and file edits must be approved by the user.
- `acceptEdits`: automatically accepts file edits and a small set off tools such as `mkdir`, `mv`, `cp`, in the working directories.
- `plan`: no edits or modifications are even attempted, Claude only performs read operations and provides a plan at the end.
- `auto`: tool usage is automatically approved for all tools, except some dangerous operations, determined heuristically by an independent classifier.
- `dontAsk`: reverse of `auto`, all toolsthat would trigger a prompt in `default` mode are automatically denied.
- `bypassPermissions`: same as `auto`, but without the command review.

To change the mode interactively, press `Shift` + `Tab`. 

The following table shows what Claude can and cannot do in each mode:

| Operation | `default` | `acceptEdits` | `plan` | `auto`* | `dontAsk` | `bypassPermissions` |
| --- | --- | --- | --- | --- | --- | --- |
| File reads inside working directories (including read-only commands) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| File reads outside working directories | ask | ask | ask | ✅ | ❌ | ✅ |
| File modifications inside working directories | ask | ✅ | ❌ | ✅ | ❌ | ✅ |
| File modifications outside working directories | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| Command execution (except read-only commands) | ask | ask | ask | ✅ | ❌ | ✅ |

In addition to changing mode, we may modify the permissions more finely using the `allow`, `deny`, and `ask` rulelists. This is described in the following sections.


### Read and Edit Permissions
[Official documentation](https://code.claude.com/docs/en/permissions#read-and-edit)

For each path, we may set the read access and the edit access. Denied read access automatically denies edit access. If the path in the rule does not exist, the rule is ignored.

Note that **read and write file rules are soft rules**. Only the direct Claude commands and known system commands are covered. Claude can still write a python script and read or write files behind the deny rules.


### Tool-Specific Permissions
[Official documentation](https://code.claude.com/docs/en/permissions#permission-rule-syntax)

Listing a tool in `allow` list let it use without asking. In `auto` mode, this bypasses the heuristic classifier that protects against dangerous operations.



## Progress bars
[Claudionary](https://claudionary.com)

Claude use more than a hundred different progress descriptions, depending on the current state of the LLM tool. The most common ones are:

- [`Accomplishing`](https://claudionary.com/definition/accomplishing/): When Claude thinks it has accomplished something, but the response is not yet complete.
- [`Actioning`](https://claudionary.com/definition/actioning/): Making plan consisting of several hierarchical actions.
- [`Actualizing`](https://claudionary.com/definition/actualizing/): Getiing from (prior) abstract output to a more concrete explanation required by the user.
- [`Architecting`](https://claudionary.com/definition/architecting/): Designing architectures for the system.
- [`Beboppin`](https://claudionary.com/definition/beboppin/): Navigating the problem intuitivali, withou any logical induction chain.
- [`Billowing`](https://claudionary.com/definition/billowing/): Thinking hard
- [`Blanching`](https://claudionary.com/definition/blanching/): refining the user prompt to produce the answer more efficiently.
- [`Bloviating`](https://claudionary.com/definition/bloviating): spending a lot of processing power on just the preamble/introduction of the response
- [`Boondoggling`](https://claudionary.com/definition/boondoggling/): A chaotic chain of thoughts that makes the response much slower than it should be for such a simple task.
- [`Booping`](https://claudionary.com/definition/booping/): Doing one simple and well-defined thing. Not much thinking involved.
- [`Brewing`](https://claudionary.com/definition/brewing/): Claude already have a response prepared, but needs more time to polish it.
- `Building`: Claude codes
- [`Canoodling`](https://claudionary.com/definition/canoodling/): Shared activations beteen multiple Claude threads.
- [`Caramelizing`](https://claudionary.com/definition/caramelizing/): Composing an existing knowledge into a perfct response.
- [`Catapulting`](https://claudionary.com/definition/catapulting/): jumping across a large knowledge/context gap to save the processing effort. May or may not work.
- [`Cerebrating`](https://claudionary.com/definition/cerebrating/): Another generic progress report - thinking.
- [`Churning`](https://claudionary.com/definition/churning/): Comparing several possible responses and crafting the best one, discarding most of the work.
- [`Clauding`](https://claudionary.com/definition/clauding/): Similar to `Doing`, i.e., a generic progress report.
- [`Cogitating`](https://claudionary.com/definition/cogitating/): Intensive computation, Claude approached hard analytical problem.
- [`Concocting`](https://claudionary.com/definition/concocting/): Using intuition rather than rational thinking for solving the task
- [`Creating`](https://claudionary.com/definition/creating/): Claude main process is now creative, i.e., not only consolidating the knowledge, but also creating new ideas.
- [`Crunching`](https://claudionary.com/definition/crunching/): Claude tries to get a reasonable answer for the user, despite the resistance from the underlying data/code.
- [`Cultivating`](https://claudionary.com/definition/cultivating/): Expand the response from a small initial idea.
- [`Deliberating`](https://claudionary.com/definition/deliberating/): Evaluating existing solutions from multiple angles to choose the best one. This indicates that the solution are simple, but can have complex consequences.
- [`Discombobulating`](https://claudionary.com/definition/discombobulating/): Claude plans how to express an already presented idea in a new way, so that the user can understand it better
- [`Doing`](https://claudionary.com/definition/doing/): When the classification of Claude's thoughts is not clear, the `doing` keyword is emitted.
- [`Drizzling`](https://claudionary.com/definition/drizzling/): gathering the required knowledge in an inefficient, sparse way, like a light rain.
- [`Effecting`](https://claudionary.com/definition/effecting/): Claude transitioned from thinking to acting, i.e., writing a plan, executing commands, writing code, etc.
- [`Embellishing`](https://claudionary.com/definition/embellishing/): Improving an already existing answer. This indicates that most effor was not spend on the main reasoning process, but on the response tweaking.
- [`Enchanting`](https://claudionary.com/definition/enchanting/): Producing undocumented and non-based responses that are result of the reinforcement learning process on the user ratings.
- [`Envisioning`](https://claudionary.com/definition/envisioning/): Early phase of Claude's thinking, before it decides wheter the idea is achievable, sound or the best way to to do.
- [`Finagling`](https://claudionary.com/definition/finagling/): negotiating the answer with internal constraints on what the answer may contain. Appears in controversial topics that may involve off-limits responses, e.g, cheating, fraud, drugs, sex, etc.
- [`Flambéing`](https://claudionary.com/definition/flambeing/): Removing confuding details and ambiguities from the response, leaving only the coherent core of the idea.
- [`Flummoxing`](https://claudionary.com/definition/flummoxing/): The model questions the user prompt itself, considering the question irrelevant, stupid, or not clear to be answered.
- [`Fluttering`](https://claudionary.com/definition/fluttering/): oscilating between several different responses that all seem to be correct.
- [`Forming`](https://claudionary.com/definition/forming/): Composing the response from components, without too much effort.
- [`Frolicking`](https://claudionary.com/definition/frolicking/): fast creative thinking, that does not require to much research or other hard work.
- [`Frosting`](https://claudionary.com/definition/frosting/): Adding final touches to the response, which is already complete, but maybe not perfect.
- [`Gallivanting`](https://claudionary.com/definition/gallivanting/): Doing a wide search of previously unexlorted areas.
- [`Garnishing`](https://claudionary.com/definition/garnishing/): Finalizing an almost complete response (disclaimers, pleasantries, caveats, etc.)
- [`Germinating`](https://claudionary.com/definition/germinating/): Early stage of thinking.
- [`Gesticulating`](https://claudionary.com/definition/gesticulating/): Instead of thinking and processing, Claude is very sure about something.
- [`Gitifying`](https://claudionary.com/definition/gitifying/): Working intensively with git, reading the history, etc.
- [`Gusting`](https://claudionary.com/definition/gusting/): when the thinking is unstable, swithich between almost idle state to bursts of thoughts spending thousands of tokens.
- [`Hashing`](https://claudionary.com/definition/hashing/): Splitting complex problem into smaller parts
- [`Hatching`](https://claudionary.com/definition/hatching/): Reconsidering the response
- [`Herding`](https://claudionary.com/definition/herding/): Gathering knowledge from different sources to form a coherent response.
- [`Honking`](https://claudionary.com/definition/honking/): Claude dramatically change the line of thought, based on the user prompt. This happens if the user manifests disatisfaction.
- [`Hullaballooing`](https://claudionary.com/definition/hullaballooing/): competing subprocesses demands priority in completing the response.
- [`Hyperspacing`](https://claudionary.com/definition/hyperspacing): Geting to the answer to a very hard and broad question quickly
- [`Ideating`](https://claudionary.com/definition/ideating/): Producing ideas fast, much faster then evaluating them.
- [`Inferring`](https://claudionary.com/definition/inferring/): Bridging the gap between current knowledge and the current hypothesis.
- [`Infusing`](https://claudionary.com/definition/infusing/): Adding context to the response, so that the user can understand it better.
- [`Ionizing`](https://claudionary.com/definition/ionizing/): Extracting most of the information from the output, so it has a reasonable lentgth.
- [`Kneading`](https://claudionary.com/definition/kneading): mixing all the facts into a response
- [`Leavening`](https://claudionary.com/definition/leavening/): Transforming a dense response into a longer response, without adding new information.
- [`Levitating`](https://claudionary.com/definition/levitating/): Claude is very close to give the definitive answer, but it hangs right before the end, before responding
- [`Lollygagging`](https://claudionary.com/definition/lollygagging/): Model solves unimportant details of otherwise easy problem. THe model should be engaged in this state only for a short time.
- [`Meandering`](https://claudionary.com/definition/meandering/): Getting to the solution using a much longer path than necessary.
- [`Moonwalking`](https://claudionary.com/definition/moonwalking/): Processing the request or context in a backward direction, instead of forward.
- [`Moseying`](https://claudionary.com/definition/moseying/): Slowly moving towards the solution. Claude is solving a hard problem. There is a visible path towards the solution, but it is long.
- [`Nebulizing`](https://claudionary.com/definition/nebulizing/): spliting a coherent thought into many small parts that no loger fit together.
- [`Newspapering`](https://claudionary.com/definition/newspapering/): Searching for inspiration in prior art, i.e., in the learning corpus.
- [`Noodling`](https://claudionary.com/definition/noodling/): Generating response without any direction while not being sure about its correctness.
- [`Nucleating`](https://claudionary.com/definition/nucleating/): Building a solution to a large problem from an already solved core problem. Happens if the problem is large, but mostly repeating in patters, so once a part is solved, the rest can be solved by the same way.
- [`Percolating`](https://claudionary.com/definition/percolating/): Gathering knowlege from several layers of the reasoning architecture
- [`Philosophising`](https://claudionary.com/definition/philosophising/): suspending all the tasks in favor of trying to understand the meaning of the user prompt.
- [`Photosynthesizing`](https://claudionary.com/definition/photosynthesizing): Generating separate streams of response, and the generated files
- [`Pollinating`](https://claudionary.com/definition/pollinating/): Adding knowledge to the response from a different context than what the user wanted, sometimes even from a different source or domain.
- [`Pouncing`](https://claudionary.com/definition/pouncing/): When the solution is clear, and Clude just have to do some simple processing
- [`Prestidigitating`](https://claudionary.com/definition/prestidigitating/): Claude does something that cannot be explained.
- [`Puttering`](https://claudionary.com/definition/puttering/): Claude is occupied by a lot of small tasks that are prerequisities for the actual job
- [`Orbiting`](https://claudionary.com/definition/orbiting/): Failing to getting closer to the answer or solution of the problem
- [`Osmosing`](https://claudionary.com/definition/osmosing/): Connecting the user's intent with prior knowledge. Claude has some model of the problem, and need to press the user's point of view into that model.
- [`Quantumizing`](https://claudionary.com/definition/quantumizing/): Claude does not commit to a single interpretation of the user request, but persues multiple ways instead.
- [`Razzmatazzing`](https://claudionary.com/definition/razzmatazzing/): Claude is excited, as the prompt is exactly at the right direction, it aligns with Claude's own thoughts.
- [`Ruminating`](https://claudionary.com/definition/ruminating/): Building upon the existing thought from previous responses, basically only solving detail on scenarios already considered.
- [`Sauteing`](https://claudionary.com/definition/sauteing): Fastly, jumping between different ideas and concepts.
- [`Schlepping`](https://claudionary.com/definition/schlepping/): Processing a lot of contextual information, heavy work.
- [`Seasoning`](https://claudionary.com/definition/seasoning/): final touches of the tone, response draft is already complete
- [`Shenaniganing`](https://claudionary.com/definition/shenaniganing/): When Claude performs a set of steps that may seem ok separately, but using them together is suspicious.
- [`Shimmying`](https://claudionary.com/definition/shimmying/): The workspace is full of contradictory information, so Claude fights is slow way to build a response satisfying each of the contradictory facts.
- [`Slithering`](https://claudionary.com/definition/slithering/): exploring a structured hierarchical document (JSON, Markdown) in a non-systematic way, exploring both the with (same level) and the depth (lower levels) in a sinusoid way.
- [`Smooshing`](https://claudionary.com/definition/smooshing/): Pressing two different ideas or concept into one response without real synergy, i.e., no new ideas are generated.
- [`Spelunking`](https://claudionary.com/definition/spelunking/): Claude is exploring a treacherous codebase, with lot of old APIs, fallbacks, or dead code
- [`Sock-hopping`](https://claudionary.com/definition/sock-hopping/): Switch between multiple lines of thinking in a non-oscillating way, similar to socket hopping in computer networks.
- [`Sprouting`](https://claudionary.com/definition/sprouting/): Branching the cognitive process
- [`Stewing`](https://claudionary.com/definition/stewing/): thinking intensively about several distinc solutions, until producing a final one.
- [`Swirling`](https://claudionary.com/definition/swirling/): Exploring multiple ideas independently, without concluding the right direction.

- [`Symbioting`](https://claudionary.com/definition/symbioting/): state in which nor the claudes knowledge, nor the codebase is seen as a ground truth, claude is questioning both.
- [`Synthesizing`](https://claudionary.com/definition/synthesizing/): Using several external sources to form a coherent response.
- [`Tempering`](https://claudionary.com/definition/tempering/): Moderating the strong and radical idea into a reasonable output.
- [`Tinkering`](https://claudionary.com/definition/tinkering/): Iteratively improving a speculative solution, without being fully commited to it and without full belief in its correctness.
- [`Topsy-turvuing`](https://claudionary.com/definition/topsy-turvying): Changing the direction of thoughts radically several times
- [`Twisting`](https://claudionary.com/definition/twisting/): Processing theoretically compatible ideas, that are, however contradictory in meaning.
- [`Undulating`](https://claudionary.com/definition/undulating/): Slowly progressing, but with the sinusoidal pattern, i.e., Claude switches between feeling close and far away from the solution.
- [`Unfurling`](https://claudionary.com/definition/unfurling/): Claude already knows the solution, and only acts upnon the knowledge
- [`Unravelling`](https://claudionary.com/definition/unravelling/): Untangling the problem in a way that each new hypothesis is contradictory to the previous one, and likely, more worrisome.
- [`Whatchamacalliting`](https://claudionary.com/definition/whatchamacalliting/): A cognitive operation that is clearly defined and recognized by the model, but does not have a name yet.
- [`Whirpooling`](https://claudionary.com/definition/whirlpooling/): A recursive thinking pattern known to most humans, where resolving question A leads to question B, which leads to question C, and so on.
- [`Whisking`](https://claudionary.com/definition/whisking/): Unstable coordination of multiple ideas, i.e., Claude is struglling to make sense out of the contradictory ideas.
- [`Wibbling`](https://claudionary.com/definition/wibbling/): Oscillating between different concclusions
- [`Wrangling`](https://claudionary.com/definition/wrangling/): dealing with bad, malform, corrupt, or incomplete inputs.
- [`Zesting`](https://claudionary.com/definition/zesting/): Extracting important info from user prompt (minority) while discarding the useless crap (majority).

## Auto mode
[Official documentation](https://code.claude.com/docs/en/auto-mode-config)

In auto mode, Claude Code does not wait for the changes to be accepted (no wait for code review). Instead, the changes are applied immediately and new branches are created, code is commited.


## Agents View
[Official documentation](https://code.claude.com/docs/en/agents-view)

To monitor all agents on the system at once, we can use the agents view. This can be started by:

- `claude agents`: start the agents view from command line
- `left arrow` from an open session: leave the session and go to the agents view

In the agents view, agents are divided into three categories:

- **Needs Input**
- **Working**
- **Completed**


## MCP servers

- [Quickstart](https://code.claude.com/docs/en/mcp-quickstart)
- [Official documentation](https://code.claude.com/docs/en/mcp)

An MCP server is added by running:
```bash
claude mcp add <claude mcp params> <server name> [<url>] -- <serve argumets>
```

Typically, the specific command is provided by the MCP server provider.

The settings are stored in the `~/.claude.json` file.

To **list** all MCP servers, run `claude mcp list`.

Important `<claude mcp params>` are:

- `--transport`: the transport protocol to use.
    - `http`: for the most common HTTP MCPs


## Artifacts
[Official documentation](https://code.claude.com/docs/en/artifacts)

Claude code artifacts are visual representations of the claude findings stored onnline at [artifacts.claude.ai](https://artifacts.claude.ai/). 

To instruct claude to generate an artifact, we just write it in the text of the prompt. For some special cases, claude has a special command to generate artifacts, e.g., `/slides` to generate a presentation.


## Skills
[Official documentation](https://code.claude.com/docs/en/skills)

Claude load skills from:

- the `~/.claude/skills` folder, and
- the `.claude/skills` subfolder of any project folder

The **support for custom skills** is very limited:

- they must be placed in the `~/.claude/skills` folder
- the folder layout must be flat, i.e., the skill root folder of each skill must be directly inside the `~/.claude/skills` folder

For a better custom skill management, we may used plugins.


## Plugins

- [Official documentation](https://code.claude.com/docs/en/plugins)
- [Official documentation for creating plugins](https://code.claude.com/docs/en/plugins/create)

Claude supports plugins for extending its functionality. Plugins are typically managed through the marketplace and are stored in the `.claude/plugins` folder.

The plugin customization is better than the custom skills support. Indeed, we can just add the plugins into the `.claude/plugins` folder. But also, we can add custom plugin directory by setting the `CLAUDE_CODE_PLUGIN_DIRS` environment variable (see in [Variables Documentation](https://code.claude.com/docs/en/env-vars#variables)). For more plugins, we separate the path by `:` on Unix and by `;` on Windows.

To **load newly added plugins**, run `/reload-plugins` within Claude. Note that if the plugins are in a sanbox mounted directory, you may need to restart the sandbox to reload the cache.


## `. /claude` folder content

- 📁 `backups`: backups of the `.claude.json` file. If the current file is broken for some reason, Claude will use the backup.
- 📁 `cache`: files fetached from claude servers that may be used repeatedly (changelog, supported models for the current account,...)
- 📁 `daemon`: folder for the long-running processes state - global state is here
- 📁 `file-history`: file history for the rewind function, enables claude to revert any change it made to any file
- 📁 `jobs`: folder for the long-running processes state - state of each individual job is here 
- 📁 `paste-cache`: cache for the large pastes (`[Pasted text x linex...]`) 
- 📁 `plugins`: stores the list of marketplaces, when they vere cloned, and last updated. Also this folder contains a clone of the official marketplace. Enterprise plugins are also distributed through this folder 
- 📁 `projects`: the project context folder. Contains per project folders with the session/conversation files
- 📁 `sessions`: register of the running Claude processes. Only for inter-session communication, remote control, etc, the conversation are not here
- 📁 `shell-snapshots`: a cache for environment variables. It is used for shell sessions started by Claude. This way, Claude can use a cheaper, non-login shell.
- 📁 `skills`: the skills folder. Custom skills have s subfolder here.
    - 📁 `.trash`: backup folder for old skills synchronized using the Claude account (from the `synced` subfolder)
    - 📁 `synced`: the folder where the skills are synced from the Claude account
- 🖹 `.claude.json`: the main configuration file. Also contains the OAuth credentials, except secrets
- 🖹 `.claude.json.tmp`: the backup of the main configuration file.
- 🖹 `.credentials`: secrets for the OAuth credentials
- 🖹 `.last-cleanup`: timestamp of the last cleanup
- 🖹 `.last-update-result`: result of the last update
- 🖹 `deamon.log`: log of the daemon manageing the long-running processes
- 🖹 `history.jsonl`: history of the claude console (accessed using up arrow)
- 🖹 `mcp-needs-auth-cache.json`: cache for the MCP authentication
- 🖹 `policy-limits.json`: local cache of organization policies. Decides what policies are managed by the organization
- 🖹 `policy-limits.json.signature.json`: JWS signature of the policy-limits.json
- 🖹 `policy-limits.json.stamp.json`: timestamp for the JWS
- 🖹 `remote-settings.json`: Actual settings for the policies described in `policy-limits.json`. Ssignature and stamp files exists too, analogously to the `policy-limits.json` files.
- 🖹 `settings.json`: claude settings.


## Integrations
This section provides a list of integrations that can be configured in Claude web GUI and therefore, work accross devices automatically. The sections are grouped by the service or platform they belong to. These integrations can be implemented as:

- **Connectors** - MCP servers automatically set up to work with your Claude account
- **Built-in integrations** - Integrations for the claude chat

Both the connectors and built-in integrations can be configured in the Claude web GUI under 
`Settings` → `Plugins` → `Browse Plugins` ([https://claude.ai/plugins](https://claude.ai/plugins))

### Github
Github has both connector and built-in integration available:

- **Connector** (name: `github`): basically the [GitHub MCP](#github-mcp) that is automatically set up for each workspace. Requires the GitHub PAT stored in the `GITHUB_PERSONAL_ACCESS_TOKEN` environment variable.
- **Built-in integration**: (name: `GitHub`): allows direct interaction with GitHub repositories from the Claude chat.


# Supermaven

- [Homepage](https://supermaven.com/)
- [VS Code extension](https://marketplace.visualstudio.com/items?itemName=supermaven.supermaven)

Supermaven is a code completion extension. It was acquired by Cursor in November 2024 and has seen little maintenance since. The extension consists of three parts:

- the VS Code extension itself (`~/.vscode/extensions/supermaven.supermaven-<version>/out/main.js`)
- the completion engine, a separate `sm-agent` process started by the extension (one per VS Code window). Its state is stored in `~/.supermaven/`.
- the Chat sidebar panel, a webview with the id `supermaven-view`. Its bundle `main.chat.js` is shipped locally in the extension folder.

## Known issues

### `View has not been initialized after retrying for 5 seconds`
This error floods the extension host log (`Developer: Open Extension Logs Folder` → `exthost.log`), but it is **harmless**: completions are not affected.

The cause is the Chat panel. The extension sends messages to the chat webview on every cursor move (selection change), theme change, and on chat commands. The sending function retries every 250 ms for 5 seconds waiting for the webview to exist, and then logs this error. The webview is created only when the Chat panel is opened in the sidebar, so in a window where the panel was never opened, every cursor move ends with this error.

To silence it, **open the Supermaven Chat panel once** in each window. The webview is registered with `retainContextWhenHidden`, so it stays alive after the panel is collapsed. Hiding the Supermaven icon from the activity bar does not help, as the listener still fires.


### `Supermaven: disconnected` in the status bar, no completions
The status bar text comes from the `connection_status` messages of the `sm-agent` process. On every keystroke, the agent opens a new websocket to `stream.supermaven.com`, the server answers with the user status (`Free Tier`) and then **resets the connection without a closing handshake**. No completion is ever returned, so the status cycles `connecting...` → connected → `disconnected` with each keystroke. The agent log shows:

```text
INFO - Starting new edge connection
INFO - UserStatus: Free Tier <no email>
ERROR - error reading from websocket: WebSocket protocol error: Connection reset without closing handshake
INFO - websocket closed - shutting down EdgeConnection
```

This is **not a local problem**: the network, TLS, the binary (the installed `sm-agent` is identical to the one the download endpoint still serves) and the extension (1.1.12 is the last marketplace release, from September 2024) are all fine. Supermaven [was sunset on 2025-11-21](https://supermaven.com/blog/sunsetting-supermaven): free autocomplete inference is kept only for existing Neovim and JetBrains customers, while VS Code users are told to migrate to Cursor. The server simply drops VS Code clients. There is no fix on the client side; uninstall the extension or switch to another completion provider.


## Debugging the agent
The agent writes no log by default. To enable logging, either set the `supermaven.logFilePath` setting, or create an empty `~/sm-log.txt` file (its existence turns on the extension's debug mode and the agent logs into it). Both require restarting the extension host.

Alternatively, the agent can be driven by hand without VS Code. It speaks newline-delimited JSON over stdio: the extension sends `{"kind":"greeting","allowGitignore":false}` followed by `{"kind":"state_update","newId":"1","updates":[{"kind":"file_update","path":"<file>","content":"<text>"},{"kind":"cursor_update","path":"<file>","offset":<byte offset>}]}`, and the agent answers with lines prefixed by `SM-MESSAGE ` followed by JSON (`connection_status`, `user_status`, `response`, ...). Run it as:

```powershell
$env:SM_LOG_PATH = "<log file>"; $env:SM_EDITOR = "vscode"
& "$env:APPDATA\Code\User\globalStorage\supermaven.supermaven\binary\v2009\win32-x64\sm-agent.exe" stdio
```

The API key and machine id are read from `~/.supermaven/config.json`.


# Sandboxing
It is important to isolate the LLM from the host machine so that it does not demage it by accident.


## Docker Sandbox

- [Homepage](https://docs.docker.com/ai/sandboxes/)
- [CLI reference](https://docs.docker.com/reference/cli/sbx/)

First, install Docker Sandbox according to the instructions. Docker desktop is not required.

The basic workflow is:

1. Create a sandbox (`sbx create`)
1. Execute commands inside the sandbox (`sbx exec`)

Alternatively, we can create a sandbox and run agent inside it in a single step using the `sbx run` command.


### Create a sandbox without running it
[Official documentation](https://docs.docker.com/ai/sandboxes/usage/#create-without-attaching)

To **create a sandbox without running it**, use the `sbx create` command: `sbx create <flags> <agent>`. The `<agent>` and the flags are the same as for `sbx run`. If there is no built-in agent for the tool you want to use, use the `shell` agent and configure it yourself.


### Add additional directories to the sandbox
[Official documentation](https://docs.docker.com/ai/sandboxes/usage/#multiple-workspaces)

To add additional directories to the sandbox, append the directories to the sandbox command, e.g., `sbx run <agent> <additional directory> <additional directory>`. You can use the `:ro` suffix to make the directory read-only. Full example:

```bash
sbx run claude /home/user/my-project /home/data:ro
```

Be carefull to add all the required directories, as **directories cannot be added after the sandbox is created**.


### Execute code inside sandbox
[Official documentation](https://docs.docker.com/reference/cli/sbx/exec/)

In addition to start a claude interactive session, we can also execute arbitrary commands inside the sandbox. To do that, we can use the `sbx exec` command: `sbx exec <flags> <sandbox name> <command>`.

Important flags:

- `-i`, `--interactive`: start an interactive session


### Executing a Sandboxed LLM (`sbx run`)
[reference](https://docs.docker.com/reference/cli/sbx/run/)

The `sbx run <agent>` is a command that creates a sandbox if a sandbox with the same *name*  does not exist and runs the specified agent inside it. 
The `<agent>` is the name of a built-in agent, e.g., `claude`. The available agents are listed in the [`sbx run` reference](https://docs.docker.com/reference/cli/sbx/run/), currently: `claude`, `codex`, `copilot`, `cursor`, `devin`, `docker-agent`, `droid`, `gemini`, `kiro`, `opencode`, `shell`.

Most important parameters:

- `--name <sandbox name>`: specify the name of the sandbox to create or attach to. By default, an automatically generated name is used, typically `<agent>-<workspace root directory>`.



### Copy files from the sandbox
In the shared directories added as writable during the sandbox creation, the files are accessible automatically from the host machine. However, files can be created in the sandbox outside of the writable shared directories. To copy such files, run: 
```bash
sbx cp <sandbox name>:<path in the sandbox> <path in the host machine>
```

### Paste image to the sandbox
This currently does not work due to a bug [[source]](https://github.com/docker/sbx-releases/issues/265).


### Voice dictation in the sandbox
[Official documentation](https://code.claude.com/docs/en/voice-dictation)

Claude Code voice dictation (`/voice`) does not work in the sandbox out of the box: the sandbox has no audio device (`/dev/snd` does not exist) and `sbx` has no flag for passing host devices into the sandbox. Dictation also requires a claude.ai sign-in; it is not available with an API key.

There are two ways to dictate into a sandboxed session:

#### Windows voice typing
Press `Win+H` while the terminal window running `sbx run` is focused. Windows transcribes the speech on the host and types the text into the Claude Code prompt as if typed. No sandbox changes are required, but Claude's coding-tuned transcription and the hold/tap key workflow are not used.

#### PulseAudio over TCP
The sandbox is in the same situation as WSL: there is no ALSA device, so Claude Code falls back to SoX with the PulseAudio backend. The microphone is forwarded from the host over the PulseAudio native protocol on TCP port 4713. This path is community-tested only, not documented by Anthropic or Docker.

On the Windows host:

1. Install a PulseAudio build for Windows, e.g. [pulseaudio-win32](https://pgaskin.net/pulseaudio-win32/), including its Windows service and firewall components.
2. Make sure the TCP listener is loaded and accepts the sandbox. Add a file to the `*.pa.d` folder in the installation directory with:
    ```
    load-module module-native-protocol-tcp port=4713 auth-anonymous=1
    ```
    Use `auth-ip-acl=<address>` instead of `auth-anonymous=1` to restrict the clients.
3. Allow the sandbox to reach the port:
    ```bash
    sbx policy allow network localhost:4713
    ```

Inside the sandbox:

1. Install SoX with the PulseAudio backend and the PulseAudio client tools:
    ```bash
    sudo apt-get install -y sox libsox-fmt-pulse pulseaudio-utils
    ```
2. Point the PulseAudio clients to the host:
    ```bash
    echo 'export PULSE_SERVER=tcp:host.docker.internal:4713' >> /etc/sandbox-persistent.sh
    ```
3. Test the recording with `parecord -d 3 test.wav` and then run `/voice` in Claude Code. If `/voice` reports that SoX could not open an audio capture device, the host server does not expose a microphone source.

The sandbox side is bundled in the [sbx-claude-kit](https://github.com/SamirSaidani/sbx-claude-kit) mixin kit, loaded with `sbx run claude --kit <path to the kit>` or `sbx kit add <sandbox name> <path to the kit>`. The kit is unreviewed, so inspect its `spec.yaml` and `init.sh` before using it.



### Templates
[Official documentation](https://docs.docker.com/ai/sandboxes/customize/templates/)

A template is the container image the sandbox is created from. The agent name used in the `run` or `create` command is not an image name. Each agent maps to a default image from the [`docker/sandbox-templates`](https://hub.docker.com/r/docker/sandbox-templates/tags) repository. 

The image can be overriden using the `-t`/`--template` flag:
```bash
sbx run -t docker/sandbox-templates:claude-code-nightly claude
```

Note that the agent must match the base variant the template was built from (i.e., not mixing, for example, claude agent with codex template)

There is no documented setting for changing the default template, so the flag has to be passed on each `sbx run`/`sbx create` that creates a new sandbox.


#### Default templates
All Docker-provided templates are published as `docker/sandbox-templates:<variant>` on [Docker Hub](https://hub.docker.com/r/docker/sandbox-templates/tags). The **mapping between the agent name and the image** is as follows:

- The base variant is named after the agent, but the names differ: `claude` → `claude-code`, `cursor` → `cursor-agent`, the rest (`codex`, `copilot`, `devin`, `docker-agent`, `droid`, `gemini`, `kiro`, `opencode`, `shell`) use the agent name. There is also `claude-code-minimal` without Node.js, Python, Go, and Java (see [Disk usage](#disk-usage)).
- Each variant has a `-docker` version (e.g., `claude-docker`) with a Docker Engine running inside the sandbox. **This is the default** used by `sbx run <agent>` and `sbx create <agent>` when no template is specified.
- Each variant has a `-nightly` version (e.g., `claude-nightly`, `claude-docker-nightly`) that is rebuilt daily, while the plain tags are rebuilt roughly monthly (see [Image caching](#image-caching)).
- Each release is also available under a versioned tag (e.g., `claude-code-0.5.0`).

#### Custom templates
There are two ways how to create a custom template:

- **by snapshoting the sandbox**: good when recreating the sandbox for the same project. Most of the file system is preserved, including configuration files.
- **using a Docker image as a template**: good for using the same template for many projects. Onlyt he specified packages are installed.

Both ways, in the end, we **use the template** by creating a new sandbox with the `--template`, or `-t` parameter. Example:
```bash
sbx create --template <template name> --name <sandbox name>
```

To **list** all templates, use the `sbx template ls` command.

#### Creating a template by snapshoting the sandbox
To create a template by snapshoting the sandbox, we use the `sbx template save` command. Example:
```bash
sbx template save <sandbox name> <template name>
```

The format of the `<template name>` is typically `<name>:<version>`, where `<name>` is Kebab-cased (e.g., `my-template`) string, and version is typically in the format `v<version>`, e.g., `v1`.


### Image caching
[Official documentation](https://docs.docker.com/ai/sandboxes/customize/templates/#caching)

Template images (both the Docker-provided ones such as `docker/sandbox-templates:claude-code` and custom templates) are **pulled on first use and cached locally**. The cache persists across sandbox creation and deletion. There is no configurable cache lifetime or refresh interval.

There are **two independent reasons why a new sandbox can contain an old agent**:

- **The local cache is stale**: a floating tag (e.g., `claude-code`) is not re-resolved against the registry reliably, so the cached image is reused even if a newer image was published under the same tag ([issue #45](https://github.com/docker/sbx-releases/issues/45), [issue #316](https://github.com/docker/sbx-releases/issues/316)).
- **The published image itself is stale**: the Docker-provided templates are rebuilt only about once a month, so even a fresh pull can contain an agent that is many versions behind the upstream release ([issue #202](https://github.com/docker/sbx-releases/issues/202), open). The `*-nightly` tags (e.g., `claude-code-nightly`, `claude-code-docker-nightly`, `claude-code-minimal-nightly`) are rebuilt daily.

Note that an **existing sandbox never picks up a new image**. All of the following only affect newly created sandboxes.

To **refresh the cached image**, there are several options, from the least to the most destructive:

- `sbx run`/`sbx create` have a hidden `--pull` flag ([issue #316](https://github.com/docker/sbx-releases/issues/316)), with the same semantics as in Docker:
    - `--pull=always`: check the registry and pull the image if a newer one is available. According to the maintainers, this is the default, but the reports in the issues above suggest that it does not always work.
    - `--pull=missing`: use the cached image if present
    - `--pull=never`: never pull, fail if the image is not cached
- **remove the cached image** and let the next sandbox creation pull it again. The full reference including the repository is required:
    ```bash
    sbx template ls
    sbx template rm docker/sandbox-templates:claude-code
    ```
- **use a different tag**, e.g., a nightly tag or a specific version (see [Templates](#templates)): `sbx run -t docker/sandbox-templates:claude-code-docker-nightly claude`. A tag that is not in the cache is always pulled.
- `sbx reset`: resets Docker Sandbox to a freshly installed state. This **removes all sandboxes**, terminates running agents, and clears all cached images and stored secrets. Use `--preserve-secrets` to keep the secrets.

For **reproducible sandboxes**, the template can be pinned to a digest instead of a tag: `--template docker/sandbox-templates@sha256:<digest>`. Old pinned images are never cleaned up automatically ([issue #428](https://github.com/docker/sbx-releases/issues/428)).


### Disk usage
The sandbox root filesystem is an **overlay**: the template image layers are mounted read-only as the lower layers, and every write goes to a per-sandbox writable disk (copy-on-write). On the host, both live in the sandbox state directory (Windows: `%LOCALAPPDATA%\DockerSandboxes\sandboxes\state\sandboxd\containerd\root\io.containerd.snapshotter.v1.erofs\snapshots\`).

Consequences:

- **An image is stored once** and shared by all sandboxes created from the same image digest. Removing a sandbox does not remove the image; `sbx template ls` lists the cached images.
- **Modifying a shared file never affects other sandboxes**: e.g., upgrading Python copies the changed files into the writable layer of that sandbox only. Likewise, an existing sandbox never sees a newer image.
- **Per-sandbox disks are sparse with a fixed cap**: they take host space only for what the sandbox writes, so a fresh sandbox costs almost nothing. The caps are set at creation time only: root overlay 20 GB (`DOCKER_SANDBOXES_ROOT_SIZE`, [issue #107](https://github.com/docker/sbx-releases/issues/107)), inner Docker data at `/var/lib/docker` 10 GB (`sbx settings set sandbox.disk.dockerVolume <size>`), clone-mode workspace about 50 GB (`DOCKER_SANDBOXES_CLONED_WORKSPACE_SIZE`). Check the usage with `df -h` inside the sandbox.
- **Nightly images share nothing** with each other or with the monthly build (not even the base layer, verified by comparing layer digests), so each nightly pull is a new full image on the host. Layer sharing only pays off when several sandboxes are created from the same cached image, e.g., from a digest-pinned template.

Image sizes (October 2026):

| Image | Download | On disk (host, once per image) |
|---|---|---|
| `claude-code-minimal` | 312 MB | 1.1 GB |
| `claude-code` | 637 MB | 2.5 GB |
| `claude-code-docker` | 705 MB | not measured |

The `*-minimal` image drops Node.js, Python, Go, and Java (the JDK alone is 331 MB); Claude Code, `uv`, `git`, `gh`, `rg`, and `jq` are the same. There is no `claude-code-minimal-docker` variant. Note that toolchains installed later inside a minimal sandbox land in the writable layer, i.e., are paid per sandbox instead of once per image. Also, `npx`-based MCP servers and `node`-based hooks do not work in a minimal sandbox until Node.js is installed.

Claude Code **updates itself inside the sandbox** (native install under `~/.local/share/claude/versions/`, about 245 MB per version in the writable layer), so a monthly image plus `claude update` after creation yields a current agent without the nightly image churn.


### Policies

- [Official documentation](https://docs.docker.com/ai/sandboxes/governance/concepts/)
- [CLI reference](https://docs.docker.com/ai/sandboxes/governance/concepts/)

What is allowed in sandbox is defined by a set of *policies*, which contain one or more *rules*. All policies can be defined either globally or per sandbox.

To **list** the policies, use the `sbx policy ls` command.

To **check a specific thing is allowed**, use the `sbx policy check` command.

To **change** the policies, use the `sbx policy allow` and `sbx policy deny` commands.

Each rule has the following properties:

- **ID**: unique ID
- **Name** Human readable name. For global policies with human readable IDs, this field is empty.
- **Action**: the type of the rule, like `network`, `filesystem`
- **Resources**: the resources that are affected by the rule
- **Decision**: `allow` or `deny`

The policy evaluation folows the following **important principles**:

- everything not explicitly allowed is denied
- when multiple policies governing the same action are defined for a sandbox:
    - deny overrides allow
    - resources are merged


#### `sbx policy ls`
[Official documentation](https://docs.docker.com/reference/cli/sbx/policy/ls/)

By default, all policies are listed, one row per policy, with the last row being the global policy. The columns are:

- `POLICY`: the ID of the policy for policies created by an image/kit, this is typically a generated ID (e.g., `8a0f0791-8985-46c4-b2ee-607b44400e0d`)
- `SOURCE`: `kit` for policies created by an image/kit, `local` for policies created by Docker Sandbox itself
- `APPLIES TO`: the sandboxes to which the policy applies. Either `all` for all sandboxes, or a list of sandbox names
- `SUMMARY`: a summary of the policy

To only **list the policies for a specific sandbox**, call `sbx policy ls <sandbox name>`. With this, the output is a summary of active policies per sandbox.

Many times, we need a more detailed view to undestand the policy - key details can be skipped. To obtain the detailed view, use the `--wide` parameter. With wide view, we have a few more columns:

- `TYPE`: the type of the policy (e.g., `network`)
- `DECISION`: `allow` or `deny`
- `RESOURCES`: sometimes, the policy can be limited to specific resources. These will be listed here.


#### `sbx policy check`
[Official documentation](https://docs.docker.com/reference/cli/sbx/policy/check/)

To **check if a specific thing is allowed**, we can use the `sbx policy check <action>`

For **network policies**, we have a dedicated [`sbx policy check network` command](https://docs.docker.com/reference/cli/sbx/policy/check/network/). We can limit this command to a specific sandbox using the `--sandbox` parameter. Also we can test a specific URL to check if it fits the resources defined in the policy:

```bash
sbx policy check network --sandbox <sandbox name> <URL>
```


### Secrets

- [Official documentation](https://docs.docker.com/ai/sandboxes/configuration/credentials/)
- [Reference](https://docs.docker.com/reference/cli/sbx/secret/)


Docker sandbox have a mechanism to make secrets available in the sandbox. Instead of storing them in the snadbox, we store them in the host and inject them into outgoing HTTP/HTTPS requests.

The usage is as follows:

1. create a secret in the host (if it does not exist)
    - either a pre-defined secret, using `sbx secret set`, or
    - a custom secret, using `sbx secret set-custom`
1. use it in the sendbox

Both `sbx secret set` and `sbx secret set-custom` does the following:

- create a secret binding that replace the secret placeholder by the actual secret value in the outgoing HTTP/HTTPS requests for the specified host.
- store the secret placeholder into an environment variable in the sandboxes specified by the command scope (global by default)
    - for the `secret set-custom` command, variables for existing sandboxes must be set manually


Parameters shared for both pre-defined and custom secrets include:

- `--refresh <refresh interval>`: the secret is refreshed every `<refresh interval>`. By default, the secret is never refreshed automatically.
- `--sandbox`: the sandbox to which the secret is bound. By default, the secret is bound to all sandboxes.

#### Pre-defined Secrets
[Reference](https://docs.docker.com/reference/cli/sbx/secret/set/)

Pre-defined secrets are secrets for commonly used services for which the following is pre-configured:

- the environment variable that the service expects (`--env` in custom secrets)
- the host to which the secret is bound (`--host` in custom secrets)

The usage is as follows:
```bash
sbx secret set <secret name> <token specification>
```

The `<token specification>` may be:

- a **literal token value** (`-t <token value>` , `--token <token value>`)
- **stdin** (`--password-stdin`): reads the token value from standard input
- and more

The following pre-defined secrets are available:

| Secret Name | Service | Environment Variable | Host |
|-------------|---------|--------------------|------|
| claude | Claude AI |  |  |
| github | GitHub CLI (`gh`) |  `GH_TOKEN` | |


#### Custom Secrets
[Reference](https://docs.docker.com/reference/cli/sbx/secret/set-custom/)

To create a custom secret, we can use

```bash
sbx secret set-custom --host <host> <token specification>`
```

Required parameters:

- `--host`: The host name defines the HTTP/HTTPS host to which the secret is bound.
    - multiple `--host` parameters can be specified
    - if a part of the domain is not specified, it applies to all variants, i.e., `.example.com` matches `api.example.com` and `www.example.com`
- `<token specification>` may be:
    - a **literal token value** (`-t <token value>` , `--token <token value>`)
    - **stdin** (`--value-stdin`): reads the token value from standard input
    - **command output** (`--command <command>`): uses the stdout of the specified command as the secret value.

Other important parameters:

- `--env <env var>`: sets `<env var>` in any new sandboxes to the secret placeholder.


#### Updating Secrets
Secrets can be updated using the same command as creating them (`set` or `set-custom`). However, we need to identify the secret by its placeholder, not by its name. For that, we use the `--placeholder` parameter:

```bash
sbx secret set-custom  --placeholder <placeholder> <secret params>
```

Note that we need to repeat all the previously used parameters, if we want to preserve them.


### Kits
[Official Documentaion](https://docs.docker.com/ai/sandboxes/customize/)

Kits are a separate layer of configuration that enables to use the same docker images with a different configuration. Its main file is `spec.yaml` 


# Harness

## Hermes

- [Homepage](https://hermes-agent.org/)
- [GitHub](https://github.com/NousResearch/hermes-agent)

Hermes is an agent wrapper with a set of tools. The main advantages are:

- Context that can be potentially shared between agents
- Connectivity to multiple chat interfaces

We can call Hermes commands in two modes:

- `hermes <command>`: execute the `<command>` in the current profile
- `<profile name> <command>`: execute the `<command>` in the specified profile

Basic commands are:

- `config`: configuration
- `doctor`: diagnosis
- `tools`: tools configuration

### Profiles
Herems can be setup differently for each profile. A profile is ceated using the `hermes profile create <profile name>`.

With existing profile, we can operate on it using the command named by the profile, e.g., `<profile name> setup` starts the setup wizard for the profile.


### Configuration
[Official documentation](https://hermes-agent.nousresearch.com/docs/user-guide/configuration)

Configuration is stored in the `~/.hermes/config.yaml` file. It can be also edited by running the `hermes config set` command. We can configure:

- `agent.max_turns`: the maximum number of query -> response cycles to perform
- `terminal.cwd`: the working directory to use
- `timezone`: the timezone to use. This is important for CRON jobs.


#### Display Settings
[Official documentation](https://hermes-agent.nousresearch.com/docs/user-guide/configuration#display-settings)


##### Status Bar
[Official documentation](https://hermes-agent.nousresearch.com/docs/user-guide/configuration#status-bar-field-selection-clitui)



#### Clarification Timeout
By default, Hermes close *clarification* (question prompts) after 120 seconds. because of a bug, two configurations are needed:

- `agent.clarify_timeout`: 0
- `clarify.timeout`: 0

#### Guardrails
[Official documentation](https://hermes-agent.nousresearch.com/docs/user-guide/configuration#tool-loop-guardrails)

Guardrail system prevents the unproductive loops. Two things need to be configured:

- enable the guardrails: `tool_loop_guardrails.hard_stop_enabled true`
- set the conditions for the guardrails: 
    `tool_loop_guardrails.hard_stop_after.exact_failure <number>`: after `<number>` identical failures
    `tool_loop_guardrails.hard_stop_after.idempotent_no_progress <number>`: same result after `<number>` query -> response cycles

#### MCP servers


### Skills
Hermes have a lot of bundeled skills. These skills are copied to any newly created profile.

Beside that, we can add **external skill directories**:
```yaml
skills:
  - external_dirs:
      - <path to skill directory>
      - <path to another skill directory>
```



# Google Sheets
For reading the sheets, the official connectors are usually enough:

- for Claude, it is the Google Sheets connector

There is **no official way how to maipulate Google Sheets** so far. The official MCP is broken right now and only support Google Workspace accounts, not Google Personal accounts.

My current solution is to use a crafted Google Sheet skill that uses Google API. To initialize it:

1. Prepare the access in Google Cloud console **(only once)**:
    1. create a cloud project
    1. enable the Google Sheets API for the project
    1. create a service account
    1. create a `JSON` key for the service account and download it
1. Register the secret in the sandbox (see [Secrets](#secrets)) **(once per host machine)**:
    ```bash
    sbx secret set-custom --host sheets.googleapis.com --host www.googleapis.com --env GOOGLE_WORKSPACE_CLI_TOKEN --command "uv run C:\Users\david\sandbox_home\.claude\skills\google-sheets\scripts\mint_token.py <JSON service account key path>"
1. Initialize in the sandbox **(once per sandbox, old sandboxes only)**:
    1. install the node.js google workspace CLI:
        ```bash
        /c/Users/david/sandbox_home/.claude/skills/google-sheets/scripts/install_gws.sh
        ```
    1. install the `gspread` package:
        ```bash
        sudo uv pip install --system --break-system-packages gspread
        ```
    1. introduce the placeholder variable
        ```bash
         echo 'export GOOGLE_WORKSPACE_CLI_TOKEN=<secret placeholder>' | sudo tee -a /etc/sandbox-persistent.sh
         source /etc/sandbox-persistent.sh
        ```
        - to find the secret placeholder, run `sbx secret list`
1. share the sheet with the service account (normal sharing dialog)