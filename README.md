# doc-writer-agent

A Claude Code subagent that writes documentation for your code. Ask Claude to document a module, add JSDoc, write a README section or describe an API, and the `doc-writer` agent is selected automatically.

## What it does

- Reads the target files and matches the project's existing documentation style.
- Documents functions with a description, parameters and types, return value and an example.
- Adds inline comments that explain why, not what.
- Documents API endpoints: method, path, request and response shapes, and auth requirements.
- Flags unclear code for refactoring. It never changes functionality.

## Quick start

1. Copy `CLAUDE.md` into your project's root, or into its `.claude/` folder.
2. Open the project in [Claude Code](https://docs.claude.com/en/docs/claude-code/overview).
3. Ask, for example: "Document the auth module" or "Add JSDoc to all functions in utils.js".

See [`INSTRUCTIONS.md`](INSTRUCTIONS.md) for more examples and optional Langfuse tracing.

## Safety

The agent has `Read`, `Grep`, `Glob` and `Write` only: no shell, no network, no commit. Because `Write` rewrites whole files, review every diff before you accept it. See [`HUMAN_IN_THE_LOOP.md`](HUMAN_IN_THE_LOOP.md).

## License

MIT. See [`LICENSE`](LICENSE).
