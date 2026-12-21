# Claude Code: where guidance belongs

Last verified: 2026-12-21

December 21 review scope: December Claude Code release notes and current Skills documentation. Earlier historical sections retain their original verification scope.

## December 2026 releases through 2.1.353 (December 18)

- 2.1.340 (December 8): administrators can lock effort through managed `lockedEffortLevel`; user preferences do not override a managed restriction. Verify the actual CLI version and settings before advising.
- 2.1.345: workflow resume avoids re-running already completed agents. Preserve run identity and verify actual saved outputs; a resumed run is not automatically successful.
- 2.1.347 (December 14): the beta `/eval-builder` helps evaluate Code Review against previous pull requests on eligible paid plans. This is distinct from plugin Skill evaluation. Do not launch evaluations that incur usage without approval.
- 2.1.348 (December 15): some noninteractive paths emit managed-hook failures as stderr warnings. A process continuing does not prove every required hook succeeded; inspect logs and required artifacts.
- 2.1.353: JSON output of `claude -p` can contain `earlier_results` when background work initiated another turn. A parser that only checks the last result can miss earlier outcomes. Check the exit status, per-turn results and real artifacts rather than parsing success from a final summary alone.
- MCP-served Skills (documented beta, introduced November 25) use server-qualified invocation names; their `allowed-tools` frontmatter is ignored. Confirm the server's permissions and trust model rather than assuming a remotely served Skill can grant tool access.

## Claude Code release 2.1.337 (December 4, 2026)

- Terminal `/plugin install` accepts Git addresses. Installing from a repository is an explicit code/trust decision, not just a lookup; organization-blocked plugins remain blocked. Use an approved source and verify the installed package and scope.
- Desktop, cloud and Remote Control sessions can move a running skill to the background on supported first-party providers. For forked skills, current Code docs say `background: false` waits for the result; background forks have narrower tool access and edits may be outside the conversation checkpoint. Do not assume a fork carries the full conversation history or that `/rewind` reverses all its edits. Noninteractive SDK/`-p` runs wait for forked skills. Keep these host-specific fields out of portable Skill frontmatter.
- Noninteractive Claude Code and Agent SDK now fail with an error result and exit 1 if auto mode cannot check an action. Treat that as an execution failure, not a reason to disable permission checking. Verify the local CLI version before relying on any new behavior.

## Claude Code release 2.1.330 (November 20, 2026)

- Enterprise Admin Console-managed organizations can sign in through `claude auth login`, after which Claude Code applies organization settings and uses its configured provider/gateway. Do not infer the user's account has this entitlement.
- Recurring scheduled tasks and `/loop` can now run for up to **30 days while the session continues**, rather than seven; tasks created **before** this release still end at seven days. This is not a promise that a shut-down session or computer will keep working.
- `claude plugin install --json` now reports `commandPrinted` and `commandFailed`; inspect the exit status and errors instead of treating an attempted plugin install as success.
- Claude Code 2.1.330 also corrects a plugin-install race and makes changes to permission prompts; confirm the locally installed `claude --version` before depending on the new behavior.

## Earlier Claude Code release: 2.1.319 (November 6, 2026)

The earlier placement/size guidance below was not fully re-audited during this update.

- Terminal Claude Code can now move MCP *task* calls to the background, reporting the result when complete. Set `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` when a workflow needs to await those task calls. This is specific to supported task-style MCP execution; do not generalize to every MCP server or Claude surface.
- The new `permissions.denyInsteadOfPrompting` setting denies tool calls that would otherwise wait for a permission prompt and allows the turn to continue. It applies in terminal sessions, subagents and teammates; it is **not permission escalation**. Check the locally installed Claude Code version before relying on this behavior.
- Current release notes are not proof the local CLI has updated: check `claude --version`, then the applicable change log before prescribing new settings.

## Placement

| Need | Put it in | Context cost |
|---|---|---|
| Facts/rules needed every session (build commands, conventions) | `CLAUDE.md` | every request |
| Rules only for some files | `.claude/rules/*.md` with `paths:` globs | only when matching files are touched |
| Reference material or a repeatable procedure | a Skill | description every request; body when used |
| Noisy side task, parallel research | a subagent (`.claude/agents/`) | isolated; only the summary returns |
| Something that must happen every time, deterministically | a hook | zero unless it returns context |
| Live external data or actions | an MCP server | tool names at start; schemas on demand |
| The same setup across repos or people | a plugin | its skills/agents descriptions every request |

Guidance in `CLAUDE.md` is advisory context. To block an action regardless of what the model decides, use a `PreToolUse` hook.

## Sizes and limits worth checking before advising

- `CLAUDE.md`: target under 200 lines per file. `@path` imports still load at launch, so they organize but do not save context.
- Skill listing: `description` + `when_to_use` truncated at 1,536 characters combined; keep the key use case first.
- `SKILL.md`: keep under 500 lines; move detail into files it links to.
- Once invoked, a skill's content stays in context for the session (re-attached, with a budget, after compaction).

## AGENTS.md interoperability

- Claude Code reads `AGENTS.md` only when no `CLAUDE.md`/`.claude/CLAUDE.md`/`CLAUDE.local.md` exists in the working directory or above (default setting; needs a recent version).
- To share one file across agents, put `@AGENTS.md` at the top of `CLAUDE.md` and add Claude-only notes below it. A symlink also works but breaks on Windows clones.

## Skill frontmatter that only Claude Code understands

`when_to_use`, `disable-model-invocation`, `user-invocable`, `paths`, `context: fork`, `agent`, `background`, `model`, `effort`, `hooks`, `arguments`, `allowed-tools` pre-approval, `` !`cmd` `` injection, `${CLAUDE_SKILL_DIR}`. Skills that must also upload to claude.ai or the API should use only the Agent Skills spec fields (`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`); other fields fail packaging.

## Sources

- https://code.claude.com/docs/en/features-overview
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/skills
- https://code.claude.com/docs/en/changelog
