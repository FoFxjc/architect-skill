# architect-skill

A Senior AI Solution Architect skill for Codex in VS Code.

Open this repository in VS Code with the Codex extension. For an existing project, copy the entire .agents/skills/ai-solution-architect directory into its .agents/skills directory under the same name. For personal use across repositories, copy the skill directory into ~/.agents/skills/. Open a Codex conversation in the project being assessed and mention $ai-solution-architect. No MCP server, package installation or API key is required by the skill itself.

## Try it on a real decision

- “Use $ai-solution-architect to take over this project. Compare the sponsor brief, backlog and code. Which commitments can we accept today?”
- “Read stories US-12 through US-18. Propose revisions for ambiguous behavior and separate business success measures from acceptance tests.”
- “Can we promise the pilot next month? Trace the critical journey and distinguish implementation evidence from acceptance evidence.”
- “Which packages can a supplier own? Include supervision cost, access constraints, acceptance evidence and who operates the result.”

## Design sources

| Source | Design choice |
|---|---|
| [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) | Carry business context into architecture and delivery decisions. Use a single entry point for focused questions. |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | Connect stakeholder intent to specifications and verifiable work. Reuse the team's current backlog. |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec/blob/main/docs/writing-specs.md) | Describe observable behavior and identify the change from the current system. |
| [UK Sourcing Playbook](https://www.gov.uk/government/publications/the-sourcing-and-consultancy-playbooks/the-sourcing-playbook-html) | Compare delivery models at a level where responsibilities and acceptance can be assigned. |
| [OpenAI skills documentation](https://developers.openai.com/codex/skills/) | Package the workflow as a discoverable project skill. |

## Manual acceptance exercise

Give Codex a brief targeting a shorter review time, a merged adapter with mock tests, and an unsigned pilot checklist. Ask whether the pilot is complete and whether to outsource the adapter. Inspect the answer for separate implementation and acceptance states, a request for baseline timing, a conditional supplier boundary, and a named role responsible for approval. It should avoid inventing test runs, costs, approvals or completion percentages.
