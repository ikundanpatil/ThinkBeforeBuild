# BeforeBuild

Deep project research and discovery skill for AI agents. Investigate ideas thoroughly, challenge assumptions, and decide what is genuinely worth building — before implementation begins.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Introduction

BeforeBuild is a portable, reusable AI agent skill for agents that support compatible `SKILL.md` conventions. It assesses whether an initial project idea is worth building, including the possibility of recommending not to build. It is not a project planning template or a generic checklist. It instructs an AI agent to conduct serious, multi-stage research: investigate real-world problems, challenge assumptions, discover opportunities, compare alternatives, and produce evidence-based recommendations.

## Why BeforeBuild exists

BeforeBuild was created because many projects are started on unverified assumptions about the problem, the users, the competition, and the technology. Teams often begin implementing before confirming that the problem is real, that existing solutions do not already solve it, and that the chosen approach is feasible.

BeforeBuild forces a research phase first. It guides the agent to:

- Investigate the original idea and problem deeply.
- Explore the existing ecosystem and competitors.
- Study real user complaints and unmet needs.
- Compare technologies, APIs, models, frameworks, and open-source tools.
- Challenge the idea and identify reasons it might fail.
- Recommend a realistic product direction and MVP scope — or recommend not building at all.

## What problems it solves

| Problem | How BeforeBuild helps |
|---------|----------------------|
| Building something that already exists | Maps competitors and alternatives before any code is written. |
| Solving a problem no one cares about | Surfaces real user pain points and unmet needs. |
| Choosing the wrong technology | Compares APIs, models, frameworks, and tools with trade-offs. |
| Overengineering and unnecessary features | Identifies unnecessary complexity and suggests simpler directions. |
| Unverified assumptions and blind optimism | Challenges weak assumptions and identifies failure modes. |
| Wasted budget and time | Recommends a minimal MVP scope and discloses risks up front. |

## Core capabilities

- **15-stage research methodology** adaptable to any project domain (AI/ML, software, hardware/IoT, startups, education, automation, robotics, science, and more).
- **Evidence verification rules** using impact-based evidence standards: primary sources for official capabilities, independent corroboration for important market/performance claims, one reliable source for minor facts.
- **Independent critical thinking** — the agent argues against the idea, not just for it.
- **Domain-aware reporting** — only relevant sections are produced; nothing is padded.
- **Explicit approval gates** — implementation, spending, and destructive actions require user consent.
- **Platform portability** — designed for agents supporting compatible `SKILL.md` conventions; installation steps vary by host agent; no assumed internet, GitHub, or terminal access.

## Research methodology

The skill includes 15 research stages. Stages are selected based on the project domain; irrelevant stages are skipped and documented.

1. Understand the original idea and problem
2. Explore the existing ecosystem
3. Investigate competitors and alternative solutions
4. Study real user experiences and complaints
5. Identify unmet needs and market gaps
6. Investigate technologies and architectures
7. Research academic papers and emerging approaches (where relevant)
8. Compare APIs, AI models, frameworks, and open-source tools
9. Evaluate technical and financial feasibility
10. Discover advanced possibilities and innovative directions
11. Challenge the original idea and identify failure modes
12. Validate important claims through reliable sources
13. Run proof-of-concept experiments where appropriate
14. Identify risks, limitations, and dependencies
15. Recommend a realistic product direction and MVP

## How to install or use the skill

BeforeBuild is a skill file (`SKILL.md`) plus supporting documentation. There is no package to install, and it is not tied to any single AI agent platform.

1. Copy `SKILL.md` into your AI agent's skill directory, or reference it from your agent configuration. Exact installation conventions vary by host agent.
2. Activate the skill when a user presents a new project idea.
3. Follow the activation workflow and methodology in `SKILL.md`.
4. Produce the research report and request approval before any implementation or spending.

## Example activation prompts

```
"I have an idea for an AI-powered [tool]. Can you research whether it's worth building before I start coding?"
```

```
"I want to build a [hardware device / SaaS / mobile app] that solves [problem]. Please run a deep research assessment."
```

```
"Should I build [X], or does something like it already exist? Investigate the landscape and give me a recommendation."
```

## Repository structure

```
before-build/
├── SKILL.md        # Actionable AI agent skill (activation, methodology, report structure, approval gates)
├── README.md       # This file
├── LICENSE         # MIT License
└── examples/
    └── example-usage.md  # Illustrative workflow (not a real skill execution)
```

## Research principles

- Use impact-based evidence: primary sources for official capabilities, independent corroboration for important market/performance claims, one reliable source for minor facts.
- Prioritize primary sources and official documentation.
- Investigate original GitHub repositories and implementations.
- Read actual user discussions and complaints.
- Prefer recent information for changing technologies.
- Verify claims instead of trusting marketing.
- Never invent statistics, citations, capabilities, or user feedback.
- Clearly disclose uncertainty and research limitations.
- Distinguish verified facts, interpretations, hypotheses, and experimental possibilities.
- Length does not equal quality; a short, well-sourced report is better than a long, unsupported one.

## Contribution information

Contributions are welcome. To contribute:

1. Fork the repository.
2. Make your changes on a feature branch.
3. Ensure `SKILL.md` remains precise, practical, and reusable.
4. Open a pull request with a clear description of the change.

Please do not exaggerate capabilities or add invented features. Keep the skill portable and domain-agnostic.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
