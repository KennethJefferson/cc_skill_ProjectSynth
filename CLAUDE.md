# CLAUDE.md - ProjectSynthesizer

## Project Overview

ProjectSynthesizer creates working code projects from course transcript files (.srt) using Claude Code agents. It analyzes transcripts to discover teachable projects and generates complete implementations with documentation.

## Repository Structure

```
ProjectSynthesizer/
├── CCProjectSynth/CCProjectSynth/   # Main Bun/TypeScript application
│   ├── src/                          # Source code
│   ├── package.json                  # Dependencies
│   └── README.md                     # Application docs
├── project-discovery.skill           # ZIP: Discovery skill for Claude Code
├── project-generator.skill           # ZIP: Generator skill for Claude Code
└── __docs/                           # Design documentation
```

## Quick Commands

```bash
cd CCProjectSynth/CCProjectSynth

# Install dependencies
bun install

# Run the application
bun start -- -i "/path/to/course"           # Single course
bun start -- -i "/path/to/courses" -r       # Recursive scan
bun start -- -i "/path/to/courses" -r -c 10 # 10 concurrent workers

# Development
bun run typecheck   # Type check
DEBUG=1 bun start   # Debug mode
```

## Architecture

### Two-Skill Pipeline

1. **project-discovery** skill: Analyzes SRT files, outputs `project-findings.json` manifest
2. **project-generator** skill: Creates complete implementations from manifest entries

```
Course → Discovery → project-findings.json → Generator (parallel) → Projects
```

### Key Files

| File | Purpose |
|------|---------|
| `src/agent/client.ts` | Two-skill pipeline orchestration via Claude Agent SDK |
| `src/scanner/` | Course discovery and SRT file detection |
| `src/worker/` | Concurrent processing with graceful shutdown |
| `src/types/course.ts` | Core TypeScript interfaces |

### Course State Detection

- **Complete**: `progress.json` with `status: "complete"` OR `CODE/__CC_Projects/` exists
- **Incomplete**: `progress.json` with `status: "started"` → Restarts from scratch
- **Pending**: No markers → Fresh course

## Skill Installation

Extract and install skills to `~/.claude/skills/` or `.claude/skills/`:

```bash
# Extract skill files (they are ZIP archives)
unzip project-discovery.skill -d ~/.claude/skills/project-discovery
unzip project-generator.skill -d ~/.claude/skills/project-generator
```

## Output Structure

```
Course/
├── progress.json              # Status tracking
├── project-findings.json      # Discovery manifest
└── CODE/__CC_Projects/
    └── Project_Name/
        ├── CLAUDE.md, README.md, USAGE.md, CHANGELOG.md
        └── src/
```

## Dependencies

- **Runtime**: Bun >= 1.0.0
- **SDK**: `@anthropic-ai/claude-agent-sdk`
- **Skills**: `project-discovery` and `project-generator` installed

## Graceful Shutdown

- **Single Ctrl+C**: Completes current work
- **Double Ctrl+C**: Forces immediate exit
