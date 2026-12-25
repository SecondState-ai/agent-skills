# Second State Model Factory Agent Skills

Agent skills for common Model Factory workflows.

## Install

```bash
# Install all Model Factory skills
npx skills add SecondState-ai/agent-skills

# Or install one skill
npx skills add SecondState-ai/agent-skills --skill tahuna-mf-train-project
npx skills add SecondState-ai/agent-skills --skill tahuna-mf-track-metrics
```

Restart your agent after installation so it discovers the skills. For hosted runs, install the `tahuna-mf` CLI and run `tahuna-mf login` once. The hardware setup skill can guide you through both steps.

## Usage

Skills are applied automatically when the agent determines they're relevant. How
you manually invoke them depends on your tool:

| Tool                     | Manual invocation |
| ------------------------ | ----------------- |
| Cursor                   | `/skill-name`     |
| VS Code (GitHub Copilot) | `/skill-name`     |
| Claude Code              | `/skill-name`     |
| Windsurf                 | `@skill-name`     |
| Codex (OpenAI)           | `$skill-name`     |

For example, to set up a Model Factory project in Codex:

```text
$tahuna-mf-setup-hardware
```

In Cursor or Claude Code:

```text
/tahuna-mf-setup-hardware
```


## Available Skills

- `tahuna-mf-setup-hardware` - Install/login to Model Factory, initialize a project, and choose GPU/volume settings.
- `tahuna-mf-train-project` - Sync code/data, launch Model Factory training, monitor runs, and inspect artifacts.
- `tahuna-mf-track-metrics` - Set up W&B logging and verify training and evaluation metrics in Model Factory.
- `tahuna-mf-serve-model` - Serve catalog models or snapshots, verify authenticated streaming, measure inference and release compute sessions.
- `tahuna-mf-autoresearch-project` - Run bounded Auto-Research loops with `tahuna-mf research run`, tracked-file patches, `--trial-title` labels, session JSON, Dashboard Hillclimb sync, and progress graphs.

## Skill Philosophy

Skills in this repo should be focused on concrete Model Factory workflows:

- setting up a project
- selecting compute safely
- launching and monitoring training
- serving trained models
- iterating on training code with bounded autoresearch loops
- labeling and inspecting autoresearch experiments in Model Factory Hillclimb
- stopping active compute when it is no longer needed

Each skill gives an agent the commands and checks needed to work in a user's project.
