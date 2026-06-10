# Challenge 4 Part 1: Technical Design Document - FlexFund MVP

**Student Name**: [Your Name]
**Submission Date**: [Date]
**Challenge**: FlexFund Fintech Lending Platform - Part 1 MVP

---

## IMPORTANT: Technology-Agnostic Design Required

This technical design document must focus on **building blocks and architectural patterns**, not specific technologies.

**Use:**
- Building block names: Service, Worker, Queue, Key-Value Store, File Store, Relational Database, Vector Database
- External entities: User, External Service, Time
- Technology-agnostic terms that describe patterns (e.g., cache, append-only, async processing, retry with backoff)

**Do NOT use:**
- Specific vendor names for credit bureaus, payment processors, banks, KYC providers, or notification gateways. Use generic terms: "credit bureau External Service", "payment processor External Service", "identity verification External Service".
- Cloud vendor names: AWS, Google Cloud, Azure, or any branded product name.
- Programming languages or frameworks: Node.js, Express, Django, Rails, Postgres as a brand, MySQL, DynamoDB, Kafka.

The grader will look for pattern recognition and clear reasoning, not technology brand recall. Course 4 is about correctness under failure. The blocks are the same. The discipline is what changes.

## Recommended approach

1. **Draw your architecture diagram** using the 7 building blocks + 3 external entities. Use [this Google Drawing template](https://docs.google.com/drawings/d/1hbx9r8NCBNjMDZv9tAXzfvLR3-XPsOgHm9zrX0h_cO8/edit?usp=sharing) to get started.
2. **Use your diagram as reference** while writing your flows and technical explanations.
3. **Ensure consistency** between what you draw and what you write. A diagram that contradicts the prose loses points twice.

## Flow notation: how to write flows

Every flow in this document uses building-block notation. Here is the format, illustrated with a system this course does not cover - a city library's book-reservation system:

```
Reserve a book: User → Reservation Service → Relational Database (availability check) → Queue → Notification Worker → External Service (SMS)
Browse the catalog: User → Catalog Service + Key-Value Store → Relational Database (on cache miss)
```

- Use EXACT building block names
- Use `+` for combinations (e.g., Queue + Worker)
- Start each flow with the external entity that triggers it
- Annotate a step's purpose in parentheses when it is not obvious

Your flows should look like this in notation - the architecture is yours to design.

---

## Scenario

FlexFund is a consumer lending startup launching its MVP. Customers apply for a small loan from their phone. The platform pulls a credit report, decides to approve or decline, disburses funds to the borrower's bank, and tracks repayments on a ledger. You are the lead architect. The compliance officer is two weeks behind the engineering team and will read every audit-log decision you make. A double disbursement is not a UX bug, it is a regulatory event. A duplicate credit pull costs the company money and frustrates the applicant. Every decision must be auditable, with the inputs that produced it.

You are launching in one state with a single loan product. A few hundred applications per day. The Part 1 design must survive Part 2 (compliance expansion) and Part 3 (multi-state risk and reporting) without a rewrite.

---

## Architecture Overview

**High-Level Description**:
[Provide a 2-3 sentence overview of your MVP architecture.]

**Core Building Blocks Used** (check all that apply):
- [ ] Service (Blue Rectangle)
- [ ] Worker (Blue Trapezoid)
- [ ] Key-Value Store (Pink Diamond)
- [ ] File Store (Pink Pentagon)
- [ ] Queue (Pink Stacked Rectangles)
- [ ] Relational Database (Pink Cylinder)
- [ ] Vector Database (Pink Cube)
- [ ] User (Green Smiley)
- [ ] External Service (Green Cloud)
- [ ] Time (Green Hourglass)

Note: check only blocks that have a real job in your design. The grader rewards block selection that matches scope; an unused block counts against you.

---

## Requirement 1: Loan Application + Identity Verification

*A borrower submits an application capturing applicant details, identity documents, and consent. The documents and the structured application data must both be stored, linked, and retrievable for audit.*

### User Flow Design

**Your application and identity flows:**
[Write 3-5 specific flows showing how the structured application data and the identity documents get captured and stored, and how the two are linked so the audit log can later cite "the document that produced this decision".]

### Architecture Decisions & Trade-offs

**Key architectural decisions:**
- **[Decision 1]**: [Where do identity documents live, where does structured application data live, and why?]
- **[Decision 2]**: [What guarantees does the application record need, and which block provides them?]
- **[Decision 3]**: [How is identity verification handled, and why that way?]

### Technical Implementation Details

**Application record shape**: [What fields matter for an audit-defensible application record? Which are immutable?]

**Document storage contract**: [How is a stored document tied back to the application it belongs to?]

**Consent capture**: [Where does the consent record live, and what makes it defensible later?]

---

## Requirement 2: Credit Decision via External Service

*The platform pulls a credit report from a credit bureau. The bureau charges per pull and the result must be deterministic for the same application. The credit pull must not block the user's request thread. The network can drop on the response, so a retry must never trigger a duplicate pull.*

### User Flow Design

**Your credit decision flows:**
[Write 3-5 specific flows showing how the credit pull happens off the user's request thread, how a retry stays safe, how the result is persisted, and how the decision is made.]

### Architecture Decisions & Trade-offs

**Key architectural decisions:**
- **[Decision 1]**: [How does your design keep the credit pull off the user's request thread, and why is that worth the added complexity?]
- **[Decision 2]**: [How does your design guarantee that a retry never produces a duplicate (billed) pull? Be concrete about the mechanism.]
- **[Decision 3]**: [What happens when the bureau responds but the network drops before the response reaches the platform? Who retries, and how does the design stay correct?]

### Technical Implementation Details

**Duplicate-pull protection**: [Name the concrete mechanism and its exact shape. "We prevent duplicates" without the mechanism is not enough.]

**Failure handling**: [How does the credit-pull path handle a bureau timeout? Where is it recorded that an attempt was made before the response arrived?]

**Persistence of bureau response**: [What does an auditor need to reconstruct the decision two years from now, and where does your design keep it?]

---

## Requirement 3: Approval Persistence + Audit Log

*Every decision (approve, decline, refer for manual review) is persisted with an audit entry. The audit entry captures the inputs that produced the decision and the output. The audit record cannot be edited by the application after the fact.*

### User Flow Design

**Your approval persistence and audit flows:**
[Write 3-5 specific flows showing the decision write, the audit write, and the relationship between them.]

### Architecture Decisions & Trade-offs

**Key architectural decisions:**
- **[Decision 1]**: [Where does the audit log live relative to the business data, and why is that boundary defensible?]
- **[Decision 2]**: [What mechanism prevents the application from editing the audit log after the fact?]
- **[Decision 3]**: [What is the relationship between the decision write and the audit write? What goes wrong in the failure case your design prevents?]

### Technical Implementation Details

**Audit record shape**: [What does an audit record carry so that the decision is reconstructable from it?]

**Tamper protection**: [Name the concrete mechanism that makes the log trustworthy.]

**Write coupling**: [Describe exactly how a decision and its audit entry stay in lockstep, including what happens if one of the two writes fails.]

---

## Requirement 4: Disbursement Safety

*The platform calls a payment processor to send funds to the borrower's bank. Disbursement must be safe to retry: a retry must never produce a double disbursement. A duplicate is a regulatory event, not a UX bug.*

### User Flow Design

**Your disbursement flows:**
[Write 3-5 specific flows showing how a disbursement is initiated, how the processor is called, what a retry looks like, and what happens on a network timeout.]

### Architecture Decisions & Trade-offs

**Key architectural decisions:**
- **[Decision 1]**: [Name the concrete mechanism that makes a retry safe, and the exact shape it takes in your design.]
- **[Decision 2]**: [Where does the disbursement call run relative to the user's request thread, and why? What is the worst case of the alternative?]
- **[Decision 3]**: [What does your design do when the processor returns an error after the funds have already moved? How does the audit log protect against double-counting?]

### Technical Implementation Details

**Retry-safety mechanism**: [Commit to the concrete shape. Walk through the edge cases Lesson 1 taught for this mechanism and state how your design handles each one — including what happens when a retry fires much later, and when the same operation is submitted with different details.]

**Crash safety**: [What happens if the component making the processor call crashes mid-call? Walk through how your design recovers without losing or duplicating the disbursement.]

**Retry policy**: [What does the retry behavior look like on processor errors? What is the cap, and what happens after it?]

---

## Requirement 5: Loan Ledger Integrity

*Principal, accrued interest, and the payment schedule live in the system of record with transactional guarantees. Every state change is correct under concurrency and produces an audit entry. The ledger has to exist and be defensible from day one.*

### User Flow Design

**Your ledger flows:**
[Write 3-5 specific flows for ledger initialization, ledger reads, and ledger writes. Be explicit about how ledger writes relate to their audit entries.]

### Architecture Decisions & Trade-offs

**Key architectural decisions:**
- **[Decision 1]**: [Which block is the ledger's system of record, and what property of that block does the ledger depend on?]
- **[Decision 2]**: [What level of correctness-under-concurrency does the ledger commit to, and what did that choice cost?]
- **[Decision 3]**: [How do ledger changes and their audit entries stay consistent with each other? What goes wrong if they do not?]

### Technical Implementation Details

**Ledger record shape**: [What fields matter on a ledger record?]

**Concurrency commitment**: [Name the concrete guarantee. State the trade-off you accepted and defend it for a lending ledger.]

**Audit linkage**: [What does the audit entry for a ledger change capture? Confirm your design records enough to reconstruct any balance.]

---

## Overall Architecture Analysis

### Key design decisions (whole-system level)

1. **[Decision 1]**: [Rationale]
2. **[Decision 2]**: [Rationale]
3. **[Decision 3]**: [Rationale]

### Building block combinations used

- **[Pattern 1]**: [Which building blocks combined, where, and why]
- **[Pattern 2]**: [Which building blocks combined, where, and why]
- **[Pattern 3]**: [Which building blocks combined, where, and why]

### Trade-offs explicitly accepted

- **[Trade-off 1]**: [What you gave up and what you gained]
- **[Trade-off 2]**: [What you gave up and what you gained]
- **[Trade-off 3]**: [What you gave up and what you gained]

### What this MVP intentionally does NOT address

[Anything you are deferring to Part 2 or Part 3. Be explicit. The grader rewards designs that know their boundaries.]

---

## Submission

Save this document as markdown and paste the full content into the **Challenge Part 1** submission form at [systemthinkinglab.ai](https://systemthinkinglab.ai/protected/course4/challenge1.html). You will receive AI-graded feedback within 24 hours.
