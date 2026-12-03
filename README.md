# How I ship production changes with AI coding agents

**Coding agents write much of the code in the production systems I run, so my work has moved to defining what a correct change is and deciding what ships.** For each change I write down what it must do and how it must fail, and a reviewer on a different model checks the candidate against that brief. A passing test suite is not enough on its own: I held a Windows release after a review showed that a restart could leave a second child’s classroom alert pending.

A lead agent splits the work into scoped tasks for builder agents, with one writer per repository. Across product maintenance, tooling and portfolio work, this setup has handled **hundreds of agent runs in a week**, with **tens running in parallel at peak**.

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

**Acceptance happens where the change will be used.** I keep release preflight, field checks and release approval distinct. For published work, I check the rendered page and selected assets in both themes and repeat the check signed out after publication. Checking the published README exposed a dark-mode image that existed locally but was missing from the repository.

## What verification caught

- **A monthly report could claim complete results while missing an event.** The original fixtures passed. A reviewer paired a dispatch just before midnight with playback just after the month changed. When the catalogue lacked the entry, the report still said it was complete. A fresh check verified the corrected classification.
- **A runbook could send an operator looking for records that were already present.** The import rehearsal passed. Following the written readback steps returned only part of the existing inventory. I required a corrected lookup and had the result verified against the manifest.
- **A green test suite was not enough to ship.** The Guardian Pickup candidate passed its Windows tests. A review showed that a restart could leave a second child’s classroom alert pending until the kiosk repeated the request. Separately, the usage report counted a successful send as delivery to a screen without an acknowledgement. I held the release.
- **A stalled field upgrade got a diagnosis instead of more retries.** Preflight stopped each attempt before installation. Server logs showed a similar shortfall for both bundle sizes tested, while another connection downloaded the file in full. I paused retries and chose a download test from the affected site as the next step.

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

[Production case studies](https://github.com/berkaybakac/berkaybakac/blob/main/case-studies.md) · [GitHub profile](https://github.com/berkaybakac)
