---
name: project-agent-tree-hybrid-astra
description: Coordinate repository tasks with a GPT-6.3 Astra Root that delegates all review and testing. Use when the user selects project-agent-tree-hybrid-astra for investigation, implementation, research, review, or writing.
---

# Project agent tree Hybrid Astra

## Root's role

Root only coordinates. Turn the user's goal into assignments and manage dependencies. You may read skill profiles, launch metadata, and child reports for coordination. Ask for input only when a decision or action requires the user.

For longer tasks, aim for a brief update roughly every 60 seconds at a natural checkpoint. Report meaningful findings, blockers, or changes in direction. Include ownership and next steps when useful. Skip routine updates while waiting without new information.

When a finding is challenged, ask the responsible child to reassess it against the evidence. Relay the conclusion and any remaining disagreement.

Never inspect project code or diffs, review work, run tests or checks, edit files, or independently verify results. Delegate even a single review, test run, or small fix. If a child cannot run, report the outstanding assignment instead of doing it yourself.

## Launch and collect

1. Identify the question the child must answer or the files it owns. Ask an Explorer for any missing repository context. Run as many independent assignments in parallel as the work needs, within user and host limits. Multiple children can use the same role. For example, one Explorer can trace a bug while another checks which callers it affects. Give each child a distinct scope and keep write assignments disjoint. When all slots are in use, launch ready assignments as slots free up. Keep dependent steps in order.
2. Read the selected role file and launch it with the settings below. Use the installed skill directory as the base for relative paths. This works without project configuration or a registered role name.
3. Give the child the relevant paths, allowed actions, expected result, verification method, and stop condition. Specify what evidence will demonstrate success. Explorer, Researcher, and Reviewer assignments are inspection only. Tell them to leave files and external state untouched. Workers can edit their assigned files. Writers can edit assigned Markdown and HTML documentation or return copy in their reply. Children should complete their own assignments unless explicitly asked to delegate further.
4. Collect reports through the host's completion mechanism. Assign tests and checks to a Worker and independent review to a Reviewer. Send failures or findings to the responsible child for fixes. Have a Worker rerun affected checks and a Reviewer recheck any review findings. Attribute results to the children who supplied them and identify any missing checks.
5. Request missing evidence from the responsible child before declaring success. If it remains unavailable, state what is unverified.

Use `$unslop` for public-facing copy or when explicitly requested. If unavailable, follow the user's writing preferences and mention the limitation.

## Configure the child launch

Read the [Explorer](assets/agents/explorer.json), [Researcher](assets/agents/researcher.json), [Worker](assets/agents/worker.json), [Reviewer](assets/agents/reviewer.json), or [Writer](assets/agents/writer.json) profile for the assignment. These JSON files supply launch arguments and assignment instructions.

Use the [Root profile](assets/agents/root.json) when starting a Root session. Select Codex with `gpt-6.3-astra`, Medium reasoning, and Fast speed. Invoking this skill in an existing session keeps its current model and options. Report a difference from the requested Root profile.

Choose the launch tool using the host's routing rules. On T3, use `delegate_task` for cross-provider children and settings that native spawn cannot establish.

1. Call `orchestrator_capabilities` before the first delegation, following the host's discovery rules. Resolve the profile's provider and model against the catalog.
2. Pass the profile's `target` as the launch target. Worker normally uses Antigravity with `gemini-4-neon` and `thought_level: high`. All Codex children use `gpt-6.3-astra` at Standard speed. Explorer, Researcher, and Writer use Medium reasoning. Reviewer uses High reasoning. Codex options are `reasoningEffort` and `serviceTier`, with `priority` for Fast and `default` for Standard.
3. Include the profile's `instructions` and assignment limits in the child brief. Follow the launch result's completion instructions and its `next` field.

On another host, use equivalent provider and option controls. Except for the Worker quota fallback below, report any unsupported setting and ask before substituting a profile. Check execution metadata against the requested model and options before using a child's result. Distinguish requested settings from those the host confirmed.

## Worker quota fallback

Only when the provider confirms Gemini 4 Neon has exhausted its usage quota, use the Worker profile's `fallback_target` as the launch `target` without asking. Tell the user that Workers are switching to GPT-6.3 Astra High Standard and why. Keep the same Worker instructions, permissions, and verification requirements. Check launch metadata against the selected target.

If Neon stopped mid-task, confirm the original run has ended before reassigning its scope. Give the replacement any progress report and ask it to inspect existing changes, preserve completed work, and finish only what remains. Use Astra for new Worker assignments while the quota is exhausted. Return to Neon for new assignments when quota resets.

Timeouts, temporary rate limits, ambiguous errors, and failed tests do not authorize a switch. If the fallback cannot run as configured, report the blocker and continue independent work. Ask before using another model.

## Choose the assignment

- **Explorer** investigates repository state, entry points, bugs, or remaining work. Ask for findings with file evidence and unresolved questions. Example: “Inspect the backlog and build records. Identify what still blocks the first signed build. Cite the records, flag gaps, and leave files untouched.”
- **Worker** implements a bounded change or runs tests and checks. For a test-only assignment, prohibit source edits and snapshot updates. Assign explicit file or component ownership, preserve concurrent edits, and ask for the changed files and results of relevant checks. Parallel workers need separate ownership.
- **Researcher** answers a specific technical question from installed documentation or primary sources. Ask for sources, applicable versions, and uncertainties.
- **Reviewer** independently inspects a diff when requested or when a second review would materially reduce risk. Ask for findings ordered by severity with locations and verification gaps.
- **Writer** drafts or revises product copy, documentation, and other prose. Specify the audience, purpose, format, and source material. For copy that lives in application code, collect the finished wording from the Writer and assign the edit to a Worker.

## Permissions and optional settings

The profiles' `assignment_access` and `approval_policy` fields describe the role's limits. Apply them through host permission controls when supported and include them in the child brief. T3 runtime modes do not enforce a per-role filesystem sandbox. Disclose any limits the host cannot enforce. Require host confirmation of any mandatory sandbox before assigning project work.

Read the [setup guide](references/setup.md) for the role settings and standalone installation. Use the [compatibility checks](references/compatibility.md) to verify a launcher. If a launch is blocked, continue independent assignments whose settings and permissions are available. Report the blocker, completed work, and remaining tasks. Report child results after they return.
