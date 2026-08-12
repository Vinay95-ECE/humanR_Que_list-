# Module 05: Situational & Ethical Scenarios

> [README Index](file:///c:/Users/Vinay%20Kumar/Desktop/HR%20Questions/README.md)

---

## 📌 The Decision-Making Framework

When answering hypothetical situational or ethical questions in top MNC interviews, use the 5-step decision framework:

```
1. ASSESS IMPACT  ──>  2. COMMUNICATE EARLY  ──>  3. PRIORITIZE  ──>  4. TAKE ACTION  ──>  5. REFLECT & PREVENT
```

---

## 15 Critical Situational Scenarios & Exemplary Answers

### Scenario 1: Non-Contributing Teammate
**HR Question**: *"Your teammate is not contributing their share of work to a critical module. What do you do?"*

**Answer**:
"I would address this through direct empathy first, escalation second:
1. **Private Conversation**: I would talk to the teammate privately to check if they are facing technical blockers, personal issues, or unclear requirements.
2. **Technical Support**: If they are stuck technically, I’d offer to pair-program for an hour to clarify API contracts or environment setup.
3. **Clear Task Division**: Ensure tasks are explicitly documented on a board (like Jira/Trello) with clear ownership and deadlines.
4. **Professional Escalation**: If non-contribution persists without valid reason and threatens project delivery, I would inform the engineering lead or manager with objective facts—focusing on project risk rather than personal accusation."

---

### Scenario 2: Impossible Deadline
**HR Question**: *"Your manager gives you a feature deadline that you know is technically impossible to achieve in time. How do you respond?"*

**Answer**:
"I wouldn't make false promises nor flatly refuse:
1. **Data-Backed Assessment**: I would break down the feature into concrete sub-tasks (e.g., DB schema design, API endpoints, integration testing, edge cases) and estimate hours based on complexity.
2. **Early Communication**: Present the estimation to the manager immediately, demonstrating *why* it exceeds the timeframe.
3. **Propose Solutions**: Offer actionable trade-offs:
   - **Option A (Scope Reduction)**: Deliver a MVP (Minimum Viable Product) with core functionality on the deadline, deferring secondary features to sprint 2.
   - **Option B (Resource Allocation)**: Add another engineer to parallelize independent tasks.
   - **Option C (Timeline Adjustment)**: Shift the release date with clear milestones."

---

### Scenario 3: Disagreeing with Manager's Technical Approach
**HR Question**: *"What would you do if your manager insists on an architectural approach that you know is suboptimal or buggy?"*

**Answer**:
"I believe in **Disagree and Commit** (Amazon Leadership Principle):
1. **Private Discussion**: I would prepare a brief comparative analysis highlighting trade-offs (latency, scalability, maintenance cost, bug risk) of both approaches.
2. **Data & Benchmarks**: If possible, create a small benchmark or proof-of-concept proving the bottleneck.
3. **Respect Hierarchy**: If the manager acknowledges the trade-offs but still chooses their approach due to business constraints I might not be fully aware of, I will fully support and execute their decision with 100% effort.
4. **Document Risks**: Ensure risk factors are logged cleanly for future maintenance."

---

### Scenario 4: Production Bug vs Release Deadline
**HR Question**: *"You discover a bug in your code 2 hours before a major production release. What do you do?"*

**Answer**:
"1. **Severity Assessment**:
   - **Critical (P0/P1)**: Security flaw, data loss risk, authentication failure, or payment crash. **Action**: Immediately flag to the release lead and halt the release until fixed.
   - **Non-Critical (P3/P4)**: UI alignment glitch or minor edge case in non-core flow. **Action**: Document the bug, create a hotfix ticket for the next patch, and proceed with release if risk is acceptable.
2. **Transparent Escalation**: Never silently hide a bug to meet a deadline. Business risk overrides deadline compliance."

---

### Scenario 5: Discovering a Security Vulnerability
**HR Question**: *"While inspecting old code, you find an unauthenticated API endpoint exposing user data. What do you do?"*

**Answer**:
"1. **Immediate Containment**: Assess if the vulnerability is actively exposed in production.
2. **Escalate Privately**: Notify the security team and technical lead immediately via private channels (never broadcast in public slack channels).
3. **Prepare Patch**: Draft a patch adding authentication middleware (`jwtVerify`) and schema validation.
4. **Verification & Audit**: Test the patch, push to production via emergency release, and audit logs to check if the endpoint was exploited."

---

### Scenario 6: Personal Conflict Between Two Teammates
**HR Question**: *"Two engineers on your team are arguing heatedly about code style and blocking team progress. How do you handle it?"*

**Answer**:
"1. **Reframing to Objectivity**: Pivot the discussion from personal preferences to team standards.
2. **Automate Standards**: Suggest adopting automated linters and code formatters (e.g., Prettier, ESLint, Clang-Format) so style decisions are enforced by tools rather than personal debate.
3. **Decisive Consensus**: If it's an architectural debate, establish evaluation criteria (performance, readability, maintainability) and take a team vote."

---

### Scenario 7: Unnoticed Mistake
**HR Question**: *"You pushed a change to production that caused a minor data anomaly. Nobody noticed it. What do you do?"*

**Answer**:
"I would report it immediately. Integrity is non-negotiable:
1. **Self-Report**: Inform the tech lead with a clear description of what happened, affected records, and root cause.
2. **Remediation Script**: Write a data cleanup script to fix the corrupted records.
3. **Preventive Action**: Add a unit test or database constraint to ensure the anomaly can never reoccur."

---

### Scenario 8: Assigned Unwanted Tech Stack
**HR Question**: *"What if you are assigned to work on a legacy technology stack (like Java 8 or Perl) that you don't like?"*

**Answer**:
"I view engineering through the lens of problem solving, not technology fandom.
1. **Focus on Business Logic**: Real-world enterprise value lives in legacy systems processing millions of transactions daily.
2. **Master the System**: Understand the domain logic, refactor unmaintainable modules, and improve test coverage.
3. **Modernization Opportunity**: Earn trust first, then propose incremental migration strategies to modern frameworks."

---

### Scenario 9: Your Approach is Rejected
**HR Question**: *"You spent 3 days designing a solution, but your team completely rejects it during review. How do you feel and react?"*

**Answer**:
"I separate my personal ego from my code:
1. **Seek Understanding**: Ask detailed questions to understand why it was rejected—was it operational complexity, team familiarity, or edge-case handling?
2. **Extract Lessons**: If my assumptions were wrong, I update my mental model for future designs.
3. **Align with Team**: Adopt the selected approach enthusiastically and contribute to its implementation."

---

### Scenario 10: Last-Minute Requirement Change
**HR Question**: *"Product team changes requirements 2 days before sprint end. How do you react?"*

**Answer**:
"1. **Impact Analysis**: Estimate the technical effort required for the new changes and identify what existing work must be set aside.
2. **Communicate Constraints**: Explain to product managers: *'We can include Feature X, but Feature Y must be moved to next sprint to maintain system stability.'*
3. **Execute Priority**: Adjust tasks and focus on delivering a stable, tested build."

---

### Scenario 11: Production Outage On-Call
**HR Question**: *"Production goes down while you are on-call. Where do you start?"*

**Answer**:
"1. **Stabilize First**: Revert the latest deployment immediately to restore service (Rollback > Debugging during outage).
2. **Investigate Logs**: Inspect APM tools (Datadog/Grafana) and application error logs to identify failure metrics (CPU spike, DB connection pool exhaustion, memory leak).
3. **Root Cause Analysis (RCA)**: Document a Post-Mortem detailing root cause, resolution timeline, and preventive action items."

---

### Scenario 12: Senior Engineer Writes Untested Code
**HR Question**: *"A senior engineer routinely bypasses code reviews and unit tests. What do you do?"*

**Answer**:
"1. **Understand Context**: Verify if emergency hotfixes justified bypassing reviews.
2. **Focus on Quality**: In team meetings, advocate for automated CI/CD pipeline checks (e.g., blocking pull requests if test coverage drops below 80%).
3. **Lead by Example**: Ensure 100% of my own code includes thorough unit and integration tests."

---

### Scenario 13: Feature Violating Privacy / Security
**HR Question**: *"Product manager asks you to log unencrypted user password inputs for analytics debugging."*

**Answer**:
"I would respectfully decline to implement unencrypted credential logging:
1. **Explain Risk**: Clearly state that logging plain-text passwords violates basic security standards (OWASP) and compliance laws (GDPR/HIPAA).
2. **Propose Alternative**: Offer secure alternatives, such as logging masked inputs or anonymized correlation IDs for session debugging."

---

### Scenario 14: Stuck on a Bug for 6 Hours
**HR Question**: *"What do you do when you are stuck on a difficult bug for hours without progress?"*

**Answer**:
"I follow the **2-Hour Rule**:
1. **Time-Boxed Independence**: Invest up to 2 hours isolating variables, writing minimal reproductions, and consulting documentation/StackOverflow.
2. **Structured Help Request**: If still stuck after 2 hours, summarize:
   - What the expected behavior is vs actual behavior.
   - What hypothese I tested and ruled out.
   - Exact error logs and reproduction steps.
3. **Ask Senior Engineer**: Present the structured summary for efficient guidance."

---

### Scenario 15: Pressure to Take Credit
**HR Question**: *"Your manager accidentally attributes your peer's major technical breakthrough to you in a team meeting. What do you do?"*

**Answer**:
"I would correct the attribution immediately in the meeting:
*'Thank you, but credit for this breakthrough goes to [Peer Name]. They led the algorithmic solution, and I supported them during integration.'*  
Giving proper credit builds long-term trust, team integrity, and psychological safety."
