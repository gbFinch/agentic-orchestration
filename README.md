# Agentic Orchestrator

Production-ready, model-agnostic orchestration framework for structured multi-agent software workflows, from specification to implementation, testing, and review.

## Why This Project

Most AI coding flows fail for predictable reasons: weak planning, no quality gates, and no durable execution state.

Agentic Orchestrator addresses that by giving your coding agent a strict operating system:
- Fixed workflow chains by project type
- Specialized agents with explicit inputs/outputs
- Critic-based quality validation after every step
- Human approval gates for high-impact decisions
- Resumable execution from `state.json`

## Core Capabilities

- Model-agnostic prompt system (works with any coding agent that can read/write files)
- TDD-first paths for feature and bugfix workflows
- Built-in progress tracking via `state.json` and `actions.log`
- Feedback loop support with `feedback-*.md` files
- Step mode (review each artifact) and full mode (run chain end-to-end)

## Supported Workflow Types

Default chains are defined in `template/agents/catalog.md`.

### 1) Feature Development (TDD)
```
spec → analysis → architecture → impl-plan → test-spec → tests → code → review → summary
```

### 2) Bug Fixing (TDD)
```
bug-report → bug-analysis → root-cause → fix-plan → repro-test → fix → verification → summary
```

### 3) Greenfield Project (Foundation Only)
```
vision → research → tech-stack → architecture → project-structure → scaffolding → summary
```

### 4) New Project (Foundation + Implementation)
```
vision → research → tech-stack → architecture → project-structure → scaffolding → impl-plan → test-spec → tests → code → review → summary
```

### 5) Design
```
design-brief → design-research → design-system → design-impl → design-review → summary
```

### 6) Documentation
```
doc-brief → doc-outline → doc-draft → doc-review → doc-final → summary
```

### 7) Refactoring
```
refactor-analysis → refactor-plan → refactor-tests → refactor → refactor-verify → summary
```

Default human gates include `architecture`, `tech-stack`, `impl-plan`, `fix-plan`, `design-system`, and `refactor-plan` where applicable. You can override gates in `context.md`.

## Quick Start

### Prerequisites

- Bash (CLI is a shell script)
- Python 3 (used by `status` for JSON parsing)
- A coding agent/LLM environment that can read and write project files

### 1) Install CLI

```bash
git clone https://github.com/you/agentic-orchestrator.git ~/.ai-orchestrator-cli
echo 'export PATH="$HOME/.ai-orchestrator-cli:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### 2) Initialize in Your Project

```bash
cd my-project
ai-orchestrator init
```

This creates `.ai-orchestrator/` with orchestrator prompts, agent specs, and templates.

### 3) Create a Workflow

```bash
ai-orchestrator new feature/user-auth
```

This creates:

```text
.ai-orchestrator/workflows/feature/user-auth/context.md
```

### 4) Fill in Context

Edit `context.md` and define:
- Type (`feature`, `bugfix`, `greenfield`, `new-project`, `design`, `documentation`, or `refactoring`)
- Scope, constraints, and success criteria
- Optional custom human gates

`research` is available as a cross-cutting agent and may be inserted into chains when needed.

### 5) Run the Orchestrator with Your AI

Step mode (recommended for review-heavy work):

```text
Read .ai-orchestrator/ORCHESTRATOR-STEP.md and execute it
for the workflow at .ai-orchestrator/workflows/feature/user-auth/
```

Full mode (execute remaining steps automatically):

```text
Read .ai-orchestrator/ORCHESTRATOR-FULL.md and execute it
for the workflow at .ai-orchestrator/workflows/feature/user-auth/
```

### 6) Check Progress

```bash
ai-orchestrator status feature/user-auth
```

Or list all workflows:

```bash
ai-orchestrator status
```

## Command Reference

| Command | Description |
|---|---|
| `ai-orchestrator init` | Initialize `.ai-orchestrator/` in the current directory |
| `ai-orchestrator new <name>` | Create a workflow (for example, `feature/user-auth`) |
| `ai-orchestrator status [name]` | Show one workflow status, or list all when no name is passed |
| `ai-orchestrator help` | Show CLI help |
| `ai-orchestrator version` | Show CLI version |

## How Execution Works

1. Orchestrator reads workflow `context.md`
2. Orchestrator scans the codebase and captures a snapshot in `state.json`
3. Project is classified and assigned a fixed default chain
4. Next agent executes and writes an artifact
5. Critic validates structure + semantic quality and returns pass/fail scoring
6. On pass, chain advances; on fail, the step retries (up to 3 attempts)
7. If a step has a human gate, execution pauses until approval
8. Execution state is persisted, so runs are resumable

## Repository Layout

```text
.
├── ai-orchestrator               # CLI script
├── template/
│   ├── ORCHESTRATOR-STEP.md      # Prompt: execute next single step
│   ├── ORCHESTRATOR-FULL.md      # Prompt: execute all remaining steps
│   ├── PROMPT-GUIDELINES.md      # Prompt-writing standards
│   ├── agents/                   # Agent definitions and catalog
│   └── templates/                # context/state templates
├── examples/
│   └── feature-user-auth/        # Completed example workflow artifacts
└── README.md
```

## Example Output

See:
- `examples/feature-user-auth/context.md`
- `examples/feature-user-auth/state.json`
- `examples/feature-user-auth/actions.log`
- `examples/feature-user-auth/01-spec.md` through `06-summary.md`

## Compatibility

This project is intentionally model-agnostic. It can be used with AI coding agents that can:
- Read files from your repository
- Write/update files in your repository
- Follow orchestrator instructions in markdown prompts

## Contributing

Contributions are welcome. Good first contributions:
- New agent templates
- Better critic criteria
- Workflow chain enhancements
- Documentation and examples

If you open a PR, include:
- A clear problem statement
- Before/after behavior
- Example workflow output when relevant

## License

MIT. See [LICENSE](LICENSE).
