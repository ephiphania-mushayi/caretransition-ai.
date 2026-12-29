# CareTransition AI

**Human-supervised AI agents that help caregivers in assisted living hand over care completely at every shift change.**

> **Status:** early prototype (started December 2026). It runs on **synthetic data only**. It has not been tested with real staff, residents or facilities, and it is not a medical device.

---

## Why I'm building this

In assisted living, care passes from one caregiver to the next at every shift change. Much of that handover is verbal or scribbled down in a rush at the end of a long shift. When it's incomplete, things slip through: a task that was due, a change someone noticed, a follow-up nobody booked.

I've seen this happen. A pending task was missed in a verbal handover, and it caused real confusion. Caregivers aren't careless. They're stretched across many residents, and many are new to the job. I want to build a tool that makes a complete handover the easy default.

## What version 1 does

Version 1 focuses on **one workflow: the caregiver shift handover.** A small team of agents works together under one coordinator.

| Agent | What it does |
| --- | --- |
| **Coordinator** | Keeps one shared timeline per resident and shift, and routes work between the other agents |
| **Handover summary agent** | Turns the outgoing shift's records and notes into a short, structured summary for each resident: what's done, what's still due, what to watch |
| **Pending-task agent** | Flags tasks that were due but have no record of being done, so the next shift picks them up |
| **Validation agent** | Checks each drafted handover against its source records, and flags anything missing, contradictory or not supported by the source |

Before any agent runs, an input step checks that each record is complete and well formed. Missing information is **flagged, never invented.**

### How it flows

```
Shift records + caregiver notes (synthetic)
              │
      Input checks (complete? well formed?)
              │
          Coordinator
     ┌────────┼─────────┐
 Handover   Pending-   Validation
 summary    task       agent
     └────────┼─────────┘
              │
   Draft handover + flags
              │
 Incoming caregiver reviews and confirms
 Nurse reviews anything clinical
```

## What it does NOT do

- It does **not** diagnose, prescribe, change medications or decide anything about a resident's care.
- It does **not** replace caregivers or nurses. Every handover is reviewed and confirmed by a person, and anything clinical goes to a nurse.
- It does **not** use real resident data. Version 1 runs entirely on synthetic records.

## Data and privacy

- **Synthetic data only** for now, generated so that no real person can be identified.
- Real data would be used only after research ethics review (IRB), a data-use agreement with a partner facility, and proper privacy and security controls.
- Every agent action is logged, so a reviewer can trace what the system suggested and why.

## How I'll evaluate it

I'll compare AI-assisted handovers with a **plain structured handover template**, using the same predefined test cases. The question is whether AI adds value beyond a good form.

| Measure | Proposed target |
| --- | --- |
| Handover completeness (required items included) | 95% |
| Pending tasks correctly identified | 95% |
| Time to prepare a handover, compared with the template | 30% less |
| Details not supported by the source records | 0 (all errors reported) |
| Handovers reviewed by a person | 100% |
| Distinct synthetic test scenarios, including blank, conflicting and incomplete inputs | 100+ |

These are **engineering targets for synthetic tests**, not clinical results. I'll report false alerts, missed tasks and failures alongside successes.

## Roadmap

- [ ] Synthetic resident and shift dataset
- [ ] Predefined test cases and evaluation protocol
- [ ] Coordinator plus the three specialist agents
- [ ] Comparison with a structured template
- [ ] Evaluation report, including failure analysis
- [ ] Later, only after testing: caregiver procedure look-up (from my CareGuide AI prototype), voice handover notes, and transfers between facilities and hospitals

## Project structure (planned)

```
caretransition-ai/
├── data/            # synthetic residents, shifts and notes
├── agents/          # coordinator and specialist agents
├── evaluation/      # test cases, scoring scripts, results
├── docs/            # architecture, protocol, decisions
└── README.md
```

## Getting started

Setup instructions will be added once the first working version is in place.

## About

Built by **Ephiphania Mushayi**, master's student in Business Analytics and Artificial Intelligence at The University of Texas at Dallas.

Related prototypes: CareGuide AI (retrieval-augmented caregiver guidance) and MedTrack (agentic medication management).

Feedback from people who work in senior care is very welcome. Please open an issue or reach out.
