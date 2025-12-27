# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Skills installed to master Claude config (`~/.claude/settings.json`)
- Extracted skills from `.skill` ZIP archives to `.claude/skills/` directory
- USAGE.md with best practices, trigger prompts, and end-to-end example scenario

---

## [0.1.0] - 2025-12-27

### Added
- Initial project structure with two-skill architecture
- `project-discovery` skill for analyzing SRT transcripts and creating project manifest
- `project-generator` skill for creating complete project implementations
- CCProjectSynth Bun/TypeScript application for orchestrating course processing
- Worker pool with configurable concurrency
- Graceful shutdown handling (single/double Ctrl+C)
- Course state detection (complete/incomplete/pending)
- Resume support for skipping completed courses
- `project-findings.json` manifest for persisting discovery results
- `progress.json` for tracking course processing state
- Recursive directory scanning with `-r` flag
- Debug mode with `DEBUG=1` environment variable
- CLI with `-i`, `-r`, `-c`, `-s` options

### Technical Details
- Uses `@anthropic-ai/claude-agent-sdk` for spawning Claude instances
- Two-phase processing: sequential discovery, parallel generation
- Manifest-driven workflow enables selective/deferred project generation
- Generated projects include: CLAUDE.md, README.md, USAGE.md, CHANGELOG.md, source files
