---
name: install-liquid-harness
description: Install the Arc CLI (`arc`), sign in, and run an existing coding agent (Claude Code, Codex, OpenCode, Goose and others) through Architect Inference with model selection, a per-request cap, upgrades and verification. Use when the user wants to run a coding agent on the exchange without editing its config files.
---

# Install and run the Arc CLI

The Arc CLI (`arc`) starts the coding agent that is already on `PATH` with the exchange as its provider. It sets the base URL, key and model in that process's environment only. It writes no config file of the agent, and the key is never in one. The source is [architect-xyz/arc-cli](https://github.com/architect-xyz/arc-cli). The full reference is [Arc CLI](https://architect.co/inference/docs/cli).

## When to use

Use it to install `arc`, sign in, run an agent through the exchange, pick a model or cap, update the CLI, or check the setup. For a harness the CLI does not start, or for manual config, use `liquid-connect-harness`. For SDK code, use `liquid-agent-sdk`.

## Prerequisites

- macOS or Linux, Intel or Arm.
- A coding agent CLI on `PATH`. If it is missing, `arc <tool>` prints how to install it.
- An Architect Inference account with a balance. Sign-in uses a browser.

## Install

Running a remote install script changes the user's machine. Tell the user what you will run and get a go-ahead first. Do not use `sudo`.

```bash
curl -fsSL https://inference.ai.exchange/cli/install.sh | bash
arc --version
```

The installer checks the checksum and puts `arc` in `~/.local/bin`, with `liquid` as a link to it for the old name. If `arc` is not found, add that directory to `PATH` and open a new shell. `INFERENCE_INSTALL_DIR` changes the directory and `INFERENCE_CLI_VERSION` pins a version.

## Sign in

```bash
arc login
```

The command opens a browser. After approval it saves a token for the CLI and creates an API key named after the computer for the coding agents. The key is not shown, and it can spend the workspace balance. Settings go to `~/.config/arc/config.toml` with mode `0600`.

- No browser available: run `arc login --no-open`, and a workspace owner or admin approves in another place. A member can save a key someone else made with `arc login --key sk-architect-...`. Ask the user to run that themselves so the key does not pass through chat.
- `ARCHITECT_API_KEY` and `ARCHITECT_BASE_URL` in the environment override the file.
- `arc logout` removes the saved keys and tokens.

## Run an agent

```bash
arc tools            # list every agent the CLI can start
arc claude
arc codex
arc opencode
arc goose
```

Arguments the CLI does not use go to the agent unchanged:

```bash
arc claude -p "explain this repository"
arc codex --cap 0.50 exec "say ready"
```

## Model and cap

```bash
arc model                           # list and pick a default
arc model architect/auto            # save a default
arc model architect/auto:fastest    # rank by speed
arc model --list                    # table, no prompt
arc cap 0.50                        # most one request may cost
arc claude --model architect/auto --cap 0.25   # for one run
```

Suffixes: `:premium`, `:balanced`, `:economy`, `:smartest`, `:fastest`, `:cheapest`. A flag on one run beats a saved setting. For Claude Code, the first argument can set `main/sub` models, for example `arc claude opus/auto`; with no model set the default is `opus/auto`.

Other settings that apply to every tool: `arc config rank economy`, `arc config effort high` (Codex only), `arc config ttft 2000`, `arc config rules '{"region_policy":["eu"]}'`, `arc config context 1m` (Claude Code).

## Other programs

```bash
arc connect cursor            # print the setup for an app or SDK
arc exec -- python app.py     # run any program with the exchange in its environment
arc api GET /v1/models        # send one request with the saved key
```

## Update

```bash
arc update
arc --version
```

Do not use `arc update` in a source checkout as a replacement for installing the released CLI.

## Verify

```bash
arc codex --cap 0.10 exec "Reply with exactly: Architect Inference is connected"
arc job
```

The agent should start and answer. `arc job` lists settled jobs; the newest should be this run. When the agent exits at a terminal, `arc` also prints the request count, the cost, and the largest charge against the cap. Use `arc claude -p "..."` instead if Claude Code is the chosen agent.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `arc` not found | Add `~/.local/bin` (or `INFERENCE_INSTALL_DIR`) to `PATH`; open a new shell. |
| Agent missing | Run the install command `arc <tool>` prints, then rerun. |
| Browser does not open | Open the URL the login command prints, or use `arc login --no-open`. |
| Authentication fails or a model is rejected | Report the exact output. Check `arc model --list` for the name. |
| Requests refused for funds | Add funds to the workspace; check `arc workspace balance`. |
| Update notice on every command | `INFERENCE_NO_UPDATE_CHECK=1` turns the daily check off. |

The CLI sends one anonymous usage event per command (command name, tool id, version, OS, success). It never sends prompts, paths, model names or keys. `arc telemetry off`, `INFERENCE_TELEMETRY=off` or `DO_NOT_TRACK=1` disables it.

## Status

Written from the [Arc CLI documentation](https://architect.co/inference/docs/cli). Not run by the authors of this repository. The CLI uses model ids such as `architect/auto`, while API examples elsewhere use `liquid.auto`; `arc` rewrites `liquid/auto` and `liquid.auto` to `architect.auto`. Use `arc model --list` for the names your version accepts.
