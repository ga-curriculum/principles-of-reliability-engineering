# SME Feedback: Principles of Reliability Engineering
**Module:** Week 2, Class 4 — Principles of Reliability Engineering  
**Reviewer:** Sumit Rahman  
**Documents Reviewed:** README.md (student-facing), Instructor Guide  

---

## Overall Assessment

This is the strongest module in Unit 1 so far. The conceptual content — SLIs, SLOs, error budgets, graceful degradation — is well-explained, clearly motivated, and directly applicable. The Prometheus/Grafana section is a genuinely useful addition that bridges theory to real tooling. The pacing table is also finally correct: 60 minutes allocated to the lab, matching the Pacing Guide.

The main issues are structural (section numbering, a tool list mismatch, and the recurring external lab guide reference) plus one learning objective gap between the README and the instructor guide. None of these affect the quality of the conceptual content.

---

## 1. Alignment with Syllabus and Competency Map

| Learning Objective (Competency Map) | In README? | In Instructor Guide? | Notes |
|---|---|---|---|
| Explain key concepts: availability, fault tolerance, resilience | ✅ Section 1 | ✅ Yes | Well-covered; graceful degradation example is strong |
| Implement design strategies that reduce system failures in AI environments | ✅ Section 2 | ✅ Yes | SLI/SLO/Error Budget coverage is clear |
| Operationalise reliability with monitoring tooling (Prometheus, Grafana) | ✅ Section 3 | ❌ Missing | See Issue 1.1 below |

**Issue 1.1 — Instructor Guide Does Not Cover Section 3 (Prometheus/Grafana)**  
The README contains a substantive Section 3 on Prometheus and Grafana — including a monitoring architecture diagram and a PromQL example — but the instructor guide jumps from "Design Strategies" directly to the lab with no delivery notes for this section. The instructor guide pacing table also omits it entirely, meaning the 120-minute block is unaccounted for. Delivery notes and a time allocation for Section 3 should be added to the instructor guide.

---

## 2. Structural Issues

**Issue 2.1 — Section Numbering Error in README**  
The README body contains five numbered sections, but the Table of Contents lists only four. Specifically, Section 3 ("Operationalizing Reliability: Prometheus and Grafana") was added to the body but not to the Table of Contents. Additionally, the body numbers the Wrap-Up section as "Section 4" — the same number used by the Lab Reference section immediately above it. This means there are two "Section 4"s. The Table of Contents and section numbering should be reconciled.

**Issue 2.2 — Pacing Table in Instructor Guide Does Not Account for 120 Minutes**  
The instructor guide pacing table totals 120 minutes (10 + 20 + 30 + 60), but the 30-minute "Design Strategies" segment must cover both Section 2 (SLI/SLO/Error Budgets) and Section 3 (Prometheus/Grafana). Given the depth of Section 3 — a monitoring architecture diagram, a PromQL example, and actionable tooling guidance — 30 minutes for both topics is tight. Recommend splitting into two segments: 20 minutes for SLIs/SLOs/Error Budgets and 15 minutes for Prometheus/Grafana, adjusting the overview to 10 minutes and trimming 5 minutes elsewhere, or extending instruction to 65 minutes and adjusting accordingly.

---

## 3. Lab Section — Tool List Issues

The lab reference (Section 4 in the README) lists three required tools:

| Tool Listed | Issue |
|---|---|
| AWS | ✅ Appropriate — consistent with the course |
| GitHub Wiki | ⚠️ Ambiguous — GitHub is a listed Day 1 tool, but "GitHub Wiki" is not a standard SRE reliability tool. The lab materials use it for SLO documentation, but this should be stated explicitly rather than assumed |
| Prometheus & Grafana | ⚠️ These tools are introduced for the first time in Section 3 of this very README. Listing them as lab requirements without any setup instructions creates a practical barrier. See Recommendation 3.1 below |

**Recommendation 3.1 — Clarify Prometheus/Grafana Lab Role (Forward-Looking)**  
> *This is a recommendation for future alignment, not a criticism of the current content.*

The lab materials produced alongside this feedback implement the error budget calculator as a Python notebook backed by pre-generated SLI data — no live Prometheus/Grafana installation required. This makes the lab accessible within a 60-minute window for intermediate students. As a forward-looking alignment recommendation: when the lab and lecture are reconciled, the README's tool list should either (a) specify that Prometheus/Grafana are used for the visualisation discussion only and not required for the lab itself, or (b) provide setup instructions if a live dashboard is intended.

---

## 4. Content — Minor Issues

**Issue 4.1 — SLA Not Defined in the README**  
The instructor guide defines SLA (Service Level Agreement) clearly: *"The business contract — if we drop below 95%, we refund the customer."* The student README defines SLI and SLO but omits SLA entirely. Since the instructor guide treats SLA as a critical definition, it should appear in the student README as well. Students encountering SLA in professional contexts without this grounding will be confused.

**Issue 4.2 — "Four Nines" Table Not Provided**  
The instructor guide's troubleshooting table references "Four Nines (99.99%) vs Two Nines (99%)" as a correction for students who set SLOs at 100%. This availability-to-downtime conversion table is fundamental SRE knowledge and should be in the student README — students cannot reason about their SLOs without it. The lab materials include this table; a version of it should be added to the lecture README.

**Issue 4.3 — PromQL Snippet Has a Minor Annotation Gap**  
The PromQL example in Section 3 correctly calculates the 95th percentile of inference latency. The comment says "if this value exceeds the 200ms threshold, an alert triggers in Grafana" — but the snippet itself is a pure read query with no alerting rule. A one-line note clarifying that the alerting rule is a separate Grafana configuration (not shown here) would prevent students from expecting the query to trigger alerts by itself.

---

## 5. Theory-to-Lab Alignment Recommendations

> *The following are recommendations for future alignment — not criticisms of the current content.*

**Recommendation 5.1 — Add the "Nines" Availability Table to the README**  
The lab's core calculation (error budget = total minutes × (1 − SLO)) requires students to understand what 99.5% vs 99.9% availability means in practice. An availability table (SLO → allowed downtime per 30 days) would directly scaffold this and is standard SRE reference material.

**Recommendation 5.2 — Add Error Budget Formula to the README**  
The lab asks students to calculate error budgets numerically. The formula is straightforward — `error_budget_minutes = total_window_minutes × (1 − slo_pct / 100)` — but it is not shown anywhere in the README. Adding it to Section 2 would close the gap between the theory and the lab's first calculation problem.

**Recommendation 5.3 — Connect "Silent Failure" Concept to a Concrete SLI**  
Reflection Question 2 asks students to design an SLI for a "silent failure" (data pipeline broken, model still returning fast predictions). This is the most sophisticated question in the module and directly maps to INC-002 in the lab data. Adding one sentence in Section 1 or 2 naming this pattern explicitly — e.g., *"A model that returns predictions quickly but from a stale or broken data pipeline is a silent failure — HTTP 200 does not mean correct"* — would prepare students for the lab's pipeline scenario without spoiling it.

---

## Summary of Action Items

| Priority | Issue | Type | Owner |
|---|---|---|---|
| High | Add Section 3 delivery notes and time allocation to instructor guide | Fix | Content Author |
| High | Fix section numbering (two "Section 4"s; ToC missing Section 3) | Fix | Content Author |
| High | Add SLA definition to student README | Fix | Content Author |
| Medium | Reconcile instructor guide pacing to account for Prometheus/Grafana segment | Fix | Content Author |
| Medium | Clarify Prometheus/Grafana lab role — setup instructions or scope note | Fix | Content Author |
| Medium | Add "nines" availability table to student README | Recommendation | Content Author |
| Medium | Add error budget formula to Section 2 of student README | Recommendation | Content Author |
| Low | Add note to PromQL snippet clarifying alerting rule is separate | Fix | Content Author |
| Low | Add one-sentence "silent failure" definition to Section 1 or 2 | Recommendation | Content Author |
