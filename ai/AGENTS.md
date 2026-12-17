# Global instructions for coding agents

Shared by Claude Code (`~/.claude/CLAUDE.md`) and opencode
(`~/.config/opencode/AGENTS.md`); both are symlinks to `ai/AGENTS.md` in the
dotfiles repo. Keep this file tool-neutral: no tool-specific syntax such as
`@file` imports, which only Claude Code understands.

## Git commits

Use Conventional Commits for every commit message and PR title. The full
cheatsheet is `basic_docs/commits-cheatsheet.md` in the dotfiles repo.

Format: `<type>(<scope>): <subject>`

- `<scope>` is optional.
- Write the subject in the present tense, e.g. `feat: add hat wobble`.

Types:

- `feat`: add or remove a feature of the API or UI
- `fix`: fix an API or UI bug of a preceding `feat` commit
- `refactor`: restructure code without changing API or UI behaviour
- `perf`: a `refactor` that improves performance
- `style`: changes that do not affect meaning (whitespace, formatting, missing semicolons)
- `test`: add missing tests or correct existing ones
- `docs`: documentation only
- `build`: build tooling, CI pipeline, dependencies, project version
- `ops`: infrastructure, deployment, backup, recovery
- `chore`: anything else, e.g. editing `.gitignore`

## No attribution

Never add attribution to commits or pull requests: no `Co-Authored-By`
trailers, no "Generated with ..." lines, no mention of the AI tool used.

## Settings files are public

The user-level settings files (`~/.claude/settings.json`,
`~/.config/opencode/...`) are symlinks into a public dotfiles repo. Put only
generic settings there. Anything naming a project, host, URL, account ID,
local path, or secret goes in an untracked local file instead:
`~/.claude/settings.local.json` for all projects, or
`<project>/.claude/settings.local.json` for one project.
