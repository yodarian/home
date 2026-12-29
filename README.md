# Home Repo

The Home Repo is the starting point for work that spans multiple repositories.
It keeps shared agent guidance, durable project documentation, and pointers to
the repositories that are available from one workspace.

## Repositories

Repository locations and clone instructions are maintained in
[AGENTS.md](AGENTS.md). Add each repository there so an agent can find the
local checkout or clone it when needed.

The shared skills source is the separate
[`yodarian/skills`](https://github.com/yodarian/skills) repository. The
`.agents/skills/` directory in this repository is only an installed harness
copy.

## Documentation

Store durable documentation under `docs/<repo-name>/`, including:

- `GLOSSARY.md` for project-specific terminology
- Architecture decisions
- Other knowledge that should persist across sessions

Unrelated projects should keep their documentation separate. A shared
glossary is only appropriate when projects genuinely use the same terminology.

## Scratch Files

Use `.scratch/<repo-name>/` for temporary specs, tickets, drafts, and other
working files. Scratch files are disposable and are ignored by Git.
