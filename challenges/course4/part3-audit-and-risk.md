# Challenge 4 Part 3: Technical Design Document - Audit and Risk

**Student Name**: [Your Name]
**Submission Date**: [Date]
**Challenge**: FlexFund Fintech Lending Platform - Part 3 Audit and Risk

---

## Context: the final evolution

FlexFund has been operating for several years. The regulator has approved the company to operate in multiple states. A risk team exists. A collections operation exists. Disputes happen weekly, sometimes daily, and a small number of them escalate to regulator involvement. The product team has one more push. They want the platform to be a fully regulated operation: monthly regulatory submissions, portfolio-level anomaly detection, a multi-party dispute workflow with explicit compensation, defensible risk reasoning on every denial, and the thirty-day Fair Credit Reporting Act and Equal Credit Opportunity Act clock on adverse action notices.

This is the capstone of the four-course series. By the end of Part 3, every building block you use should have a clear job. The Part 1 and Part 2 designs survive intact. The grader runs the full rubric for all three parts.

## IMPORTANT: Classification Matters Here

Part of the grade is classifying third-party capabilities and named techniques into the correct building blocks, external entities, and patterns. Apply the classification rules from the lessons carefully - a capability described with the wrong block, or a pattern treated as a building block, costs points.

Use building block names. No vendor names. See the Part 1 template for the full discipline.

## Flow notation: how to write flows

Every flow in this document uses building-block notation. Here is the format, illustrated with a system this course does not cover - a city library's book-reservation system:

```
Reserve a book: User → Reservation Service → Relational Database (availability check) → Queue → Notification Worker → External Service (SMS)
Browse the catalog: User → Catalog Service + Key-Value Store → Relational Database (on cache miss)
```

Your flows should look like this in notation - the architecture is yours to design.

---

## Part 1 and Part 2 Architecture Recap

[Briefly summarize the architecture after Part 2 (2-3 sentences). Name the major components and how they connect. This is the foundation that survives.]

---

## Requirement 1: Regulatory Reporting Pipeline

*Every month (and on whatever cadence the regulator requires) the platform aggregates the loan portfolio (origination volumes, repayment status, demographic breakdowns, default rates) and submits a report to a regulator's External Service. The submission is idempotent. Every submission and every retry lands in the audit log. The report file is preserved for historical access.*

### User Flow Design

**Your regulatory reporting flows:**
[Write 3-5 specific flows showing what triggers report assembly, where the report file lands, how the submission to the regulator stays safe to retry, and how the lifecycle of a report is audit-logged.]

### Building Blocks Added

- **[Block or entity 1]**: [What it does in this requirement and why]
- **[Block or entity 2]**: [Same]
- **[Block or entity 3]**: [Same]

### Architecture Decisions & Trade-offs

- **[Decision 1]**: [How does your design guarantee a duplicate submission never reaches the regulator? Name the concrete mechanism and its shape.]
- **[Decision 2]**: [What order do report assembly, file preservation, and submission happen in, and what failure mode does that ordering prevent?]
- **[Decision 3]**: [What does the system do if the regulator acknowledges asynchronously, hours later?]

### Technical Implementation Details

**Submission safety**: [Commit to the concrete mechanism that makes submissions safe to retry.]

**Report lifecycle events**: [What audit events does a report produce across its lifecycle, and when?]

**File retention**: [How long are report files kept, and what enforces the boundary?]

**Replay**: [If the regulator requests a historical report, how does the system reproduce it deterministically?]

---

## Requirement 2: Anomaly Detection

*The risk team wants suspicious loans flagged for review. Two signals combine: an ML External Service scores loans for default probability, and a Vector Database stores embeddings of past defaulted loans for similarity search. A loan whose pattern matches several past defaults gets flagged. Flagged loans surface for the risk team to review. The flag itself is audit-logged.*

### User Flow Design

**Your anomaly detection flows:**
[Write 3-5 specific flows showing what triggers a scan, how the two signals get computed and combined, and how a flagged loan reaches the risk team.]

### Building Blocks Added

- **[Block or entity 1]**: [What it does in this requirement and why]
- **[Block or entity 2]**: [Same]
- **[Block or entity 3]**: [Same]

### Architecture Decisions & Trade-offs

- **[Decision 1]**: [Why does anomaly detection combine the two signals rather than rely on one? State what each catches that the other misses.]
- **[Decision 2]**: [How do past defaults become searchable by similarity? When does that happen, and what does the pipeline look like?]
- **[Decision 3]**: [If one of the two signals is unavailable, what does anomaly detection do? Defend the choice.]

### Technical Implementation Details

**Signal composition**: [How are the two signals combined into a flag decision? State the rule.]

**Scan cadence**: [How often does anomaly detection run, and what does that cadence cost?]

**Audit on flag**: [What does the audit event for a flag capture so the risk team can reconstruct why the loan was flagged?]

---

## Requirement 3: Dispute Workflow

*A customer raises a dispute. The dispute can involve up to four parties: customer, lender, collections, and regulator. The workflow is a state machine. Every state transition is tracked. Every piece of evidence is preserved.*

### User Flow Design

**Your dispute workflow flows:**
[Write 3-5 specific flows for opening a dispute, attaching evidence, transitioning state, notifying the parties, and reading the current state.]

### Building Blocks Added

- **[Block or entity 1]**: [What it does in this requirement and why]
- **[Block or entity 2]**: [Same]
- **[Block or entity 3]**: [Same]

### Architecture Decisions & Trade-offs

- **[Decision 1]**: [Where does dispute state live as the system of record, and why there? If anything else holds dispute state, what is its role and its limit?]
- **[Decision 2]**: [How does the design preserve every piece of evidence across the four parties, in a way an auditor can trust?]
- **[Decision 3]**: [What correctness-under-concurrency guarantee does the dispute state machine need, and what did it cost?]

### Technical Implementation Details

**State machine states**: [Name the states and transitions your workflow supports.]

**Transition record**: [What does a transition record capture?]

**Evidence integrity**: [How can an auditor prove an evidence file was not swapped after the fact?]

**Notification safety**: [Parties get notified on transitions. How does a retried notification avoid duplicates?]

---

## Requirement 4: Multi-Party Saga

*The dispute workflow spans parties the platform does not control, so every action that can be reversed must have an explicit compensation path. If the dispute resolves in the customer's favor and fees must be waived, the compensation is executed, made safe to retry, and audit-logged like every other action.*

### User Flow Design

**Your saga flows:**
[Write 3-5 specific flows for a forward action (fee charge, lien placement, collections handoff) and its compensation (refund, lien release, collections recall). Show how each compensation is recorded and linked to the original.]

### Architecture Decisions & Trade-offs

- **[Decision 1]**: [Multiple coordination patterns exist for multi-step work that spans external parties. Which did you choose, and what constraint of this problem rules out the main alternative?]
- **[Decision 2]**: [Walk the explicit compensation path for a dispute resolved in the customer's favor: which components act, how the action stays safe to retry, and what lands in the audit log.]
- **[Decision 3]**: [What happens if a compensation itself fails? State the rule.]

### Technical Implementation Details

**Forward action record**: [What does the record of a reversible action capture?]

**Compensation record**: [What does a compensation capture, and how is it linked to the action it reverses?]

**Coordination state**: [Where does the workflow keep track of which actions are done and which still need compensation?]

**Compensation safety**: [How does a retried compensation avoid double-reversing?]

---

## Requirement 5: Risk Reasoning

*The design names when to deny a loan, when to escalate to manual review, and how the denial is itself audit-logged. The decision is reproducible from the audit log. The risk team can investigate any denial months later and reconstruct what the system saw and what rule fired. Escalation to manual review is tracked explicitly, not as a side effect.*

### User Flow Design

**Your risk reasoning flows:**
[Write 3-5 specific flows for a denial, a manual-review escalation, and a months-later audit reconstruction. State explicitly what is recorded so the reconstruction is deterministic.]

### Architecture Decisions & Trade-offs

- **[Decision 1]**: [What does every denial record so it is reproducible months later? Name the fields and defend the list.]
- **[Decision 2]**: [How is escalation to manual review represented in your design, and what goes wrong if it is merely a side effect?]
- **[Decision 3]**: [The audit trail of denials is a regulator-readable artifact. State the design discipline that makes every denial defensible.]

### Technical Implementation Details

**Denial record shape**: [Name every field your denial audit record carries.]

**Manual review representation**: [How do the transition into manual review and the transition out get recorded?]

**Reconstruction guarantee**: [How does the system prove that "the same denial would have been made"?]

---

## Requirement 6: Adverse Action Notices

*When the platform denies a loan application, US federal law (the Fair Credit Reporting Act and the Equal Credit Opportunity Act) requires sending a written adverse action notice to the applicant within thirty days, stating the specific principal reason for the denial and the credit-bureau information the decision relied on. The thirty-day clock must not slip even if components crash mid-batch, and the notice must be preserved.*

### User Flow Design

**Your adverse action notice flows:**
[Write 3-5 specific flows showing how denials needing notices get found, how the notice content gets assembled, how the notice is delivered, and how the system knows delivery actually happened.]

### Building Blocks Added

- **[Block or entity 1]**: [What it does in this requirement and why]
- **[Block or entity 2]**: [Same]
- **[Block or entity 3]**: [Same]

### Architecture Decisions & Trade-offs

- **[Decision 1]**: [How does your design guarantee the thirty-day clock cannot slip if the notice pipeline crashes mid-batch? State the rule.]
- **[Decision 2]**: [How does a retried delivery avoid sending the applicant two notices? Be concrete about the mechanism.]
- **[Decision 3]**: [What delivery states does your design track, and what failure mode does distinguishing them prevent?]

### Technical Implementation Details

**Source of the notice content**: [Where does the "specific principal reason" come from, and what constrains what the notice can say?]

**Notice preservation**: [What is preserved, where, and how is it found again per application?]

**Delivery state machine**: [Name the per-notice states and transitions.]

**Operational margin**: [What cadence and margins keep the pipeline comfortably inside the thirty-day window?]

---

## Cross-Cutting Trade-offs

A strong Part 3 names the hard trade-offs explicitly. Identify at least three tensions that running a regulated, multi-party operation creates for the architecture, and state how your design lands on each:

**[Tension 1]**: [What pulls in each direction, the choice you made, and the mechanism that implements it]

**[Tension 2]**: [Same]

**[Tension 3]**: [Same]

---

## Graceful Degradation

Compliance and risk pipelines fail. The regulator endpoint goes down. Providers rate-limit you. FlexFund cannot lose money or violate a regulatory clock when any of these fail.

For each capability, define the fallback:

| Capability | Primary path | Fallback when an External Service is unavailable |
|---|---|---|
| Regulator submission | [Your primary path] | [Your fallback] |
| Anomaly detection | [Your primary path] | [Your fallback] |
| Credit bureau pull | [Your primary path] | [Your fallback] |
| Disbursement | [Your primary path] | [Your fallback] |
| Adverse action notice delivery | [Your primary path] | [Your fallback] |

**Architectural principle**: [State explicitly what your design guarantees about money movement and regulatory clocks when external dependencies fail.]

---

## Foundation Preserved

Walk through your Parts 1 and 2 paths and confirm they survive:

- **[Part 1/2 path 1]**: [Still in place? What, if anything, changed?]
- **[Part 1/2 path 2]**: [Same]
- **[Part 1/2 path 3]**: [Same]
- **[Part 1/2 path 4]**: [Same]

---

## Complete End-to-End Architecture

Provide a complete architecture diagram (or detailed text description) showing:

1. All Part 1 components (still present)
2. All Part 2 additions (still present)
3. All Part 3 additions (new)
4. The connections between them

[Include diagram or detailed text walkthrough]

---

## Trade-offs Explicitly Accepted

- **[Trade-off 1]**: [What you gave up to add regulatory reporting, anomaly detection, the dispute workflow, and adverse action notices]
- **[Trade-off 2]**: [What you gave up]
- **[Trade-off 3]**: [What you gave up]

---

## What This Architecture Intentionally Does NOT Address

[Be honest about what is out of scope. The grader rewards designs that know their boundaries.]

---

## What You Would Have Done Differently in Part 1

[The capstone reflection. With Part 3 now visible, what would you have built into Part 1 from day one? State two or three concrete changes and the cost they would have saved.]

---

## Submission

Save this document as markdown and paste the full content into the **Challenge Part 3** submission form at [systemthinkinglab.ai](https://systemthinkinglab.ai/protected/course4/challenge3.html). Parts 1 and 2 must be graded before Part 3 can be submitted. This is the capstone of Course 4 and of the four-course series. Make it count.
