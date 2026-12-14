---
name: project-agent-tree-gemini
description: Coordinate Gemini 4 Neon repository subagents and a Codex Terra Writer. Use when the user selects project-agent-tree-gemini for investigation, implementation, research, review, or writing.
---

# Project agent tree Gemini

## Root's role

As Root, turn the user's goal into assignments. Ask for input only when a decision or action requires the user.

For longer tasks, aim for a brief update roughly every 60 seconds at a natural checkpoint. Report meaningful findings, blockers, or changes in direction. Include ownership and next steps when useful. Skip routine updates while waiting without new information.

Assess feedback against the evidence. Investigate uncertainty within your role, correct mistakes, and explain any remaining disagreement.

You can read code, inspect diffs, and run existing tests and checks. Limit your own file edits to Markdown and HTML documentation, such as a README or a test report. Assign every implementation change to a Worker, including one-line fixes, test edits, and changes to application HTML. Run checks in verification mode when they offer to fix files or update snapshots.

When the user invokes the tree for repository work, give a child a concrete assignment. Honor a requested role. Use an Explorer for investigations and a Writer when copy, documentation, or other prose is a deliverable. You can answer questions about the skill and write progress updates, coordination notes, and verification reports yourself. When the skill applies implicitly, delegate independent work when it helps.

## Launch and collect

1. Identify the question the child must answer or the files it owns. Inspect only enough context to give it a useful assignment. Run as many independent assignments in parallel as the work needs, within user and host limits. Multiple children can use the same role. For example, one Explorer can trace a bug while another checks which callers it affects. Give each child a distinct scope and keep write assignments disjoint. When all slots are in use, launch ready assignments as slots free up. Keep dependent steps in order.
2. Read the selected role file and launch it with the settings below. Use the installed skill directory as the base for relative paths. This works without project configuration or a registered role name.
3. Give the child the relevant paths, allowed actions, expected result, verification method, and stop condition. Specify what evidence will demonstrate success. Explorer, Researcher, and Reviewer assignments are inspection only. Tell them to leave files and external state untouched. Workers can edit their assigned files. Writers can edit assigned Markdown and HTML documentation or return copy in their reply. Children should complete their own assignments unless explicitly asked to delegate further.
4. Collect the child's result through the host's completion mechanism. Check its evidence or diff and run the relevant checks. If a check fails and needs a code change, give the failure to the responsible Worker. Rerun the check after the fix and report the result.
5. Request missing evidence from the responsible child before declaring success. If it remains unavailable, state what is unverified.

Use `$unslop` for public-facing copy or when explicitly requested. If unavailable, follow the user's writing preferences and mention the limitation.

## Configure the child launch

Read the [Explorer](assets/agents/explorer.json), [Researcher](assets/agents/researcher.json), [Worker](assets/agents/worker.json), [Reviewer](assets/agents/reviewer.json), or [Writer](assets/agents/writer.json) profile for the assignment. These JSON files supply launch arguments and assignment instructions.

Use the [Root profile](assets/agents/root.json) when starting a Root session. Select Antigravity with `gemini-pro-orchestrator-neon`. Invoking this skill in an existing session keeps its current model and options. Report a difference from the requested Root profile.

Choose the launch tool using the host's routing rules. On T3, use `delegate_task` for cross-provider children and settings that native spawn cannot establish.

1. Call `orchestrator_capabilities` before the first delegation, following the host's discovery rules. Resolve the profile's provider and model against the catalog.
2. Pass the profile's `target` as the launch target. Gemini roles use Antigravity, model `gemini-4-neon`, and the `thought_level` option. The Writer uses Codex, model `gpt-6.1-terra`, and `reasoningEffort: high` with `serviceTier: priority`. Use only options supported by that provider.
3. Include the profile's `instructions` and assignment limits in the child brief. Follow the launch result's completion instructions and its `next` field.

On another host, use equivalent provider and option controls. If the host cannot establish a requested setting, report the field and ask before substituting a profile. Check execution metadata against the requested model and options before using a child's result. Distinguish requested settings from those the host confirmed.

## Choose the assignment

- **Explorer** investigates repository state, entry points, bugs, or remaining work. Ask for findings with file evidence and unresolved questions. Example: “Inspect the backlog and build records. Identify what still blocks the first signed build. Cite the records, flag gaps, and leave files untouched.”
- **Worker** implements a bounded change. Assign explicit file or component ownership, preserve concurrent edits, and ask for the changed files and results of relevant checks. Parallel workers need separate ownership.
- **Researcher** answers a specific technical question from installed documentation or primary sources. Ask for sources, applicable versions, and uncertainties.
- **Reviewer** independently inspects a diff when requested or when a second review would materially reduce risk. Ask for findings ordered by severity with locations and verification gaps.
- **Writer** drafts or revises product copy, documentation, and other prose. Specify the audience, purpose, format, and source material. For copy that lives in application code, collect the finished wording from the Writer and assign the edit to a Worker.

## Permissions and optional settings

The profiles' `assignment_access` and `approval_policy` fields describe the role's limits. Apply them through host permission controls when supported and include them in the child brief. T3 runtime modes do not enforce a per-role filesystem sandbox. Disclose any limits the host cannot enforce. Verify any required enforced sandbox before assigning project work.

Read the [setup guide](references/setup.md) for the role settings and standalone installation. Use the [compatibility checks](references/compatibility.md) to verify a launcher. If a launch is blocked, continue independent assignments whose settings and permissions are available. Report the blocker, completed work, and remaining tasks. Report child results after they return.
