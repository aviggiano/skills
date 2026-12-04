# skills

Agent skills for Claude Code. Each skill lives in `skills/<name>/SKILL.md`.

| Skill | What it does |
|---|---|
| [fix-ai-slop-writing](skills/fix-ai-slop-writing/SKILL.md) | Measures AI-slop prose, writes a checkable style guide and a prose linter, rewrites existing docs in batched PRs with a fact-preservation check, and keeps new AI writing clean. |
| [spec-driven-parallel-engineering](skills/spec-driven-parallel-engineering/SKILL.md) | Turns requirements into one approved spec and a dependency graph of GitHub issues, runs one agent per ready issue with TDD, and integrates the PRs through a merge train with independent review and enforced quality gates. |
