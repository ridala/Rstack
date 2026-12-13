# Gemini setup

This package includes its own workflow and role profiles. Install it separately with the Skills CLI.

```sh
npx skills add ridala/Rstack --skill project-agent-tree-gemini -g
```

Select Antigravity and `gemini-pro-orchestrator-neon` when starting Root. The host must support delegation to Antigravity for Gemini children and Codex for the Writer. Provider identifiers can differ across hosts. Resolve them through the host's catalog.

| Role | Provider | Model | Reasoning | Service tier |
| --- | --- | --- | --- | --- |
| Root | Antigravity | `gemini-pro-orchestrator-neon` | Provider default | Provider default |
| Explorer | Antigravity | `gemini-4-neon` | Medium | Provider default |
| Researcher | Antigravity | `gemini-4-neon` | Medium | Provider default |
| Worker | Antigravity | `gemini-4-neon` | High | Provider default |
| Reviewer | Antigravity | `gemini-4-neon` | xHigh | Provider default |
| Writer | Codex | `gpt-6.1-terra` | High | Fast |

The Antigravity catalog exposes reasoning as `thought_level`. The Writer's Codex launch uses `reasoningEffort` and `serviceTier`. The JSON profiles contain the respective target objects.

The optional `unslop` skill helps with public-facing copy and explicit editing requests. To install it, run the following command.

```sh
npx skills add backnotprop/pstack --skill unslop
```

If the skill is unavailable, the Writer follows the user's writing preferences and notes the limitation. The upstream source and license are maintained by backnotprop/pstack. [Unslop source](https://github.com/backnotprop/pstack)

The Gemini model identifiers and reasoning options were checked against the connected T3 catalog. Live launches with these profiles have not been tested. Follow the [compatibility checks](compatibility.md) before claiming runtime verification.
