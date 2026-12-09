# AGENTS.md: for AI coding agents working on BorderDrift

**Read [CLAUDE.md](CLAUDE.md) first, all of it, before you change anything.** It is the project's
rulebook. It is named for one agent, but every rule in it is about the project, and it binds
every agent and every human contributor the same way. Where it conflicts with your own defaults,
CLAUDE.md wins. This file adds only what applies to having more than one agent, so the rules
are written down in one place.

## The rules most often broken

These are a reminder, not a replacement. The full wording is in CLAUDE.md.

- **Sources, never memory.** Never draw, estimate, or fill in a border, date, or event from your
  own knowledge. No source means no data, and the gap is recorded instead. Never interpolate
  between two sourced borders.
- **Control, recognition, and claims stay separate,** and every date and shape records its
  precision.
- **Describe and attribute; don't adjudicate.**
- **Check licenses before importing.** Third-party data lives only in `data/imports/<dataset>/`.
  Never hand-edit files there (the crosswalk YAML is the one exception).
- **Test data is obviously made up** ("Testland"), never real-looking.
- **No code for a phase until the maintainers have approved its plan.** When a decision belongs
  to the maintainers (licenses, scope, sources, styling tradeoffs), ask.

## Privacy

Maintainers stay pseudonymous. Never write a maintainer's personal details (real name, personal
accounts, location, school, employer) into anything that could become public: files, commits,
issues, pull requests, comments. Write "the maintainers". If you learn such a detail during a
session, keep it out of everything you write.

Commits use the project identity (`borderdrift`, already set in this repository's git config)
with UTC timestamps. Before any push, check that `git log --format='%an <%ae> %ad'` shows only the
project identity and `+0000`. Never ask for, type, or store passwords or tokens.

## Working alongside other agents

- **Your own branch.** Work on a branch named for your agent and topic (for example
  `gemini/<topic>` or `claude/<topic>`). Never commit to, rebase, or force-push another agent's
  branch, and never commit straight to `main`.
- **Look before you edit.** Before changing a file, check whether a recent commit or another
  agent's branch is changing it too (`git log --all --oneline -- <file>`). If you'd collide,
  tell the maintainer instead of guessing which version wins.
- **One rulebook.** When a decision changes, update CLAUDE.md and the relevant file in `docs/`, so
  every agent reads the same thing. Don't start a separate rules file for your own agent.
- **Ask before anything outward-facing:** pushing, opening pull requests, commenting on GitHub,
  releases, and repository settings.
- **Reaching main:** finished work lands by fast-forward, never GitHub's merge button, which
  stamps a time zone. [docs/reviewing.md](docs/reviewing.md) has the steps. The maintainers decide
  what lands.
- **Reviewing each other.** An agent may review another agent's branch against the checklist in
  CLAUDE.md ("Review checklist for data changes"). A review is advice for the maintainers, never
  approval.

## How to work

- The maintainers aren't programmers by training. Work in small steps. After each one, commit
  with a clear message, say how to see it running locally, and explain the decisions in plain
  language.
- Commands run in PowerShell on Windows. The commands are listed in CLAUDE.md and the README.
- Before calling something done, run `npm run typecheck` and `npm test`, plus `npm run validate`
  for data changes. Report failures as they are.
- The map should be beautiful as well as correct. When honesty and looks pull apart, offer options
  that are both truthful and attractive. Never bend the sourcing rule to get there.
