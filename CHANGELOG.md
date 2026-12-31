<!-- markdownlint-disable MD024 -->
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Guiding Principles

- Changelogs are for humans, not machines.
- There should be an entry for every single version.
- The same types of changes should be grouped.
- Versions and sections should be linkable.
- The latest version comes first.
- The release date of each version is displayed.
- Mention whether you follow Semantic Versioning.

## Types of changes

- `Added` for new features.
- `Changed` for changes in existing functionality.
- `Deprecated` for soon-to-be removed features.
- `Removed` for now removed features.
- `Fixed` for any bug fixes.
- `Security` in case of vulnerabilities.

## [Unreleased]

### Added

- `make setup`: the standard entry point that the polyforge host runs for the repos in its workspace.
  This repo is not in that list, so run `make setup` by hand after cloning. It installs the Claude
  Code CLI only when `claude` is not on PATH (via `setup_claude_code`)
- `github-actions` ecosystem entry in `.github/dependabot.yml` with security-updates and
  version-updates groups, per the Actions SHA-pinning policy rollout; version updates come once a
  month, major versions included

### Changed

- `.claude/settings.json` no longer sets `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`:
  with the user-level `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000` it made
  compaction fire at about 100K tokens
- `AGENTS.md` is the only agent instruction file: the `CLAUDE.md` link to it is removed. Claude Code
  loads `AGENTS.md` by itself from 2.1.277 on, and from 2.1.281 on in sessions with telemetry off
- License changed from BSD-3-Clause to Apache-2.0 (`LICENSE` and the README badge).
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000` and
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to `50` ([docs](https://code.claude.com/docs/en/env-vars))
- `config/sources.md`, `config/targets.md`, `config/comments_research.md` and `config/comments_gtm.md`
  are no longer tracked and are listed in `.gitignore`, because they may describe private projects.
  Copy the `.example.md` templates to create them.
- `MEMORY.md` is listed in `.gitignore`
- README: new "Part of a suite, usable on its own" section, linking to the suite overview in
  agentic-signal-to-concept and stating that no concept handoff into this repo is defined yet.

### Removed

- `.devcontainer/`: the polyforge-orchestrator host devcontainer replaces per-repo devcontainers.
  A Codespace opened on this repo alone uses GitHub's default image and runs no setup; run
  `make setup` by hand there or after cloning. The README "Codespace Dev" badge, which opened that devcontainer, is gone

### Fixed

- `Makefile`: recipes run with `.SHELLFLAGS := -ec`. Under `.ONESHELL` make checked only a recipe's last
  command, so `make archive_current` could report success after moving a result folder failed (for
  example, a second archive on the same day); now the first failing command stops the recipe
  (qte77/qte77#262)
- `make setup_claude_code` (and so `make setup`) now fails when npm is missing, the install fails, or
  `claude` is still not on PATH afterwards. It used to exit 0 in all three cases, because the
  recipe runs as one shell (`.ONESHELL`) whose status was that of its last `echo`.
- `lint / links` (lychee) check on `main`: added `.lycheeignore` for placeholder example URLs
  (`github.com/your_project_here` in `config/sources.example.md`, `techcrunch.com/2024/article-title`
  and `gartner.com/report-link` in `SUBAGENTS.md`), and removed the dead `rickxie.cn/blog/MCP/` link
  (4 places in the 2025-08-17 example results) — the page no longer resolves and the site's blog
  index lists no replacement post, so the citation text was kept without the broken link.
- `.claude/settings.local.json` (personal Claude Code settings) is no longer tracked and is listed in `.gitignore`
- `lint / markdown`: `.markdownlint-cli2.jsonc` now also carries the estate's shared rules (from `qte77/.github`).
  Because the file exists, the shared workflow skipped its fallback config and linted with every default rule
  (316 issues, mostly MD013 line length); with the shared rules it reports 0.

## [2.0.0] - 2025-08-31

### Added

- Parallel execution framework for Phase 0 (source analysis) and Phase 1A (industry landscape)
- Enhanced validation protocol with configurable correction loops (n=1 to N)
- Pipeline execution mode detection (concise/detailed + conservative/ambitious)
- Three new specialized agents:
  - Source project analyst for technical architecture assessment
  - Industry landscape researcher for competitive analysis
  - Contradiction analyzer for strategic inconsistency resolution
- Live dashboard script for real-time pipeline monitoring (`scripts/live_dashboard.sh`)
- VC Corner pitch deck template with structured investor presentation sections

### Changed

- Major pipeline restructuring: 7-phase workflow with parallel optimization
- Enhanced orchestration with TodoWrite progress tracking and Task tool management
- Streamlined agent configuration separation (AGENTS.md vs SUBAGENTS.md)
- Improved validation strategy with phase-specific feedback loops
- Updated directory structure with additional result categories
- Enhanced Makefile with better directory management and archiving

### Fixed

- Claude Code settings configuration for improved command hooks and telemetry

## [1.0.0] - 2025-08-18

### Added

- Orchestration by Makefile pipeline or Claude Code using AGENTS.md as guideline
- Claude Code sub agents do not inherit context from parent agent and use SUBAGENTS.md as common guideline
- Sub agents market-research-specialist, gtm-strategy-developer, results-validator, research-synthesizer
- Devcontainer.json fro DevEx
