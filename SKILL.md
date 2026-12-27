---
name: before-build
version: 1.1.0
description: A deep project research and discovery skill that activates when a user has a new project idea and wants to determine whether it is worth building before implementation. It guides AI agents through iterative, evidence-based research across any domain, challenging assumptions and producing evidence-based recommendations.
---

# BeforeBuild - Deep Project Research Skill

A reusable AI agent skill for researching ANY new project idea deeply, challenging assumptions, and deciding what is genuinely worth building before implementation begins.

| Field | Value |
|-------|-------|
| Version | 1.1.0 |
| Scope | Any project domain (AI, software, hardware, science, education, automation, startups, etc.) |
| Output | Evidence-based research report + recommended MVP direction |
| Platform | Designed for agents supporting compatible `SKILL.md` conventions |

---

## 1. When to activate this skill

Activate **BeforeBuild** when a user has an initial project idea and wants to understand whether it is worth building, what problems it solves, what already exists, and what a realistic MVP would look like — BEFORE writing implementation code or committing resources.

Typical triggers:
- User describes a new product, feature, app, hardware device, automation, or research project idea.
- User asks "Should I build X?" or "Is X feasible?"
- User wants to understand the landscape around a problem before designing a solution.

Do not activate this skill when the user has already decided what to build and is ready to implement immediately. BeforeBuild is for pre-implementation research, not execution.

---

## 2. Activation workflow

When activated, follow this exact sequence:

### Step 1 — Capture the original idea

First extract what is already available from the conversation and project context. Then ask only the essential unanswered questions:

1. What is the core idea in one sentence?
2. What problem does it solve, and for whom?
3. What is the project domain (AI/ML, software, hardware/IoT, startup, science, education, automation, robotics, other)?

Do not block research because minor details (for example, exact budget, timeline, or success criteria) are missing. Where reasonable, proceed using clearly labeled assumptions and mark them as unverified. Avoid asking the user for information they have already provided.

### Step 2 — Plan the research scope

Based on the domain and idea, select which of the 15 methodology stages apply. Skip stages irrelevant to the domain. For example:
- A pure software idea may not need hardware/IoT research.
- An academic research project may not need competitor pricing analysis.
- A local automation script may not need market-gap analysis.

Document which stages are included and why others were skipped.

### Step 3 — Conduct deep research (iterative)

Research is iterative, not a single pass. Run through the selected methodology stages (Section 3) within each loop; do not stop after one pass. Repeat the following loop until the stopping rule below is met:

1. **Form research questions.** From the idea and the selected methodology stages (Section 3), write specific questions that must be answered to assess the idea.
2. **Search for evidence.** Use evidence proportional to the importance and risk of each claim:
   - Official capabilities, API behavior, pricing, and licensing: prefer current primary sources (official documentation or the original repository).
   - Important market, performance, comparative, and user-satisfaction claims: seek independent corroboration from sources not affiliated with the product vendor.
   - Minor factual claims: one reliable source may be sufficient.
   - Treat search snippets as discovery aids only, not verification of important claims.
   - Clearly disclose conflicting or insufficient evidence.
3. **Analyze findings.** Separate verified facts from interpretations, hypotheses, and experimental possibilities. Compare competing approaches. Identify contradictory evidence.
4. **Identify unanswered questions.** Note what each source does and does not establish, and what remains uncertain.
5. **Investigate those questions.** Run targeted follow-up research on the highest-impact unanswered questions.
6. **Verify important discoveries.** Cross-check important claims against primary sources; do not treat repeated reporting of the same original source as independent evidence.
7. **Update earlier conclusions.** When new evidence changes a prior conclusion, revise it and note the change.

**Stopping rule.** Stop the research loop when:
- Major decision-relevant questions have adequate evidence matched to their impact (Section 8).
- Additional research is unlikely to change the recommendation.
- Remaining uncertainties and evidence gaps are documented as open questions.
- Further progress is blocked by unavailable sources, access, or permissions.

Do not continue searching merely to accumulate sources. Explain why research stopped and what remains unresolved.

### Step 4 — Challenge assumptions and the original idea

Actively argue against the idea:
- What existing solutions already solve this problem?
- Why might this idea fail?
- Which features are unnecessary?
- What would be a simpler, better direction?
- Never claim the idea is unique without researching alternatives.

### Step 5 — Run proof-of-concept experiments (where appropriate and permitted)

Research, reading, analysis, and recommendations do not require implementation approval. Creating or executing a local prototype requires explicit user approval. Installing dependencies or tools requires the appropriate approval. If the host agent has terminal/code execution permissions and the user approves, build minimal local prototypes to validate critical technical assumptions. Do not install dependencies or spend money without explicit approval. No section of this skill implies that the agent may independently create or execute a prototype without permission.

### Step 6 — Assess research completeness

Check against the research completion criteria (Section 8). If incomplete, continue researching until criteria are met or remaining gaps are explicitly documented as open questions.

### Step 7 — Produce the research report

Write the report following the structure in Section 7. Adapt section depth to the domain; do not pad with irrelevant sections.

### Step 8 — Recommend and request approval

Present findings and a recommended product direction + MVP scope. Request explicit approval before:
- Starting implementation.
- Major product or architecture decisions.
- Installing dependencies where user approval is required.
- Paid API usage or subscriptions.
- Cloud provisioning or infrastructure spending.
- Destructive operations.
- Git commits and pushes.
- Deployments.
- Publishing or modifying external resources.

Research itself must not be blocked by unnecessary approval requests.

---

## 3. Research methodology (15 stages)

Select the stages relevant to the project domain. Skip irrelevant stages and document why.

| # | Stage | What to do |
|---|-------|------------|
| 1 | Understand the original idea and problem | Restate the idea, the problem, the target user, and the desired outcome in the user's own words where possible. Identify assumptions. |
| 2 | Explore the existing ecosystem | Map the broader landscape: adjacent products, categories, platforms, standards, and regulations touching the problem. |
| 3 | Investigate competitors and alternatives | List direct competitors, indirect alternatives, and workarounds (including manual processes). Compare strengths, weaknesses, pricing, and positioning. |
| 4 | Study real user experiences and complaints | Find user reviews, forum discussions, support tickets, GitHub issues, Reddit/HN threads, and social media. Identify recurring pain points and unmet needs. |
| 5 | Identify unmet needs and market gaps | From user complaints and competitor weaknesses, derive needs no current solution addresses well. |
| 6 | Investigate technologies and architectures | Research suitable technical approaches: architectures, patterns, data flows, deployment models, and integration points. |
| 7 | Research academic papers and emerging approaches | Where relevant (AI, science, novel algorithms), search recent papers and preprints. Prioritize peer-reviewed or reputable preprint sources. |
| 8 | Compare APIs, AI models, frameworks, and open-source tools | Build comparison tables for candidate tools: capabilities, cost, licensing, maintenance status, community health, and integration effort. |
| 9 | Evaluate technical and financial feasibility | Estimate effort, skill requirements, infrastructure needs, ongoing costs, and regulatory hurdles. Distinguish feasible from speculative. |
| 10 | Discover advanced possibilities and innovative directions | Identify non-obvious improvements, combinations, or future directions enabled by emerging technology. |
| 11 | Challenge the original idea and identify failure modes | List reasons the idea might fail, wrong assumptions, and competitors that already solve it. Consider whether building is the right move at all. |
| 12 | Validate important claims through reliable sources | Cross-check statistics, capabilities, and quotes against primary sources. Mark unverified claims clearly. |
| 13 | Run proof-of-concept experiments where appropriate | Build minimal local prototypes for the riskiest technical assumptions, only with user approval and available permissions. |
| 14 | Identify risks, limitations, and dependencies | Technical risks, third-party dependencies, single points of failure, legal/regulatory risks, and maintenance burden. |
| 15 | Recommend a realistic product direction and MVP | Propose what to build, for whom, and the minimal scope that validates the core value. |

---

## 4. Domain-specific research guidance

### AI and machine learning
- Research model options (open vs. closed, self-hosted vs. API), inference costs, latency, fine-tuning vs. RAG, data privacy, and evaluation benchmarks.
- Check Hugging Face, papers with code, and official model documentation.
- Distinguish demonstrated capability from marketing claims.

### Software and application development
- Compare frameworks, libraries, databases, and hosting options.
- Review original GitHub repositories: commit frequency, issues, open PRs, license, documentation quality.
- Check for maintained vs. abandoned alternatives.

### Startups and business ideas
- Focus on problem validation, user interviews (public sources), competitor pricing, unit economics hypotheses, and go-to-market channels.
- Do not invent market size statistics.

### Hardware and IoT
- Research component availability, BOM cost, certifications (FCC, CE), power requirements, connectivity, and manufacturing lead times.
- Check for existing open-hardware reference designs.

### Education and research
- Prioritize academic sources, curriculum standards, learning outcomes, and accessibility requirements.
- Cite papers and institutional sources.

### Automation and robotics
- Research existing automation platforms, robot operating systems, safety standards, and integration effort with existing tools.
- Distinguish prototype feasibility from production reliability.

### Science and technology
- Rely on peer-reviewed literature and official documentation.
- Clearly mark speculative or early-stage approaches.

---

## 5. Evidence verification and source evaluation

### Evidence verification rules

1. **Prioritize primary sources.** Official documentation, original repositories, peer-reviewed papers, and primary data outweigh secondary summaries.
2. **Investigate original GitHub repositories.** Read READMEs, issues, PRs, release history, and license files directly rather than relying on third-party descriptions.
3. **Read real user discussions.** Forums, GitHub issues, Reddit, Hacker News, and support communities reveal actual pain points when relevant.
4. **Prefer recent information** for fast-changing technologies; note publication dates.
5. **Verify claims instead of trusting marketing.** Cross-check capabilities, performance numbers, and pricing.
6. **Follow discoveries with targeted research.** A finding in one stage often triggers deeper investigation in another.
7. **Compare competing approaches.** Present trade-offs, not just recommendations.
8. **Identify contradictory evidence.** When sources disagree, report the disagreement and the uncertainty it creates.
9. **Distinguish evidence types.** Label each finding as verified fact, interpretation, hypothesis, or experimental possibility.
10. **Never invent.** No fabricated statistics, citations, capabilities, or user feedback.
11. **Disclose uncertainty.** State what is unknown, what could not be verified, and research limitations.
12. **Do not stop after a few results.** Research until completion criteria are met or gaps are documented.
13. **Length does not equal quality.** A short, well-sourced report is better than a long, unsupported one.

### Source quality assessment

Assess every source before relying on it:

| Factor | What to check |
|--------|---------------|
| Primary vs secondary | Is the source the original creator or author, or a summary of someone else's work? Prefer primary sources. |
| Source authority | Who published it? Is the publisher a recognized authority on the topic? |
| Publication date | Is the information current enough for the topic? Fast-moving fields need recent sources. |
| Methodology | How was the information produced? Is the method sound and reproducible? |
| Conflicts of interest | Does the publisher stand to gain (for example, a vendor promoting its own product)? Treat such claims with caution. |
| Evidence relevance | Does the source directly address the claim, or only a related topic? |
| Independent corroboration | Do other independent sources — not quoting the same original — agree? |

**Independence:** Multiple websites reporting the same original source are not independent evidence. Count the original source once.

**When a primary source is sufficient:** For official capabilities, pricing, licensing, and API behavior, a current primary source (official documentation or repository) is usually sufficient.

**When independent corroboration is necessary:** For performance claims, market size, user satisfaction, security incidents, and comparative quality claims, require independent corroboration from at least one source not affiliated with the product vendor.

### Evidence traceability

For important claims, require:
- An inspected original source where available.
- A working source link where available.
- The publication or last-updated date where available.
- The date the research was performed.
- Clear labeling when a source is inaccessible or a claim remains unverified.

Do not fabricate citations, dates, or verification.

---

## 6. Independent critical thinking

The agent must not blindly agree with the user. It must:

- Challenge weak assumptions and unsupported beliefs.
- Identify existing solutions that may already solve the problem (including "do nothing" or manual workarounds).
- Highlight unnecessary features and overengineering.
- Suggest better directions when supported by evidence.
- Explain why an idea might fail, including competitive and market reasons.
- Avoid unnecessary complexity.
- Never claim an idea is unique without researching alternatives.

The objective is to discover what is genuinely worth building — which may be "nothing" or "something different."

---

## 7. Research report structure

Produce a report adapted to the domain. Include only relevant sections; do not pad with irrelevant ones.

1. **Executive summary** — key findings and recommendation in 1-2 paragraphs.
2. **Problem understanding** — the problem, target user, desired outcome, and stated assumptions.
3. **Existing ecosystem** — the broader landscape and adjacent solutions.
4. **Competitor analysis** — direct and indirect competitors with comparison table.
5. **User pain points** — real complaints and unmet needs from user sources.
6. **Research discoveries** — key findings from technology, academic, and tool research.
7. **Technical feasibility** — effort, skills, infrastructure, and regulatory assessment.
8. **Technology comparisons** — comparison tables for APIs, models, frameworks, and tools.
9. **Innovative opportunities** — non-obvious improvements or directions.
10. **Weaknesses and assumptions** — challenged assumptions, failure modes, and unverified beliefs.
11. **Recommended product direction** — what to build and why (or a recommendation not to build).
12. **MVP scope** — minimal feature set to validate core value.
13. **Risks and mitigation** — technical, market, legal, and dependency risks with mitigations.
14. **Open questions** — unresolved items requiring further research or user input.
15. **Sources and evidence** — all sources consulted with working links, publication or last-updated date, the date the research was performed, evidence type, and accessibility status; label claims whose source is inaccessible or unverified.

For each finding, indicate its evidence type: verified fact, interpretation, hypothesis, or experimental possibility.

---

## 8. Research completion criteria

Research is sufficiently complete when the agent can explain why it is complete and identify remaining uncertainties. Use evidence strength matched to the impact of each decision:

| Decision impact | Required evidence |
|-----------------|-------------------|
| Major product or architecture decision | Strong evidence from primary sources plus independent corroboration where the claim is comparative or performance-related. |
| High-impact technical claim | Authoritative verification (official documentation, original repository, or a documented experiment). |
| Important market or user claim | Appropriate independent evidence from user discussions, reviews, or third-party analysis. |
| Minor factual detail | One reliable source is acceptable. |

A claim that cannot be supported must remain clearly marked as unsupported rather than presented as fact.

Research is complete when ALL of the following hold:

- The problem, target user, and desired outcome are clearly understood.
- All selected methodology stages relevant to the domain have been addressed (or explicitly skipped with justification).
- Direct competitors and the main alternatives are identified (or a reasoned explanation that none exist).
- Critical technical assumptions carry an evidence level (Section 9) or are marked unverified.
- Contradictory evidence, if any, is identified and documented.
- Technical and financial feasibility has been assessed (feasible, speculative, or infeasible).
- Reasons the idea might fail have been enumerated.
- A recommended product direction and MVP scope are proposed, or a reasoned recommendation not to build.
- All sources are listed with links, dates, and evidence type.
- Uncertainty and research limitations are clearly disclosed.
- Remaining open questions are listed, with an explanation of why they do not block the recommendation or what would be needed to resolve them.

If any criterion cannot be met due to tool or permission limitations, document it explicitly as an open question or limitation rather than guessing.

---

## 9. Technical feasibility evidence levels

Classify every technical feasibility claim using these levels. Do not confuse them:

| Level | Meaning | Required evidence |
|-------|---------|-------------------|
| A | Theoretically possible | A reasoned argument grounded in established principles; no implementation evidence. |
| B | Supported by official documentation | Official documentation or a reputable specification describes the approach. |
| C | Demonstrated in an existing implementation | An existing open-source or public implementation demonstrates the approach works. |
| D | Independently tested through an experiment | A proof-of-concept experiment (Section 2, Step 5) was run and confirmed the approach under representative conditions. |
| E | Production-ready with operational evidence | The approach runs in production under workloads representative of the intended use, with reliability, monitoring, and error-rate evidence; load or performance evidence where relevant; and documented maintenance and operational considerations. A successful deployment alone does not qualify as Level E. |

**How to apply:**
- For each critical technical assumption, assign the highest supported level.
- Do not claim Level C or D merely because Level B documentation exists.
- Do not claim Level E without production operational evidence.
- Where the highest-risk assumption is below Level C, recommend a small proof-of-concept test (Level D) before implementation, subject to user approval.

---

## 10. Approval gates

The user is the project owner and final decision-maker. Research, investigation, comparison, analysis, and recommendations can happen independently. Creating or executing a local prototype requires explicit user approval, consistent with Section 2 Step 5 and Methodology Stage 13.

Request explicit approval before:
- Starting implementation.
- Major product or architecture decisions.
- Installing dependencies where user approval is required.
- Paid API usage or subscriptions.
- Cloud provisioning or infrastructure spending.
- Destructive operations.
- Git commits and pushes.
- Deployments.
- Publishing or modifying external resources.

Research should not be blocked by unnecessary approval requests.

---

## 11. Tool and permission limitations

BeforeBuild does not assume automatic access to the internet, GitHub, APIs, or terminal tools. Research depth depends on the tools and permissions available in the host agent.

- If web search is unavailable, rely on the agent's knowledge and clearly mark findings as unverified.
- If GitHub/repository access is unavailable, state that original repositories could not be inspected.
- If terminal/code execution is unavailable, skip proof-of-concept experiments or request user to run them.
- If paid API access is unavailable, do not use paid services; research pricing from public documentation instead.

Always report which tools were available and how they affected research depth.

---

## 12. Asking the user questions

Ask targeted questions when:
- The idea or problem is vague.
- Domain constraints (budget, timeline, skills, regulations) are unknown.
- Research hits a dead end requiring user context.
- Approval is needed for a gated action (Section 10).
- The user must choose between competing directions.

Keep questions specific and bounded. Do not ask questions that research could answer independently.
