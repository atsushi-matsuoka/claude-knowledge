# Claude product surfaces

Last verified: 2026-12-21

December 21 review scope: current plugin component support and December Enterprise Plugins API release notes. Earlier historical sections retain their original verification scope.

## App experience and feature boundaries (verified 2026-10-12)

On September 16, 2026 Anthropic announced that chat and Cowork would converge into one Claude conversation experience. Rollout began with Pro and Max across web, desktop and mobile, with other plans following separately. **Do not assume a particular account has received it.** An integrated UI does not remove distinct plugin execution rules: an ordinary chat conversation and an agentic work session can still support different capabilities. Confirm the account, plan, app and component before promising local tools, background execution or file writes.

## Surfaces

- **claude.ai chat**: web, desktop and mobile conversations.
- **Cowork / agentic work**: the desktop app's Cowork mode and the gradually unified Claude experience can handle substantial delegated work; execution environment, local-file reach and approvals depend on the app/session and rollout.
- **Claude Code**: terminal, IDE extensions, the desktop app's Code tab, and cloud sessions (claude.ai/code, routines).
- **Claude API / Claude Platform**: programmatic access, including the Skills API and managed agents.
- **Agent SDK**: Claude Code's agent loop as a library.

## Where Skills come from, per surface

| Skill source | chat | Cowork | Claude Code (local) | Claude Code cloud | API |
|---|---|---|---|---|---|
| Enabled on the claude.ai account (uploaded or from a plugin) | yes | yes, synced at session start | yes when signed in with that account; downloaded to `~/.claude/skills/synced/` | yes | no |
| `~/.claude/skills/` (personal) | no | no | yes | no | no |
| Repository `.claude/skills/` | no | no | yes | yes | no |
| Plugin installed with `/plugin` or `claude plugin install` | no | no | yes, on that machine | no | no |
| Uploaded through the Skills API | no | no | no | no | yes |

Consequences:

- A skill uploaded on claude.ai is not "chat only" anymore: signed-in Claude Code, Cowork and cloud sessions receive it. Synced copies are download-only and never run `` !`command` `` injections.
- A personal `~/.claude/skills/` skill does not reach Cowork or cloud sessions. To cover them, enable it on the claude.ai account (or commit it to the repo for cloud sessions).
- The API has its own upload lifecycle; nothing syncs into or out of it.
- Older Platform pages still say custom Skills never sync across surfaces. The Claude Code skills page is newer and more specific for the account-sync case; re-check both when this matters.

## Plugins, per surface

A plugin folder installs everywhere, but each surface loads a subset:

- **Skills**: chat, Cowork and Claude Code.
- **Agents (subagents) and hooks**: Cowork and Claude Code; ordinary chat may ignore them, while the unified Claude experience has documented exceptions.
- **Remote MCP (http/sse)**: all three (connect it from the plugin's Connectors tab in chat/Cowork).
- **Local MCP (command)**: Cowork on the user's computer and Claude Code; ignored in chat.
- **Top-level `bin/`**: Claude Code only; makes chat and Cowork refuse the whole plugin.
- **Where to add**: chat/Cowork use Customize > Plugins (account-level; a GitHub repo can be added as a marketplace). Claude Code uses `/plugin` or `claude plugin` (machine-level). Account installs appear in Claude Code as synced plugins; CLI installs do not go back to the account.

## Rules

- Never assume something installed on one surface exists on another. Name the surface for each instruction.
- Distinguish "the model can do it" from "this plan, surface, or organization has it enabled".

## Enterprise plugin publishing (December 2026)

The Enterprise Plugins API became generally available December 14. New integrations should use the documented API version and current schema rather than assuming the old beta header remains required; content-scan reason values changed from hyphens to underscores when using the GA contract. On December 18 Anthropic documented staged distribution for Git-synced plugin updates: a newer version can await scanning while an older version is still served. For organization-managed plugins distinguish `latest_version_id` from `served_version_id`, and confirm actual member installation/enablement independently. Member-owned plugins have distinct controls. A merged GitHub commit is not evidence of scanning, serving, synchronization or activation, and none of these account operations is authorized by a repository-only maintenance task.

## Sources

- https://code.claude.com/docs/en/skills (where skills live; Cowork and cloud; synced skills)
- https://claude.com/docs/plugins/platform-support (component support by app)
- https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview (API and upload constraints)
- https://claude.com/resources/articles/cowork-is-now-claude (September 16, 2026 rollout and integrated app experience)
- https://platform.claude.com/docs/en/manage-claude/plugins-api
- https://platform.claude.com/docs/en/release-notes/overview
