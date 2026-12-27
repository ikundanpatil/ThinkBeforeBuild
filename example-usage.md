# Example usage — BeforeBuild

> This example is illustrative. It demonstrates the BeforeBuild workflow; it is **not** a report of research actually performed. No citations are provided and all findings are hypothetical.

## Scenario

**User idea:** "I want to build an AI-powered browser extension that summarizes long web pages and lets users ask questions about them."

**Domain:** AI/ML + Software/application development

## Step 1 — Capture the original idea

The agent captures initial assumptions, not confirmed user-provided facts (budget, team size, browser support, target users, and success criteria require user confirmation):
- Core idea (assumed): AI browser extension for page summarization and Q&A.
- Problem (assumed): Long pages are time-consuming to read; users want quick answers.
- Target user (assumed, requires confirmation): Researchers, students, professionals who read long web content.
- Constraints (assumed, requires confirmation): Browser extension (Chrome/Firefox), limited budget, small team.
- Success criteria (proposed, requires confirmation): Users can summarize and question any page with acceptable accuracy and latency.

## Step 2 — Plan research scope

Relevant stages: 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 12, 14, 15.
Skipped: 7 (academic papers — not central to a product extension), 13 (proof-of-concept — no terminal access in this example).

## Step 3 — Conduct deep research (iterative)

Using impact-based source selection (primary sources for official capabilities; independent corroboration for important market/performance claims; one reliable source for minor facts), the agent would consult:
- Official Chrome/Firefox extension documentation.
- Existing summarization extensions (competing products).
- User reviews and complaints on Chrome Web Store, Reddit, Hacker News, GitHub issues.
- AI model options (open vs. closed, API cost, latency).
- Open-source summarization libraries on GitHub.

Key findings (hypothetical, not verified):
- Several summarization extensions already exist.
- Common complaints: inaccurate summaries, high API cost, privacy concerns, slow performance.
- The extension platform limits persistent background processing (Manifest V3).
- Self-hosted models reduce API cost but increase bundle size and latency.

After a first pass, unanswered questions would remain (for example, whether self-hosted models meet latency targets), so a second round of targeted research would be run before concluding.

## Step 4 — Challenge assumptions

- Is summarization already solved? Many tools exist; what is unique is unclear without more research.
- Is a browser extension the best channel? A web app or read-it-later integration may be simpler.
- Would users pay? Unclear; many free alternatives exist.

## Step 5 — Proof-of-concept

Skipped (no terminal access). Marked as an open question.

## Step 6 — Research completeness

The walkthrough would be assessed against the completion criteria; in this hypothetical example, remaining open questions include terminal access for a local prototype and uncertainty around self-hosted model latency.

## Step 7 — Research report

Produced with sections: executive summary, problem understanding, ecosystem, competitors, user pain points, technology comparisons, feasibility, weaknesses, risks, recommendation, MVP scope, open questions, sources.

## Step 8 — Recommendation and approval

**Illustrative recommendation (not a verified finding):** Do not build a general summarization extension as-is; existing tools are numerous and differentiation is unclear. Instead, consider a niche vertical (for example, research papers or legal documents) where existing tools may perform poorly. This conclusion would need to be re-verified with real evidence before acting on it.

**Approval requested:** The user must approve before any implementation, model API usage, or publishing to extension stores.

## Takeaway

This walkthrough demonstrates the BeforeBuild workflow: capture the idea, plan a domain-adaptive scope, research iteratively with impact-based evidence, challenge assumptions, and recommend a direction only after approval gates are considered. It shows what the process looks like; it is not a record of research actually performed.
