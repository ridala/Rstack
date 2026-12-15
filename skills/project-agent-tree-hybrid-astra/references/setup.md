# Hybrid Astra setup

This package includes its own workflow and role profiles. Install it separately with the Skills CLI.

```sh
npx skills add ridala/Rstack --skill project-agent-tree-hybrid-astra -g
```

Select Codex and `gpt-6.3-astra` with Medium reasoning and Fast speed when starting Root. The host must support delegation to Antigravity for Worker and Codex for the fallback Worker, Explorer, Researcher, Reviewer, and Writer. Provider identifiers can differ across hosts. Resolve them through the host's catalog.

| Role | Provider | Model | Reasoning | Service tier |
| --- | --- | --- | --- | --- |
| Root | Codex | `gpt-6.3-astra` | Medium | Fast |
| Explorer | Codex | `gpt-6.3-astra` | Medium | Standard |
| Researcher | Codex | `gpt-6.3-astra` | Medium | Standard |
| Worker | Antigravity | `gemini-4-neon` | High | Provider default |
| Worker (Neon quota exhausted) | Codex | `gpt-6.3-astra` | High | Standard |
| Reviewer | Codex | `gpt-6.3-astra` | High | Standard |
| Writer | Codex | `gpt-6.3-astra` | Medium | Standard |

Root automatically selects the Worker profile's `fallback_target` only for confirmed Neon quota exhaustion and informs the user. The primary Worker uses Antigravity's `thought_level` option. Codex roles use `reasoningEffort` and `serviceTier`. Fast maps to `priority` and Standard maps to `default`. The JSON profiles contain the respective target objects.

The optional `unslop` skill helps with public-facing copy and explicit editing requests. To install it, run the following command.

```sh
npx skills add backnotprop/pstack --skill unslop
```

If the skill is unavailable, the Writer follows the user's writing preferences and notes the limitation. The upstream source and license are maintained by backnotprop/pstack. [Unslop source](https://github.com/backnotprop/pstack)

Root only coordinates. Workers implement changes and run tests. Reviewers review changes independently. Writers produce document deliverables. Live launches with this combination of profiles have not been tested. Follow the [compatibility checks](compatibility.md) before claiming runtime verification.
