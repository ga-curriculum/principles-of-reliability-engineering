# Instructor Guide: Principles of Reliability Engineering

## Module Overview
In this module, students examine the principles of reliability engineering and how they apply to AI systems. Transitioning from a controlled environment to production requires a shift in mindset: models must be designed for resilience, fault tolerance, and uptime. This module teaches learners how to balance innovation speed with system stability using Service Level Objectives (SLOs) and Error Budgets.

## Learning Objectives
By the end of this session, students will be able to:
* Explain key concepts such as availability, fault tolerance, and resilience.
* Implement design strategies that reduce system failures in AI environments.
* Operationalise reliability with monitoring tooling (Prometheus, Grafana).

## Session Pacing Guide (120 Minutes total)

| Duration   | Segment                                               | Instructor Action                                                                                                                                            |
|:-----------|:------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **10 min** | **Introduction & Module Overview**                    | Introduce the concept that an AI model can have 100% uptime but still fail the business if the data pipeline is broken.                                      |
| **20 min** | **Key Concepts: Availability & Resilience**           | Whiteboard the difference between a hard crash and "graceful degradation" using the LLM/CPU fallback example.                                                |
| **15 min** | **Design Strategies (SLIs, SLOs, Error Budgets)**     | Define SLI, SLO, and SLA. Draw the "Error Budget" concept on the board. Connect this to the Deployment & Monitoring phase of the ML workflow.                |
| **15 min** | **Operationalizing Reliability (Prometheus/Grafana)** | Walk through the monitoring architecture diagram. Discuss how Prometheus scrapes data and Grafana visualizes the burn rate to make Error Budgets actionable. |
| **60 min** | **Lab: Error Budget Calculator**                      | Facilitate the scenario-based lab. Circulate and challenge students when they set unrealistic 100% uptime goals.                                             |

---

## Delivery Notes & Teaching Tips

### 1. Availability, Fault Tolerance, and Resilience in AI
* **The "Up but Wrong" Concept:** <br/>Traditional software engineers measure uptime via HTTP 200 codes. For AI, challenge the class: *"If a pricing model returns a prediction in 50ms (fast) but predicts $0.01 instead of $10.00 due to data drift, is the system reliable?"* This bridges SRE with the continuous ML workflow phases.<br/><br/>
* **Graceful Degradation:** <br/>Emphasize that resilience isn't just about preventing failure; it's about failing safely. Use the example of an API routing traffic to a simple heuristic model when the complex deep learning model times out. <br/><br/>

### 2. Design Strategies: SLIs, SLOs, and Error Budgets
* **Definitions are Critical:**
    * **SLI (Indicator):** <br/>The actual measurement (e.g., *Inference Latency*).<br/><br/>
    * **SLO (Objective):** <br/>The internal goal (e.g., *99% of requests < 200ms*).<br/><br/>
    * **SLA (Agreement):** <br/>The business contract (e.g., *If we drop below 95%, we refund the customer*).<br/><br/>
* **Visualizing the Error Budget:** <br/>Draw a battery or a bucket on the whiteboard. Explain that an Error Budget is meant to be spent. If the budget is full, the team should be shipping new model updates faster.<br/><br/>
* **Diagramming the Relationship:** <br/>Use the following Mermaid diagram to illustrate how monitoring feeds back into development limits.<br/><br/>

```mermaid
graph LR
    A[Monitor SLI: Inference Latency] --> B{Is SLI meeting SLO?};
    B -->|Yes| C[Error Budget Intact <br/> Approve New Model Deployment];
    B -->|No| D[Error Budget Exhausted <br/> Halt Deployments / Focus on Reliability];
    D -.->|Fix System| A;
```

### 3. Operationalizing Reliability: Prometheus and Grafana

  * **Bridging Theory and Practice:** Use the architecture diagram from the student README to explain how SLIs and Error Budgets are tracked in the real world. Emphasize that Prometheus acts as the time-series database pulling metrics, while Grafana acts as the visualization layer triggering alerts.
  * **AI Integration Tip:** When discussing Prometheus and Grafana for monitoring, encourage students to use their AI assistant.
    Tell them to ask the AI: *"Generate a PromQL query to calculate the 99th percentile latency for a machine learning inference service."*
    This demystifies complex querying languages and accelerates conceptual understanding.

---

## Lab Guide: Error Budget Calculator

**Lab Objective:** Model service reliability using SLIs, SLOs, and error budgets. Learners simulate trade-offs between innovation speed and reliability targets to guide engineering decisions.

### Setup

  * Ensure students have access to the provided "Error Budget Calculator" spreadsheet or Python notebook.
  * Distribute the scenario cards
      * "Scenario A: You are launching a new experimental feature,"
      * "Scenario B: You are running a critical medical diagnostic API".

### Common Student Issues & Solutions

| **Issue**                      | **Solution**                                                                                                                                                                                                            |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Setting an SLO of 100%.        | Remind students that 100% reliability is practically impossible and prohibitively expensive. Force them to calculate the allowable downtime for "Four Nines" (99.99%) vs "Two Nines" (99%).                             |
| Choosing the wrong SLI.        | Students often pick infrastructure metrics (like CPU usage) instead of user-journey metrics (like prediction latency). Guide them to focus on what the user actually experiences.                                       |
| AI Hallucinations on SRE Math. | If the AI gives a complex or weird answer for an error budget calculation, teach students to cross-reference. <br>"Ask the AI: *'Are you sure? Can you verify that calculation against standard Google SRE formulas?'*" |

### Debrief Questions

At the end of the lab, ask:

1.  "If your team has exhausted its error budget for the month, but the data scientists want to push a new, highly accurate model to production, what should management do?"
2.  "How do error budgets change the dynamic between the data science team (who want to push changes) and the operations team (who want stability)?"

---

## Resources for the Instructor

  * **Reference:** [The Site Reliability Workbook - Implementing SLOs](https://sre.google/workbook/implementing-slos/)
  * **AI Prompt Bank:** Keep these handy to share with students who are stuck:
      * *"Explain the difference between an SLI and an SLO using an analogy of a pizza delivery service."*
      * *"I need to measure the reliability of an asynchronous batch prediction job. What is a good SLI for this use case?"*
