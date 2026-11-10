# Development

How this project is built and how to contribute. The authoritative rules are in [AGENTS.md](https://github.com/Reid-n0rc/uni-t-uts-mcp/blob/main/AGENTS.md) and [CONTRIBUTING.md](https://github.com/Reid-n0rc/uni-t-uts-mcp/blob/main/CONTRIBUTING.md); this page is the overview.

## Set up

```sh
git clone https://github.com/Reid-n0rc/uni-t-uts-mcp.git
cd uni-t-uts-mcp
npm ci
npm run build        # tsc -> build/
npm run typecheck    # type-checks src and tests
npm test             # vitest (no hardware needed)
npm run inspector    # try the server in the MCP Inspector
```

Requires Node.js 22+. Tests never need an analyzer: they use a mocked connection or an in-process fake SCPI server (`tests/fakeScpiServer.ts`) plus captured instrument fixtures (`tests/fixtures/`).

## Workflow

- **Issues first.** Every piece of work is a GitHub issue (goal, tests to write first, acceptance criteria, size). The [roadmap issue](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/1) lists them all. Keep each task small enough for one sitting.
- **Issue, then branch, then PR.** Work on a branch named `issue-<n>-<slug>`, and open one PR with `Closes #<n>`. No PR without an issue, and nothing goes to `main` except through a PR.
- **Test-driven.** Write failing tests first and commit them, then implement until green, then refactor.
- **Small, reviewable commits.** One logical change each, each building and passing, so the history can be audited.
- **CI.** Build, typecheck and tests run on Node 22 and 24, plus CodeQL. All checks must be green with zero open code-scanning alerts before merging.
- **Signed commits** are encouraged but not required.
- **Documentation is part of done.** A PR that adds or changes a tool, a hardware finding, a workflow rule or the layout updates the matching docs in the same PR.
- **No secrets, serial numbers or real IP addresses** in the repo, issues or PRs. Use placeholders such as `192.168.1.100`.
- **No tags, releases or version bumps** unless the maintainer asks.

## Adding a tool

1. Open an issue; branch `issue-<n>-<slug>`.
2. Write the tests first: integration tests with a mocked connection in `tests/integration/`, including failure modes.
3. Implement it in `src/tools/<group>.ts` (export `register<Group>Tools(server)`) and register it in `src/server.ts`.
   - Read-only tools get `readOnlyHint: true`.
   - Setters validate, use `applyCommands`, read back and warn about adjusted values.
   - Getters use the strict parsers in `src/instrument.ts`.
   - Handlers never throw; return `errorResult(...)`.
4. Add the tool to the `CONTRACT` table in `tests/toolContract.ts` (and canned replies for any new query to `QUERY_REPLIES`), and to the expected names in `tests/unit/server.test.ts`.
5. Document it: a `### \`tool_name\`` section in `docs/tools-reference.md` (a test fails if it is missing), hardware findings in `docs/verified-hardware.md`, SCPI details in `docs/programming-guide.md`, and the README tool table.
6. Verify it on real hardware if you can (below) and record the result.

SCPI syntax comes from the UNI-T programming manuals (links in `docs/references.md`). Do not guess commands; cite the manual section in a code comment when a command is non-obvious.

## Testing on real hardware

Hardware checks are manual and recorded in `docs/verified-hardware.md` (model, firmware, what was observed). Rules of the road:

- Write down every setting before you change it and **restore it afterwards**; finish with a clean `:SYSTem:ERRor?`.
- Respect the instrument's quirks: one query at a time; an unsupported query stalls it for about 2 s and queues a late `-113`; the instrument ignores commands during a single sweep (see [Instrument Behavior](Instrument-Behavior)).
- Never send resets, network-setting changes, lock commands or file writes while probing.
- Probe scripts live in `scripts/` and read the host from `UTS_IP`; they redact serial numbers from their output.
- If you have a different model or firmware, please say which in your PR.

## Parallel work

When several people or agents work at once, each should use its own `git worktree` (not just a branch in the shared checkout), and only one should drive the real instrument at a time.

## Project layout

See [Architecture](Architecture) for the source layout, and the repository's `tests/` folder for unit tests, mocked integration tests, the fake SCPI server and the fixtures captured from the real instrument.

## Releases

Publishing is done by tag-triggered GitHub Actions (npm with provenance, and a Docker image). No release has been made yet; tags and releases are a maintainer decision.
