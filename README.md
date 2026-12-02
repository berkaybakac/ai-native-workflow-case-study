# How I ship production changes

I built a workflow for running changes in parallel across the production systems I maintain. It handled **hundreds of agent runs within a week**, with **tens running in parallel at peak**.

I set the acceptance criteria and decide what can change. I use a lead to assign scoped work to AI coding agents. An independent reviewer uses a different model to check the release candidate against my brief. I decide what ships. That distinction matters when a test suite passes and a committed notification can still disappear before it reaches a screen.

[How the workflow works](#how-the-workflow-works) · [What verification caught](#what-verification-caught) · [Measured evidence](#measured-evidence)

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/workflow-board-dark-narrow.png">
  <source media="(max-width: 600px)" srcset="assets/workflow-board-light-narrow.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/workflow-board-dark.png">
  <img src="assets/workflow-board-light.png" alt="Demo release review board. The engineer defines acceptance criteria, a lead assigns the builder, a different model reviews the candidate, and the engineer decides what ships. Example rows show a revision, a passed review, and a field check waiting for a receipt.">
</picture>

*Demo data. The board shows the evidence and next decision for each change.* [Narrow view](assets/workflow-board-light-narrow.png)

## How the workflow works

**Parallel work keeps a clear owner.** I assign one writer per repository and give the lead a starting revision, a write scope and a testable brief. Design decisions live with the project, so a new session can pick up the same constraints. When separate project reviews touched a shared portfolio surface, I had one builder apply the accepted changes together.

**A pass has a specific meaning.** I ask the reviewer to check the same candidate from the user's or operator's side. The brief covers what may change, what must survive interruption and what observation proves the result. A must-fix finding goes back with a targeted correction. The next check covers the changed behavior and any earlier verdict it invalidates. In the portfolio workflow, a failed independent check stops the sequence until the lead records a disposition.

**Delegation earns scope through evidence.** I tried a backup lead on portfolio decisions. Before expanding its remit, I had a different model review every provisional decision against the original criteria and the artifacts, then recorded what the lead would have to reverse. The regular lead used that review to resolve the decisions and assemble the handoff. I kept release authority.

**Acceptance happens where the change will be used.** I keep release preflight, field checks and release approval distinct. For published work, I check the rendered page and selected assets in both themes and repeat the check signed out after publication. That last check exposed a missing dark-mode image that had rendered locally.

## What verification caught

- **A monthly report could overstate its coverage.** The fixtures passed. The reviewer paired an event before midnight with its playback after midnight and exposed a partial month marked complete. The corrected boundary case passed a fresh check.
- **A runbook could send an operator looking for records that were already present.** The import rehearsal passed. Following the written readback steps returned only part of the existing inventory. I required a corrected lookup and had the result verified against the manifest.
- **A committed notification could disappear after a restart.** On the same revision that passed the Windows suite, the reviewer traced a pending alert through a restart and found that the delivery counter could advance without a screen acknowledgement. I held the release.
- **A timed-out download changed the rollout window.** Preflight stopped before changing the installed system. I used the fixed download budget and a successful fetch of the same bundle from another connection to schedule the next attempt outside operating hours.

## Measured evidence

Tagged runs from **28 November to 2 December 2026**, UTC+03:00, across product maintenance, workflow tooling and portfolio preparation.

| Measure | Observed result |
| --- | --- |
| Workload | **478 launches**. The mix was 170 builds, 55 reviews, 203 audits, 38 reading assignments and 12 other assignments. Retries in separate runs count. |
| Wall time | **7.70 minutes median** across 470 runs with measurable reports. |
| Concurrency | **21 at peak** and **2.37 on average during active time**, across 475 qualifying intervals from launch to recorded end or last available output. |
| Review to correction | **32 min 05 sec median** across 65 matched review-to-fix pairs, including product and portfolio corrections. Timing includes queueing and ends with delivery of a correction. |

### Tools used in December 2026

I used Claude Code for lead and project coordination, Codex with GPT-6.2 Sol and GPT-6.2 Astra for scoped implementation and verification, and Antigravity for the backup-lead trial. The brief, acceptance evidence and release decision carry across tools.
