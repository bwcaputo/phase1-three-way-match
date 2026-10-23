# AI + ERP Hands-On Project Brief

## The Thesis
Help mid-market companies deploy AI agents inside their ERP workflows, starting with procurement and inventory. This document scopes the hands-on technical work required to turn that consulting thesis into demonstrable credibility before the Wipfli ERP Tech Consulting internship begins in Summer 2026.

## Why This Matters
Consulting credibility without technical depth gets commoditized first in the current AI wave. The consultants who survive are the ones who can actually build, not just advise. The ones who can't will be replaced by agents deployed by the ones who can.

The current resume is strong on leadership and thin on shipped code or working agents. Closing that gap is the single highest-leverage career move available in 2026, because:

- ERP is the highest-leverage layer for applied AI in the real economy. It's the connective tissue for how every mid-market and enterprise company makes decisions about money, goods, and people.
- Mid-market has the budget, the pain, and the speed to actually deploy agents in the next three to five years. It's where real adoption happens.
- Operations and supply chain are agentic-native domains. Structured decision-making with defined inputs and outputs, rule-checking, exception routing, cross-system synthesis. That's exactly what agents do well, and it's exactly what AP, procurement, and inventory work is.

## The Gap Being Closed
The goal isn't to become a senior engineer. The goal is to build, ship, and publicly narrate one ERP-shaped AI agent that a Wipfli partner, a West Monroe recruiter, or a mid-market CFO can watch in four minutes and immediately understand.

What "ERP-shaped" means in practice:

- The agent reasons over a real ERP data model (vendors, POs, goods receipts, invoices, GL accounts, inventory, approval workflows)
- It handles the failure modes that actually matter in audit and finance contexts (hallucinated dollar amounts, missing approvals, broken audit trails)
- The artifact lives in public where hiring partners and clients can find it

## Tool Stack
No enterprise licenses required. The whole stack is free or near-free.

- **Odoo** (open-source ERP, runs in Docker, has demo data pre-loaded, real API). This is the sandbox. Its core objects map cleanly to what SAP, NetSuite, and Dynamics all do. CFOs at mid-market companies will recognize the vocabulary.
- **Python** (learnable to working depth in a weekend)
- **Claude API** with function calling or MCP (agent orchestration)
- **GitHub** (public repo, clean README)
- **Loom** (four-minute walkthrough video)
- **LinkedIn + a personal blog** (the written narrative layer)

## Phase 1 Project: Three-Way Match Agent

### The Workflow
When a vendor sends an invoice, Accounts Payable has to match it against the original Purchase Order and the Goods Receipt before paying. Mid-market companies do this manually. It eats real hours, misses real errors, and creates real audit exposure.

### The Agent
Reads the three records (PO, GR, invoice), flags discrepancies (quantity mismatches, price variance, missing GR, duplicate invoices), and recommends an action (approve, route for review, block payment pending investigation).

### Why This One First

- Every AP manager and CFO in the country recognizes this process inside thirty seconds
- The tech is accessible
- The business value is concrete and dollar-denominated
- It ships in three weekends of build plus one weekend of write-up
- It scales into adjacent agents later (vendor onboarding, invoice coding, payment scheduling)

### Alternate First Projects (same structure, pick one)

- Vendor onboarding with sanctions screening
- Invoice coding with GL assignment
- Inventory anomaly detection with auto-reorder recommendations
- Expense policy enforcement

## Deliverables
Each artifact has three layers. Skip any of them and the work underperforms.

### Layer 1: The Repo (Technical Credibility)

- GitHub, public
- Clean README with install instructions someone can actually follow
- Docker Compose file that stands up Odoo + the agent in one command
- Code organized so a reviewer can read it in twenty minutes

### Layer 2: The Video (Visceral Credibility)

- Four to five minutes, Loom
- Narrated walkthrough: here's the workflow, here's the agent running on real data, here's where it fails and why
- Uploaded or linked from both the repo and LinkedIn

### Layer 3: The Written Post (Consulting Credibility)

- LinkedIn post (or blog post linked from LinkedIn)
- Three sections:
  1. Why this workflow matters for mid-market finance teams
  2. How the agent architecture handles the failure modes (audit trail, hallucination control, human-in-the-loop approvals)
  3. What a mid-market CFO should take away
- Written in a consulting voice, not an engineering voice. The audience is the person who might hire you, not the person who might code review you.

## 90-Day Roadmap

### Month 1: Build

- Stand up Odoo locally in Docker
- Get comfortable with the data model (vendors, POs, goods receipts, invoices, GL)
- Learn enough Python to call Odoo's API
- Build a working three-way match agent
- Push through the walls (schema confusion, agent hallucinations, fuzzy approval logic). The walls are the learning.

### Month 2: Ship

- Polish the repo, write the README
- Record the Loom walkthrough
- Write the LinkedIn / blog post
- Publish everything in one coordinated push
- Use this artifact as the thing you point to in every coffee, every recruiter conversation, every networking event for the rest of the year

### Month 3: Expand

- Second artifact, more ambitious
- Options: connect two workflows (procurement to AP), add a new vertical (inventory, expense), or go deeper on the first one with realistic failure handling and a proper audit trail
- By the time Wipfli starts in June 2026, two public artifacts are live. No other intern in the program will have done this.

## Accelerators

### Certification
Start a Microsoft Dynamics 365 Fundamentals (MB-910) cert or a NetSuite SuiteFoundation cert in parallel. Cheap, entry-level, signals commitment to an ERP stack. Pick whichever aligns with where Wipfli does the most implementation work. Confirm with the Wipfli recruiter.

### Real-World Pilot
Find one small business willing to let you pilot something for free. A Denver-area plumbing company, a restaurant group, a DU professor running a side consulting practice. Goal isn't revenue. Goal is to watch what breaks when an agent meets real-world data that isn't clean. Two weeks of a real pilot teaches more than two months of sandbox work.

### Reading Rhythm
One Oracle, SAP, or Microsoft case study per week. They publish tons on their industry blogs. Don't invent problems, copy the problems clients are already paying to solve.

### Community
Lurk in AI-in-ops communities. AI Exchange, relevant Discord servers, a few Substacks. Learn the vocabulary. Eventually post.

## First Move This Week

1. Install Docker if not already present
2. Spin up Odoo locally using the official Docker image
3. Load the demo dataset (pre-populated)
4. Poke around the procurement module until the PO, goods receipt, and invoice data models are clear

That's two hours of work. Once it's done, the mental state shifts from "I don't know how to get into this" to "I'm already in." Everything after that is reps.

## Success Criteria
By August 2026, the following exists in public:

- One polished, end-to-end three-way match agent running against Odoo
- A second, more ambitious artifact that builds on the first
- A consistent rhythm of LinkedIn posts that stake out a point of view on AI in mid-market operations
- An ERP stack certification (Dynamics or NetSuite)
- A Wipfli internship converting to a return offer, with a clear path toward consulting work on agent deployments specifically

## What Not To Do

- Don't try to build "the general agent for ERP." Too big, too vague, unbuildable.
- Don't over-engineer the first project. Ship at 85%, iterate in public.
- Don't write the repo README for engineers. Write it for the person who might hire you.
- Don't delay shipping because the artifact isn't perfect. Done beats perfect. Feedback from the public will improve version two faster than any amount of solo polishing.
- Don't forget the consulting voice in the write-up. The code is table stakes. The narrative is the differentiator.
