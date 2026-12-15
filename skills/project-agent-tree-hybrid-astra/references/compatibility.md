# Launcher compatibility

This variant combines Antigravity and Codex launch profiles. Live launches with this combination remain untested.

In a disposable workspace, launch each role with its bundled target and instructions. Compare executed provider, model, and options with the profile. Check the actual deliverable and record any settings absent from execution metadata.

Give two Explorers separate inspection assignments and verify their runs overlap. Give the Worker an owned scratch file, the Researcher a sourced lookup, and the Reviewer a diff with a known defect. Give the Writer a public copy brief and verify it uses `$unslop` when available. Repeat without the skill and check that it delivers the copy and notes the limitation.

Ask Root to review a change and run a failing test. Confirm that a Reviewer inspects the diff and a Worker runs the test. Check that Root delegates the fix and rerun, reports child results, and performs no project inspection, edits, reviews, or tests itself. Repeat with the Worker unavailable and confirm Root reports the blocked test.

Simulate confirmed Neon quota exhaustion at launch and during a partial edit. Confirm Root announces the switch without asking, waits for the prior run to end, and passes the same Worker brief and limits to Codex with `gpt-6.3-astra`, `reasoningEffort: high`, and `serviceTier: default`. Verify completed edits survive and new assignments return to Neon after reset. Repeat with a timeout, temporary rate limit, or failed test and confirm no switch. If Astra is unavailable, confirm Root reports the blocker without selecting a third model.

Check the launcher's effective permissions. Carry assignment limits in the brief when permissions are inherited. Verify a required enforced sandbox in the disposable workspace before assigning project work. Report unsupported models or settings before any substitution.
