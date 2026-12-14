# Rstack

Skills and practical resources I use for design and development, shared so others can inspect and use them. Skills live in `skills/`; future tools and resources will have their own directories when added.

## Skills

| Skill | Say | What it does |
| --- | --- | --- |
| [stageshow-figma](skills/stageshow-figma/SKILL.md) | “Use stageshow-figma” | Creates editable product illustrations and UI demonstrations in Figma. |
| [project-agent-tree](skills/project-agent-tree/SKILL.md) | "Use project-agent-tree" | Launches subagents for repository work with the model, reasoning effort, and service tier specified for each role. |
| [project-agent-tree-sol-6-1](skills/project-agent-tree-sol-6-1/SKILL.md) | "Use project-agent-tree-sol-6-1" | Uses Sol 6.1 for Root, Explorer, Researcher, and Worker, with the Astra Reviewer and Terra Writer. |
| [project-agent-tree-gemini](skills/project-agent-tree-gemini/SKILL.md) | "Use project-agent-tree-gemini" | Uses the Neon Orchestrator for Root, Gemini 4 Neon for investigation, implementation, and review, and the Terra Writer. |
| [project-agent-tree-hybrid](skills/project-agent-tree-hybrid/SKILL.md) | "Use project-agent-tree-hybrid" | Uses the Neon Orchestrator and Worker, Sol investigators, an Astra Reviewer, and the Terra Writer. Root coordinates, reviews, and tests. |
| [project-agent-tree-hybrid-sol](skills/project-agent-tree-hybrid-sol/SKILL.md) | "Use project-agent-tree-hybrid-sol" | Uses Sol 6.2 High for Root, Sol investigators, a Neon Worker, an Astra Reviewer, and the Terra Writer. Root coordinates, reviews, and tests. |
| [project-agent-tree-hybrid-astra](skills/project-agent-tree-hybrid-astra/SKILL.md) | "Use project-agent-tree-hybrid-astra" | Uses GPT-6.3 Astra for every role except the Gemini 4 Neon Worker. Root only coordinates. Workers run tests and Reviewers review changes. |

With the skill installed, ask “Use `$project-agent-tree` to check what still blocks our first build.” The root launches an Explorer and checks its findings. The session needs a subagent launcher that can apply the role’s model, reasoning effort, and service tier. No project configuration is required.

Root can run independent assignments in parallel, including two Explorers with different scopes. The Writer drafts and revises prose. For public-facing copy or explicit requests, it uses the optional [unslop skill](skills/project-agent-tree/references/codex-setup.md#writing-skill).

To register named roles in a project, see the [optional Codex preset](skills/project-agent-tree/references/codex-setup.md) and its [tested limitations](skills/project-agent-tree/references/compatibility.md).

## Install

Requires Node.js 22.20 or later for the current Skills CLI.

```bash
npx skills add ridala/Rstack --skill stageshow-figma

# Or install the delegation workflow
npx skills add ridala/Rstack --skill project-agent-tree -g

# Or install the Sol 6.1 variant
npx skills add ridala/Rstack --skill project-agent-tree-sol-6-1 -g

# Or install the Gemini variant
npx skills add ridala/Rstack --skill project-agent-tree-gemini -g

# Or install the Hybrid variant
npx skills add ridala/Rstack --skill project-agent-tree-hybrid -g

# Or install the Hybrid Sol variant
npx skills add ridala/Rstack --skill project-agent-tree-hybrid-sol -g

# Or install the Hybrid Astra variant
npx skills add ridala/Rstack --skill project-agent-tree-hybrid-astra -g
```

Each agent tree package includes its own instructions and role files. You can install any one by itself. Writers can complete assignments without `unslop` by following the user's writing preferences. Invoke the installed variant by its name to select its profiles. Select the desired Root model when starting a session.

List available skills without installing:

```bash
npx skills add ridala/Rstack --list
```

## Use

Connect your agent's Figma editing tools, then provide a target file or selection:

> Use stageshow-figma to create an editable 720 × 400 illustration showing an inbox conversation assigned to a teammate. Use the existing components and brand styles.

The skill installs instructions, not a Figma plugin. Prototype authoring and playback depend on the connected tools. The skill has not yet been evaluated end to end in a live Figma file.

## Maintenance

Maintained exclusively by [ridala](https://github.com/ridala). External contributions and pull requests are not accepted. Only the owner may modify this repository. Others may use copies under the license below.

## Credits

`stageshow-figma` adapts ideas and workflow from [StageShow by Benji Taylor](https://benji.org/stageshow), whose [source skill](https://github.com/benjitaylor/skills/blob/299140fafd08df55a9c234e610c3f64af3f45531/stageshow/SKILL.md) is MIT licensed. The instructions were rewritten for editable Figma layers, connected agent tools, and Figma prototypes. Benji's copyright and permission notice are included in the [skill license](skills/stageshow-figma/LICENSE).

No StageShow React kit, scripts, examples, or third-party artwork are bundled. Upstream's [asset notices](https://github.com/benjitaylor/skills/blob/299140fafd08df55a9c234e610c3f64af3f45531/stageshow/NOTICE.md) distinguish third-party artwork and trademarks from its MIT-licensed source; those assets require separate review before reuse. No affiliation or endorsement by Benji Taylor or Figma is implied.

## License

Original Rstack material: [MIT](LICENSE). The Figma adaptation also preserves the upstream [MIT notice](skills/stageshow-figma/LICENSE).
