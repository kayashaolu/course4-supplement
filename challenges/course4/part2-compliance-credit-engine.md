# Challenge 4 Part 2: Technical Design Document - Compliance and Credit Engine

**Student Name**: [Your Name]
**Submission Date**: [Date]
**Challenge**: FlexFund Fintech Lending Platform - Part 2 Compliance and Credit Engine

---

## Context: what happened

Your Part 1 MVP launched. A year later, FlexFund is no longer launching, it is operating. Loan volume is up. A compliance officer joined the company and is asking pointed questions about the audit trail. The auditors are coming next quarter. The data science team is building an ML model and the CFO wants the credit engine to plug it in without an architectural rewrite. Operations has noticed that the payment processor has bad afternoons where two or three percent of disbursements fail and need to retry. The loan is no longer a one-time event. It has a life that runs on a billing clock, with monthly statements, late fees on delinquency, and lifecycle states (current, late, delinquent, default).

This document is your **evolution** of the Part 1 design, not a redesign. The Part 1 architecture stays intact. New blocks join it. The grader runs the full Part 1 rubric against your Part 2 submission and penalizes regressions.

## IMPORTANT: Technology-Agnostic Design Required

Use building block names, not technologies. See the Part 1 template for the full list. Named techniques and disciplines are **patterns**, not products. Name the pattern; do not name a vendor.

## Flow notation: how to write flows

Every flow in this document uses building-block notation. Here is the format, illustrated with a system this course does not cover - a city library's book-reservation system:

```
Reserve a book: User → Reservation Service → Relational Database (availability check) → Queue → Notification Worker → External Service (SMS)
Browse the catalog: User → Catalog Service + Key-Value Store → Relational Database (on cache miss)
```

Your flows should look like this in notation - the architecture is yours to design.

---

## Part 1 Architecture Recap

[Briefly summarize your Part 1 architecture in 2-3 sentences. Name the major components and how they connect. This is the foundation Part 2 stands on.]

---

## Requirement 1: Immutable Audit Log

*Every decision, every external call, every state change is logged to an append-only audit trail. The application cannot edit or delete the log within the retention window. Stretch goal: make tampering mathematically detectable.*

### User Flow Design

**Your immutable audit flows:**
[Write 3-5 specific flows showing how a business write produces its audit entry, how audit events reach any downstream consumers, and how retention is enforced at the end of the window.]

### Building Blocks Added

- **[Block or entity 1]**: [What it does in this requirement and why this block]
- **[Block or entity 2]**: [Same]
- **[Block or entity 3]**: [Same]

### Architecture Decisions & Trade-offs

- **[Decision 1]**: [Name the mechanism that makes the audit log append-only, at a level the application cannot bypass.]
- **[Decision 2]**: [How do the business write and the audit write stay in lockstep? Name the pattern and state what goes wrong without it.]
- **[Decision 3]**: [If you took the tamper-evidence stretch goal: what mechanism makes tampering detectable, and what does it protect against that access control does not?]

### Technical Implementation Details

**Access discipline**: [Who (which component, with which privileges) can write, read, and delete audit rows? State the boundaries explicitly.]

**Write coupling**: [Describe exactly how a business record and its audit entry commit together or recover when one fails.]

**Retention window**: [How long are audit rows retained, what enforces the boundary, and what regulatory constraint drives the window?]

---

## Requirement 2: Credit Engine + Rule Service

*Replace the inline scoring from Part 1 with a credit engine that applies versioned, configurable rules and can call an ML External Service for probabilistic inputs. The engine must be deterministic: the same inputs plus the same versions produce the same output. Past decisions must be reproducible from the audit log.*

### User Flow Design

**Your credit engine flows:**
[Write 3-5 specific flows showing how a decision request moves through the engine, how rule-based and ML-based signals combine, what gets recorded per decision, and how an auditor reproduces a past decision.]

### Building Blocks Added

- **[Block or entity 1]**: [What it does in this requirement and why this block]
- **[Block or entity 2]**: [Same]
- **[Block or entity 3]**: [Same]

### Architecture Decisions & Trade-offs

- **[Decision 1]**: [How did you draw the component boundaries around scoring, and what future change does that boundary make cheap?]
- **[Decision 2]**: [How is decision logic versioned so that replay is deterministic? Defend the shape.]
- **[Decision 3]**: [What exactly must the audit log record per decision to make "reproducible two years later" provable?]

### Technical Implementation Details

**Versioning shape**: [Name the concrete versioning scheme for everything that influences a decision.]

**Replay mechanism**: [How does an auditor replay a past decision, and what is the guarantee on equality?]

**Composition rule**: [How does the engine combine rule-based signals with probabilistic signals? Name the rule.]

---

## Requirement 3: Payment Retry Pipeline

*A failed disbursement or repayment retries with exponential backoff. After N attempts, it moves to a dead-letter destination for human review. Retries must stay safe: a retried payment must never disburse twice, no matter how many attempts it takes.*

### User Flow Design

**Your retry pipeline flows:**
[Write 3-5 specific flows showing a first-attempt failure, how the retry gets scheduled with backoff, what a retry call looks like, and what happens after the final attempt.]

### Building Blocks Added

- **[Block 1]**: [What it does in this requirement and why this block]
- **[Block 2]**: [Same]
- **[Block 3]**: [Same]

### Architecture Decisions & Trade-offs

- **[Decision 1]**: [Name your backoff schedule and defend its shape.]
- **[Decision 2]**: [What keeps a retried payment safe across attempts? State the invariant precisely and the failure mode it prevents.]
- **[Decision 3]**: [Walk through how the retry pipeline honors the duplicate-protection edge cases from Lesson 1 — including a retry that fires long after the first attempt, and a crash between deciding to pay and the processor call.]

### Technical Implementation Details

**Backoff schedule**: [Commit to a concrete schedule. Name the boundary between "transient, will retry" and "stuck, needs a human".]

**Cross-attempt state**: [Where does a retry read the state it needs from, and why there rather than in-memory?]

**Human-review destination**: [What happens when a payment exhausts its retries? Who sees it, and is the handoff itself recorded?]

---

## Requirement 4: Time-Based Loan Lifecycle

*Statement generation runs on a monthly clock. Delinquency thresholds trigger late fees. The loan moves through lifecycle states (current, late, delinquent, default) on a schedule. Signed loan agreements and generated statements are preserved as files.*

### User Flow Design

**Your time-driven lifecycle flows:**
[Write 3-5 specific flows for the monthly statement run, the delinquency check, and lifecycle-state transitions. Be explicit about what fires each one and on what cadence.]

### Building Blocks Added

- **[Block or entity 1]**: [What it does in this requirement and why]
- **[Block or entity 2]**: [Same]
- **[Block or entity 3]**: [Same]

### Architecture Decisions & Trade-offs

- **[Decision 1]**: [What triggers the scheduled work in your design, named in building-block-framework terms, and why?]
- **[Decision 2]**: [When does a delinquency state transition happen relative to the trigger firing? State the rule.]
- **[Decision 3]**: [A statement run can be interrupted or re-run. How does your design avoid duplicate statements or duplicate notifications for the same loan-period?]

### Technical Implementation Details

**Cadence**: [Name the cadence for each scheduled job in your design.]

**Statement artifacts**: [What gets generated, where does it live, and how is it found again per loan and period?]

**Lifecycle state machine**: [Name the states and the transitions. State the rule for late-fee application and how transitions are recorded.]

---

## Requirement 5: Compliance Trade-offs

*The design explicitly addresses two of the three tensions compliance introduces: speed of UX versus audit-log durability, automation versus human review, and fraud detection latency versus accuracy. Name two trade-offs you made, what you gave up, and what you gained.*

### Trade-off 1: [Name the trade-off]

**The tension**: [State the tension in one sentence.]

**The choice you made**: [State your choice.]

**What you gave up**: [The cost in concrete terms.]

**What you gained**: [The benefit in concrete terms.]

**Where in the design this lives**: [Name the seam.]

### Trade-off 2: [Name the trade-off]

**The tension**: [State the tension in one sentence.]

**The choice you made**: [State your choice.]

**What you gave up**: [The cost in concrete terms.]

**What you gained**: [The benefit in concrete terms.]

**Where in the design this lives**: [Name the seam.]

---

## Foundation Preserved

Walk through your Part 1 paths and confirm they are intact. The grader checks for regressions and penalizes them twice.

- **[Part 1 path 1]**: [Still in place? What, if anything, changed?]
- **[Part 1 path 2]**: [Same]
- **[Part 1 path 3]**: [Same]
- **[Part 1 path 4]**: [Same]

---

## Cross-Cutting Trade-offs

A strong Part 2 names where the new requirements collide with the Part 1 design. Identify at least three tensions and state how your architecture resolves each:

**[Tension 1]**: [What pulls in each direction, where you landed, and why]

**[Tension 2]**: [Same]

**[Tension 3]**: [Same]

---

## Failure Mode Analysis

Name what still breaks and how the system degrades:

- **[Scenario 1]**: [What breaks and how does the architecture handle it?]
- **[Scenario 2]**: [Same]
- **[Scenario 3]**: [Same]
- **[Scenario 4]**: [Same]

---

## Trade-offs Explicitly Accepted

- **[Trade-off 1]**: [What you gave up to add these capabilities]
- **[Trade-off 2]**: [What you gave up to add these capabilities]
- **[Trade-off 3]**: [What you gave up to add these capabilities]

---

## What This Evolution Intentionally Does NOT Address

[Anything you are deferring to Part 3. Be explicit. The grader rewards designs that know their boundaries.]

---

## Submission

Save this document as markdown and paste the full content into the **Challenge Part 2** submission form at [systemthinkinglab.ai](https://systemthinkinglab.ai/protected/course4/challenge2.html). Part 1 must be graded before Part 2 can be submitted.
