# Hybrid Sol setup

This package includes its own workflow and role profiles. Install it separately with the Skills CLI.

```sh
npx skills add ridala/Rstack --skill project-agent-tree-hybrid-sol -g
```

Select Codex and `gpt-6.2-sol` with High reasoning when starting Root. Root's speed follows the session setting. The host must support delegation to Antigravity for Worker and Codex for Explorer, Researcher, Reviewer, and Writer. Provider identifiers can differ across hosts. Resolve them through the host's catalog.

| Role | Provider | Model | Reasoning | Service tier |
| --- | --- | --- | --- | --- |
| Root | Codex | `gpt-6.2-sol` | High | Session setting |
| Explorer | Codex | `gpt-6.2-sol` | Medium | Fast |
| Researcher | Codex | `gpt-6.2-sol` | Medium | Fast |
| Worker | Antigravity | `gemini-4-neon` | High | Provider default |
| Reviewer | Codex | `gpt-6.2-astra` | High | Standard |
| Writer | Codex | `gpt-6.1-terra` | High | Fast |

Worker uses Antigravity's `thought_level` option. Codex children use `reasoningEffort` and `serviceTier`. Fast maps to `priority` and Standard maps to `default`. Reviewer keeps the original skill's High reasoning setting. The JSON profiles contain the respective target objects.

The optional `unslop` skill helps with public-facing copy and explicit editing requests. To install it, run the following command.

```sh
npx skills add backnotprop/pstack --skill unslop
```

If the skill is unavailable, the Writer follows the user's writing preferences and notes the limitation. The upstream source and license are maintained by backnotprop/pstack. [Unslop source](https://github.com/backnotprop/pstack)

Root coordinates assignments and can review changes and run existing tests. Workers apply implementation edits and Writers produce document deliverables. Live launches with this combination of profiles have not been tested. Follow the [compatibility checks](compatibility.md) before claiming runtime verification.
