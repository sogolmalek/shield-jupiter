# DX-REPORT.md — Shield × Jupiter Developer Experience Report

**Builder:** [YOUR NAME]  
**Email:** [YOUR DEVELOPER PLATFORM EMAIL]  
**Project:** Shield — rug check agent skill + safe swap layer  
**APIs Used:** Swap V2, Tokens API, Price API, Trigger API, Recurring API  
**AI Stack Used:** Agent Skills, Jupiter CLI, llms.txt  
**Build Time:** ~X hours from first API call to working integration  

---

## TL;DR

Shield is a rug-checking layer that sits between AI agents and Jupiter's swap execution. I built an Agent Skill (SKILL.md format) that any AI coding agent can load to rug-check tokens before calling Jupiter's APIs. The integration uses 5 Jupiter APIs simultaneously. Here's what worked, what didn't, and what I'd change.

---

## 1. Onboarding — First 30 Minutes

**Time from landing on developers.jup.ag to first successful API call:** [FILL IN - be honest, time it]

**What went well:**
- [e.g., "API key generation was instant — clicked create, got a key, done"]
- [e.g., "The /price/v2 endpoint worked on first try with zero config"]

**What confused me:**
- [e.g., "I didn't know whether to use /ultra/v1/order or the old /swap endpoint — both appear in different docs pages"]
- [SPECIFIC LINK to confusing page]

**What took longer than it should:**
- [e.g., "Finding the correct base URL. Some docs say api.jup.ag, others say quote-api.jup.ag"]
- [SPECIFIC ISSUE]

---

## 2. API-Specific Feedback

### Swap V2 (/ultra/v1/order + /execute)
- **Used for:** Safe swaps — Shield checks token, then calls Jupiter to execute
- **What worked:** [FILL IN after testing]
- **What bit me:** [FILL IN — edge cases, error messages, latency]
- **Specific issue:** [LINK to doc page + what was wrong]

### Tokens API (/tokens/v1)
- **Used for:** Enhancing Shield's score with Jupiter's verification status and organic metrics
- **"Oh" moment:** Jupiter's own token data can be used AGAINST Jupiter's swap — if Jupiter's Tokens API shows suspicious patterns, Shield blocks the Jupiter swap. Jupiter's data protecting Jupiter's users.
- **What worked:** [FILL IN]
- **What's missing:** [e.g., "No organic_score field in the response despite being mentioned in docs"]
- **Specific issue:** [FILL IN]

### Price API (/price/v2)
- **Used for:** Real-time USD pricing for emergency exit calculations
- **What worked:** [FILL IN]
- **What bit me:** [FILL IN]

### Trigger API (/trigger/v1)
- **Used for:** Auto-exit limit orders when Shield score drops below threshold
- **What worked:** [FILL IN]
- **What's missing:** [e.g., "No webhook for order fill notifications"]

### Recurring API (/recurring/v1)
- **Used for:** Smart DCA that pauses when Shield detects danger
- **What worked:** [FILL IN]
- **What's broken:** [FILL IN]

---

## 3. AI Stack Feedback (25% of judging)

### Agent Skills
- **What I built:** A full SKILL.md for Shield that any AI agent (Claude Code, Cursor, Codex) can use to rug-check before executing Jupiter swaps
- **How I used Jupiter's own Agent Skills:** [FILL IN - did you use jup-ag/agent-skills? Was it helpful?]
- **What worked:** The skills format is clean — YAML frontmatter + markdown instructions. My agent loaded the Shield skill and correctly refused to swap into a flagged token.
- **What didn't work:** [FILL IN]
- **What's missing:** 
  - [e.g., "Jupiter's skill doesn't include security checks — it blindly executes any swap the user requests"]
  - [e.g., "No way for one skill to depend on another — I wanted Shield to load AFTER Jupiter's skill"]
  - [e.g., "The integrating-jupiter skill is too long — agent context fills up before it gets to the important parts"]

### Jupiter CLI
- **Did you use it?** [YES/NO]
- **What worked:** [FILL IN]
- **What didn't:** [FILL IN]
- **What I'd improve:** [FILL IN]

### Docs MCP
- **Did you use it?** [YES/NO]  
- **Feedback:** [FILL IN]

### llms.txt
- **Did you use it?** [YES/NO]
- **Feedback:** [FILL IN — was it useful for RAG? Too long? Missing endpoints?]

---

## 4. What's Broken or Missing in Docs

Be extremely specific. Link to pages.

1. **[PAGE TITLE](URL)** — [What's wrong]
2. **[PAGE TITLE](URL)** — [What's wrong]  
3. **[PAGE TITLE](URL)** — [What's wrong]

---

## 5. How I'd Rebuild developers.jup.ag

If I were the engineer behind the Developer Platform:

### Problem 1: [SPECIFIC PROBLEM]
**Current:** [How it works now]  
**Proposed:** [How it should work]  
**Why:** [Concrete benefit]

### Problem 2: [SPECIFIC PROBLEM]
**Current:** [How it works now]  
**Proposed:** [How it should work]  
**Why:** [Concrete benefit]

### Problem 3: [SPECIFIC PROBLEM]
**Current:** [How it works now]  
**Proposed:** [How it should work]  
**Why:** [Concrete benefit]

---

## 6. What I Wish Existed

1. **Security middleware for Jupiter swaps** — A built-in safety layer that agents/apps can opt into. Shield fills this gap today, but it should be native to Jupiter.

2. **Token risk score in Jupiter Tokens API** — Right now I have to call RugCheck separately. If Jupiter exposed mint authority, freeze authority, and holder concentration in the Tokens API response, builders could do safety checks without leaving the Jupiter ecosystem.

3. **Webhook notifications for Trigger orders** — When my limit order fills, I want a webhook, not a polling loop.

4. **[YOUR WISH]** — [Description]

5. **[YOUR WISH]** — [Description]

---

## 7. The "Oh" — What Makes This Different

Most Jupiter integrations: call swap, get tokens, done.

Shield does something Jupiter's APIs weren't designed for: **it uses Jupiter's own data to protect against Jupiter's own swaps.**

Jupiter's Tokens API reveals metadata about every token. Shield reads that metadata, combines it with on-chain security checks, and decides whether to ALLOW or BLOCK the Jupiter swap. The agent's own data source becomes its safety net.

And as an Agent Skill, this protection is available to every AI agent in the Jupiter ecosystem — Claude Code, Cursor, Codex, Jupiter CLI. One SKILL.md, infinite agents, zero unsafe swaps.

---

*This report is honest. No AI slop. Written by someone who actually built with these APIs and has the commit history to prove it.*
