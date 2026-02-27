# Agentic Orchestrator

A model-agnostic orchestration workflow template. Define your project in a context file, and any AI model orchestrates a chain of specialized agents to produce high-quality artifacts — from specification to architecture to code to review.

## How It Works

1. You describe your project in a `context.md` file
2. An AI reads the orchestrator prompt and your context
3. It plans a chain of agents based on your project type
4. Each agent produces an artifact, reviewed by a critic agent with numeric scoring
5. The chain progresses until all artifacts are complete

The system supports **feature development** (with TDD), **bug fixing**, **greenfield projects**, **documentation**, and **refactoring** — each with a tailored agent chain.

## Quick Start

### Install the CLI

```bash
git clone https://github.com/you/agentic-orchestrator.git ~/.ai-orchestrator-cli
echo 'export PATH="$HOME/.ai-orchestrator-cli:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Initialize in your project

```bash
cd my-project
ai-orchestrator init
```

This creates `.ai-orchestrator/` in your project root with all agent files, orchestrator prompts, and templates.

### Create a workflow

```bash
ai-orchestrator new feature/user-auth
```

This creates `.ai-orchestrator/workflows/feature/user-auth/context.md`.

### Edit the context

Open `.ai-orchestrator/workflows/feature/user-auth/context.md` and describe your feature, bug, or project.

### Run the orchestrator

Give your AI the orchestrator prompt:

**Step mode** (recommended — review each artifact before proceeding):
```
Read .ai-orchestrator/ORCHESTRATOR-STEP.md and execute it
for the workflow at .ai-orchestrator/workflows/feature/user-auth/
```

**Full mode** (run all steps automatically):
```
Read .ai-orchestrator/ORCHESTRATOR-FULL.md and execute it
for the workflow at .ai-orchestrator/workflows/feature/user-auth/
```

### Check progress

```bash
ai-orchestrator status feature/user-auth
```

## Project Structure

```
my-project/
├── .ai-orchestrator/           # Added by 'ai-orchestrator init'
│   ├── ORCHESTRATOR-FULL.md    # Prompt: run all steps
│   ├── ORCHESTRATOR-STEP.md    # Prompt: run one step
│   ├── PROMPT-GUIDELINES.md    # Standards for agent prompts
│   ├── agents/                 # Agent catalog (one file per agent)
│   │   ├── catalog.md          # Agent index
│   │   ├── critic.md           # Quality gate agent
│   │   ├── spec.md             # Specification Writer
│   │   └── ...                 # 30+ agent files
│   ├── templates/
│   │   ├── context.template.md
│   │   └── state.template.json
│   └── workflows/
│       └── feature/user-auth/
│           ├── context.md      # Your project description
│           ├── state.json      # Chain progress (auto-managed)
│           ├── actions.log     # Human-readable log
│           ├── 01-spec.md      # Document artifacts
│           └── ...
├── src/                        # Code artifacts go here
└── ...
```

## Workflow Types & Default Chains

### Feature Development (TDD)
```
spec → analysis → architecture* → impl-plan* → test-spec → tests → code → review → summary
```

### Bug Fixing (TDD)
```
bug-report → bug-analysis → root-cause → fix-plan* → repro-test → fix → verification → summary
```

### Greenfield Project
```
vision → research → tech-stack* → architecture* → project-structure → scaffolding → summary
```

### Documentation
```
doc-brief → doc-outline → doc-draft → doc-review → doc-final → summary
```

### Refactoring
```
refactor-analysis → refactor-plan* → refactor-tests → refactor → refactor-verify → summary
```

\* = human gate (pauses for your approval)

## Key Features

### Quality Gates
Every artifact is evaluated by a hybrid critic:
- **Structural validation** checks required sections exist
- **Semantic scoring** rates 5 domain-specific dimensions (0-10)
- Pass threshold: 7+ on each dimension, 8+ average
- Up to 3 attempts per step with constructive feedback

### Human Gates
High-impact steps pause for your review:
- Architecture decisions
- Technology stack choices
- Implementation plans
- Customize via `## Human Gates` in context.md

### User Feedback
Create a `feedback-NN.md` file in the workflow folder to request changes to any artifact. The orchestrator re-runs that step and invalidates downstream artifacts.

### TDD by Default
For code-producing steps, tests are written before implementation code. The code agent writes code to pass the tests.

### Resumable
If execution is interrupted, re-invoke the orchestrator. It reads `state.json` and continues from where it left off.

### Model Agnostic
Works with any AI that can read files and follow instructions:
- Claude Code
- OpenAI Codex
- Any LLM with file access

## CLI Commands

| Command | Description |
|---------|-------------|
| `ai-orchestrator init` | Initialize `.ai-orchestrator/` in current directory |
| `ai-orchestrator new <name>` | Create a new workflow |
| `ai-orchestrator status [name]` | Show workflow progress (or list all workflows) |

## Examples

See the `examples/` directory for worked examples:
- `examples/feature-user-auth/` — Complete feature development workflow with all artifacts
