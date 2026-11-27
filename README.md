# Advanced spec-driven workflows

References and a starter template from the talk **Advanced Spec-Driven Workflows** by
Michael van der Bend.

> Humans define the work and judge the result. Agents do the heavy lifting in between.

- [The flow](#the-flow)
- [The template](#the-template)
- [Get started](#get-started)
- [Beyond Spec Kit](#beyond-spec-kit)
- [References](#references)

## The flow

| Step | What happens | Who |
| --- | --- | --- |
| **Specify** | Intent, users, acceptance criteria | You + agent |
| **Clarify & plan** | Open questions, architecture and trade-offs | You decide |
| **Tasks** | Small, testable tasks with dependencies | Agent drafts, you check |
| **Execute** | Code, tests and a pull request per task | Autonomous |
| **Review** | AI review first, then people | You merge |

The first three steps happen locally with [Spec Kit](https://github.com/github/spec-kit), with you
steering. From there, the template in this repo runs the execution layer on GitHub:

```mermaid
flowchart LR
    A["tasks.md"] -->|"/speckit.taskstoissues"| B["Feature issue<br/>+ task sub-issues<br/>+ blockers"]
    B -->|"label: speckit"| C["assign-speckit-tasks<br/>(agentic workflow)"]
    C -->|"picks a specialist"| D["Copilot cloud agent<br/>as custom agent"]
    D --> E["Pull request"]
    E --> F["copilot-pr-review-gate<br/>Copilot code review → merge"]
    F -->|"issue closed"| C
    F -->|"last task closed"| G["feature-screenshot<br/>(agentic workflow)"]
```

The demo repository with the full run is
[planet-pizza-speckit](https://github.com/mvanderbend-msoft/planet-pizza-speckit).

## The template

Copy the contents of [`template/`](template/) into the root of your repository.

| File | What it does |
| --- | --- |
| [`.github/copilot-instructions.md`](template/.github/copilot-instructions.md) | Starter instructions: how to build and test, what to check before a PR, what to leave alone, what to do when unsure. |
| [`.github/agents/*.agent.md`](template/.github/agents/) | Four specialist [custom agents](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents): `frontend-engineer`, `backend-engineer`, `design-assets` and `tester`. Each has its own scope, rules and "done when". |
| [`.github/agents/speckit.taskstoissues.agent.md`](template/.github/agents/speckit.taskstoissues.agent.md) | A customized Spec Kit command. It turns `tasks.md` into a feature issue with task sub-issues and native blocked-by dependencies, and only then adds the `speckit` label that starts the workflow. |
| [`.github/workflows/assign-speckit-tasks.md`](template/.github/workflows/assign-speckit-tasks.md) | [Agentic workflow](https://github.github.com/gh-aw/). Runs when a task is labeled or closed, finds tasks with no open blockers, lets an agent pick the right specialist, and assigns the issue to Copilot cloud agent with that custom agent. Max two tasks in parallel. |
| [`.github/workflows/copilot-pr-review-gate.yml`](template/.github/workflows/copilot-pr-review-gate.yml) | When Copilot finishes a PR: mark it ready, request Copilot code review, merge if clean, otherwise ask `@copilot` for one fix round and merge after. |
| [`.github/workflows/feature-screenshot.md`](template/.github/workflows/feature-screenshot.md) | Agentic workflow. When the last task of a feature closes, it starts the app, takes a screenshot, checks each acceptance scenario from the spec and closes the feature issue. |
| [`.github/workflows/copilot-setup-steps.yml`](template/.github/workflows/copilot-setup-steps.yml) | Prepares the cloud agent's environment so it can build and test. |
| `*.lock.yml` | Compiled versions of the agentic workflows. Recompile after every change with `gh aw compile`. |

Lines marked with ✏️ are the places to adapt to your project. The custom agents assume a
`frontend/` + `backend/` layout, so rename or replace them to match yours, and keep the
specialist list in `assign-speckit-tasks.md` in sync.

> [!IMPORTANT]
> The review gate merges pull requests without a human approval. Start with it on a sandbox
> repository, keep branch protection and required checks on `main`, and decide which changes
> still need a person.

## Get started

1. **Copy the template** into your repository.

2. **Install Spec Kit** for GitHub Copilot, keep the customized `speckit.taskstoissues` files from this template:

   ```bash
   uvx --from git+https://github.com/github/spec-kit.git specify init --here --ai copilot
   ```

3. **Install GitHub Agentic Workflows** and compile:

   ```bash
   gh extension install github/gh-aw
   gh aw compile
   ```

4. **Add secrets** to the repository:
   - `GH_AW_AGENT_TOKEN`: a fine-grained personal access token of a user who can assign Copilot
     cloud agent and merge PRs. A user token is needed because events from `GITHUB_TOKEN` don't
     trigger other workflows, and only a user can ask `@copilot` for changes.
   - `COPILOT_GITHUB_TOKEN`: the token the agentic workflows use for the Copilot engine, see the
     [gh-aw documentation](https://github.github.com/gh-aw/).

5. **Enable Copilot cloud agent** for the repository and adapt the lines marked ✏️.

6. **Run the flow:** `/speckit.specify` → `/speckit.clarify` → `/speckit.plan` → `/speckit.tasks`
   → `/speckit.taskstoissues`. Then let the agents take it from there.

**Start small.** You don't need all of this on day one. Take one spec, split it into a few small
issues, and assign them to the cloud agent. Add more only when you see it helps.

## Beyond Spec Kit

- **Monorepos:** Spec Kit is directory-scoped, the nearest `.specify/` wins. Run
  `specify init apps/web` per project, and use `SPECIFY_INIT_DIR` to pick a project from the root
  or in CI. Branches are shared, constitutions don't inherit. See
  [Spec Kit in a monorepo](https://github.github.com/spec-kit/how-to/monorepo.html).
- **OpenSpec:** a lighter alternative. `openspec/specs/` is the source of truth,
  `openspec/changes/<name>/` holds only the delta (ADDED, MODIFIED, REMOVED requirements). Explore,
  propose, apply, archive. See [OpenSpec](https://github.com/Fission-AI/OpenSpec).
- **Adopt, adapt or build your own:** use a framework as is, customize it with
  [presets, extensions and template overrides](https://github.github.io/spec-kit/guides/customization.html),
  or skip the framework and keep a `spec.md` template, a few prompt files and instructions that
  say: no code without a spec.

## References

### The stories

- [Ten Months with Copilot Coding Agent in dotnet/runtime](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/) (Stephen Toub)
- [Nine engineers, 1,211 pull requests in a day: Lessons from building Copilot Cowork](https://commandline.microsoft.com/how-we-built-copilot-cowork-python-to-rust-migration/) (Bas Brekelmans)

### Why spec-driven development

- [The Productivity-Reliability Paradox (arXiv 2605.01160)](https://arxiv.org/abs/2605.01160)
- [Transluce: coding agent behaviors](https://transluce.org/docent/blog/coding-agent-behaviors)
- [GitHub Spec Kit](https://github.com/github/spec-kit)
- [Birgitta Böckeler: Understanding spec-driven development](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)

### Frameworks

- [Spec Kit in a monorepo](https://github.github.com/spec-kit/how-to/monorepo.html)
- [Customize Spec Kit (presets, extensions, overrides)](https://github.github.io/spec-kit/guides/customization.html)
- [OpenSpec](https://github.com/Fission-AI/OpenSpec)

### Build it yourself

- [Copilot cloud agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent)
- [Cloud agent: risks and mitigations](https://docs.github.com/copilot/concepts/agents/coding-agent/risks-and-mitigations)
- [Custom agents](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents)
- [GitHub Agentic Workflows](https://github.github.com/gh-aw/)
- [Demo repository: planet-pizza-speckit](https://github.com/mvanderbend-msoft/planet-pizza-speckit)
- [Lights-out engineering](https://github.com/mvanderbend-msoft/lights-out-engineering)

## License

[MIT](LICENSE). The `speckit.taskstoissues` command is adapted from [GitHub Spec Kit](https://github.com/github/spec-kit) (MIT).
