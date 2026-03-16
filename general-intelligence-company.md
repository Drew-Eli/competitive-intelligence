# The General Intelligence Company of New York

**Website:** https://generalintelligencecompany.com
**Founded:** January 2025
**HQ:** 245 Lexington Avenue, Floor 4, New York City
**Funding:** $10.7M total ($8.7M seed led by Union Square Ventures)
**Team size:** ~5 people

---

## Founders

- **Andrew Pignanelli** — Co-founder / CEO
- **Abhishyant Khare** — Co-founder / CTO

## What They Do

Applied AI lab building **Cofounder** — a platform that coordinates multiple specialized AI agents to automate entire businesses end-to-end. Their pitch: "enable the one-person billion-dollar company."

They position themselves in the "agentic AI" space — autonomous systems that run businesses with minimal human intervention. The core insight they sell: individual AI agents (coding, support, marketing, sales) are powerful but siloed. Cofounder acts as the orchestration layer that coordinates across all of them.

## Product: Cofounder

- Natural language interface for business automation
- Multi-agent coordination system — users give instructions, Cofounder delegates to specialized agents
- Transitioning from "assistant" to "full-stack agent company platform"
- Covers: product/engineering, sales/GTM, customer support, operations
- Notion integration demonstrated
- No public pricing found

### Roadmap

- 2026 milestone: demonstrate a software company operated entirely by AI agents
- Evolving from assistant tool → full autonomous platform

## Funding & Investors

| Round | Amount | Lead | Date |
|-------|--------|------|------|
| Pre-seed | ~$2M | Compound, Acrew Capital | Early 2025 |
| Seed | $8.7M | Union Square Ventures | Late 2025 |

**Notable angels:** Scott Belsky (Adobe CPO), Yohei Nakajima (creator of BabyAGI)

## Tech Stack (Internal)

They run a 5-person team (CEO, CTO, Frontend Engineer, Backend Engineer, Researcher) and are heavily dogfooding AI agents:

| Category | Tools |
|----------|-------|
| Project management | Linear |
| Version control | GitHub |
| Database/Auth | Supabase |
| Deployment | Render |
| Error monitoring | Sentry |
| Analytics | PostHog |
| Documentation | Notion |
| AI coding (async) | Devin |
| AI coding (sync) | Cursor |
| Orchestration | Cofounder (own product) |

### Internal Workflow

- Nearly every Linear ticket gets assigned to Devin first for initial implementation
- Engineers refine PRs in Cursor — claim ~50 commits/day/engineer
- Overnight automation: Sentry errors → PostHog context → auto-assign to Devin or engineers before standup
- Cofounder generates feature docs using Deepwiki for codebase analysis
- Cofounder handles ~25% of CEO emails with draft responses
- Automated candidate screening: resume analysis, GitHub profile evaluation, location filtering
- Customer support emails auto-categorized and routed (bugs → Devin, feedback → Linear roadmap)

## Competitive Positioning

### Their Narrative

- Existing AI tools are "point solutions — vertical agents across single job functions"
- Current approaches rely on custom code, narrow functions, deterministic workflows
- They want to be the unified coordination layer
- "Making launching a real-world business as easy as playing a video game"

### Strengths

- Strong VC backing (USV is tier-1)
- Clear vision and messaging around "one-person billion-dollar company"
- Dogfooding heavily — running their own company on their product
- Small team shipping fast with AI-augmented development
- NYC presence (talent + enterprise proximity)

### Weaknesses / Risks

- 5-person team against a massive vision — execution risk is high
- No public pricing or self-serve access observed — still early/invite-only
- "Full-stack business automation" is an extremely broad scope
- Heavy reliance on third-party AI (Devin, Cursor, foundation models) — value prop is orchestration, not the underlying capability
- Supabase + Render stack may face scaling limits for enterprise
- 2026 "fully AI-run company" milestone is ambitious and easy to miss

## Relevance to Vevria

**Direct competitor.** They are building essentially the same thing — AI agents that run companies autonomously. Key differences:

| Dimension | General Intelligence Co | Vevria |
|-----------|------------------------|--------|
| Approach | Orchestration of existing AI tools (Devin, Cursor, etc.) | Custom CEO + coding agents built in-house |
| Deployment | Likely SaaS / hosted | Railway-deployed per-company instances |
| Stage | $10.7M raised, ~5 people | Bootstrapped, building |
| Market angle | "One-person billion-dollar company" | AI company platform with founder oversight |
| Tech | Supabase, Render, external agents | Rust backend, Railway, custom agent pipeline |
| Open source | No indication | GitHub org (Drew-Eli) |

### What We Can Learn

1. **Messaging matters** — their "one-person billion-dollar company" tagline is sticky and clear. We need equally sharp positioning.
2. **Dogfooding is credibility** — they run their company on their product and blog about it. We should do the same.
3. **Agent orchestration > single agents** — the market is moving toward coordination layers, not standalone agents. Our CEO agent pipeline already does this but we should emphasize it.
4. **USV-backed validation** — this space has serious investor interest. The market is real.
5. **Their stack has seams** — relying on Devin/Cursor/Supabase/Render means they don't control the full stack. Our Rust backend + custom agents is a potential moat if we can ship fast enough.

---

*Last updated: 2026-03-16*
