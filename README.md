# ProjectSynthesizer

Synthesize working code projects from course transcript files (.srt) using Claude Code agents.

## Overview

ProjectSynthesizer scans course directories containing SRT transcript files, analyzes the content to discover teachable projects, and generates complete working implementations including documentation and source code.

**Key Features:**
- Two-phase processing: Discovery then generation (can be run separately)
- Persistent manifest (`project-findings.json`) enables selective/deferred generation
- Parallel processing of multiple courses and projects
- Graceful shutdown with Ctrl+C
- Resume support - automatically skips completed courses

## Prerequisites

- [Bun](https://bun.sh/) >= 1.0.0
- Claude Code CLI installed and authenticated
- Skills installed (see Installation)

## Installation

### 1. Install the Application

```bash
cd CCProjectSynth/CCProjectSynth
bun install
```

### 2. Install Skills

The `.skill` files are ZIP archives containing Claude Code skills. Extract them:

```bash
# User-level installation
unzip project-discovery.skill -d ~/.claude/skills/project-discovery
unzip project-generator.skill -d ~/.claude/skills/project-generator

# Or project-level installation
mkdir -p .claude/skills
unzip project-discovery.skill -d .claude/skills/project-discovery
unzip project-generator.skill -d .claude/skills/project-generator
```

## Usage

### Basic Usage

```bash
cd CCProjectSynth/CCProjectSynth

# Process a single course folder
bun start -- -i "/path/to/course"

# Process all courses in a directory recursively
bun start -- -i "/path/to/courses" -r

# Process with 10 concurrent workers
bun start -- -i "/path/to/courses" -r -c 10
```

### Command Line Options

| Flag | Description | Default |
|------|-------------|---------|
| `-i, --input <path>` | Input directory to scan (required) | - |
| `-r, --recursive` | Recursively scan for courses | false |
| `-c, --concurrency <n>` | Number of concurrent workers | 5 |
| `-s, --scan-workers <n>` | Number of scan workers (with -r) | 3 |
| `-h, --help` | Show help message | - |
| `-v, --version` | Show version | - |

### Debug Mode

```bash
DEBUG=1 bun start -- -i "/path/to/course"
```

## Architecture

### Two-Skill Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                      Per Course Flow                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────┐                                       │
│  │ project-discovery │ ← Reads SRTs, creates manifest       │
│  └────────┬─────────┘                                       │
│           │                                                  │
│           ▼                                                  │
│  ┌──────────────────┐                                       │
│  │ project-findings  │ ← Manifest file (persisted)          │
│  │     .json         │                                      │
│  └────────┬─────────┘                                       │
│           │                                                  │
│     ┌─────┴─────┐                                           │
│     ▼           ▼                                           │
│  ┌──────┐   ┌──────┐                                        │
│  │ gen  │   │ gen  │  ← Parallel generation                 │
│  │ P1   │   │ P2   │                                        │
│  └──────┘   └──────┘                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Project Structure

```
ProjectSynthesizer/
├── CCProjectSynth/CCProjectSynth/   # Main application
│   ├── src/
│   │   ├── index.ts                 # Entry point
│   │   ├── cli/                     # Argument parsing
│   │   ├── scanner/                 # Course & SRT discovery
│   │   ├── worker/                  # Worker pool & shutdown
│   │   ├── agent/                   # Claude SDK integration
│   │   ├── types/                   # TypeScript interfaces
│   │   └── utils/                   # Logging & file ops
│   ├── package.json
│   └── tsconfig.json
├── project-discovery.skill          # Discovery skill (ZIP)
├── project-generator.skill          # Generator skill (ZIP)
└── __docs/                          # Design documentation
```

## Output Structure

For each processed course:

```
Course Folder/
├── progress.json              # Status tracking
├── project-findings.json      # Discovery manifest
├── *.srt                      # Original transcript files
└── CODE/
    └── __CC_Projects/
        ├── Project_ReactTodo/
        │   ├── CLAUDE.md      # Claude context
        │   ├── README.md      # Documentation
        │   ├── USAGE.md       # Usage guide
        │   ├── CHANGELOG.md   # Version history
        │   ├── package.json   # Dependencies
        │   └── src/           # Source code
        └── Project_AuthSystem/
            └── ...
```

## Manifest File (project-findings.json)

The discovery phase creates a manifest that can be reviewed before generation:

```json
{
  "course_path": "/path/to/course",
  "discovered_at": "2025-01-15T10:30:00Z",
  "has_projects": true,
  "projects": [
    {
      "id": "proj_001",
      "name": "TodoApp",
      "synthesized_name": "Project_ReactTodoWithLocalStorage",
      "source_srts": ["03_Todo.srt", "04_Todo.srt"],
      "tech_stack": ["React", "JavaScript"],
      "generation_status": "not_started"
    }
  ]
}
```

## Course State Detection

| State | Condition | Behavior |
|-------|-----------|----------|
| Complete | `progress.json` with `status: "complete"` OR `CODE/__CC_Projects/` exists | Skipped |
| Incomplete | `progress.json` with `status: "started"` | Restarts from scratch |
| Pending | No progress.json and no __CC_Projects | Fresh processing |

## Graceful Shutdown

- **Single Ctrl+C**: Stops accepting new courses, waits for current workers to finish
- **Double Ctrl+C**: Forces immediate exit (may leave courses incomplete)

## Error Handling

- Failed courses are logged to `error.log` in the input directory
- Workers continue processing remaining courses after failures
- Per-project errors tracked in manifest's `generation_status`

## License

MIT
