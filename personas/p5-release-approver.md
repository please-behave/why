# P5 Release approver

Persona of the cockpit. The kind of document, the ID scheme, the scales for frequency and speed and the meaning of the two status columns are explained in the [README](README.md).

## Definition

A release manager, product owner, quality lead, change advisory board member or on-call engineer who decides whether one particular version may go out. Looks at a single version shortly before it ships, usually under time pressure, often without having written the code, and carries the signature. In the one-person organization this is the moment before typing the release command; in the regulated enterprise it is a formal four-eyes step with a record. Without Please Behave the decision rests on "CI was green" and the team's word; whether the checks that ran were the required ones, in the required version, on exactly this commit, and whether the result was established or only asserted, is not visible.

## Situations and wishes

### Just before a version ships

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P5-W01 | May this version ship: yes, no, or not knowable, at the top of the page. | per event | glance |  |  |
| P5-W02 | What is required of this repository right now, and is each requirement met for exactly this commit? | per event | glance |  |  |
| P5-W03 | What is missing, failing or excused, each with its reason? | per event | minute |  |  |
| P5-W04 | Is the evidence for this very commit, or for a neighbour? | per event | glance |  |  |
| P5-W05 | What is established and what is only claimed? | per event | glance |  |  |
| P5-W06 | How much of the green rests on AI judgement? | per event | glance |  |  |
| P5-W07 | Who reported the evidence, from where, when? | per event | minute |  |  |
| P5-W08 | What is different from the last version I approved: new failures, new exceptions, rules that no longer run? | per event | minute |  |  |
| P5-W09 | Does an exception this release relies on run out soon, or does a requirement come into force that this version would not meet? | per event | glance |  |  |
| P5-W10 | Were the rules that ran the ones in force now, or older versions? | per event | minute |  |  |
| P5-W11 | I have the version number or the tag, not the commit: find it. | per event | glance |  |  |
| P5-W12 | Reach this answer straight from the pipeline, the release ticket or a chat message, also on a phone at night. | per event | glance |  |  |

### Many versions at once

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P5-W13 | Every release candidate of this train or this week, each with ready or not. | weekly | glance |  |  |
| P5-W14 | A product made of several repositories: is the whole set ready? | per event | minute |  |  |

### It is not ready

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P5-W15 | What exactly has to happen for it to become ready, and who does it? | per event | minute |  |  |
| P5-W16 | Tell me when it becomes ready, so I do not keep reloading. | per event | glance |  |  |
| P5-W17 | Ship anyway, with my reason on record. ⚑ DEC-0050: outcomes are information and block nothing; DEC-0001: release processes are not evaluated. | per event | minute |  | Against DEC-0050 and DEC-0001: outcomes are information and block nothing, and release processes are not evaluated. The approval lives in change management. |
| P5-W18 | Record my approval or rejection next to the evidence it was based on. ⚑ DEC-0050 and DEC-0001, as P5-W17. | per event | minute |  | Against DEC-0050 and DEC-0001, as P5-W17. |
| P5-W19 | Stop the pipeline automatically while it is not ready. ⚑ DEC-0050: no read path for pipelines. | per event | glance |  | Against DEC-0050: there is no read path for pipelines. A rule of the repository itself at the release checkpoint can block. |

### After it shipped

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P5-W20 | What runs where now, and what evidence did each running version have when it went out? | weekly | glance |  |  |
| P5-W21 | Did anything ship without complete evidence, and who let it? | weekly | minute |  |  |
| P5-W22 | The version I would roll back to: was it in order? | per event | glance |  |  |
| P5-W23 | What I saw when I approved, kept as it was then, in case I am asked later. | rare | minute |  |  |

### First day with the product

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P5-W24 | What "ready" means here and what it does not cover (tests, security scans, sign-offs elsewhere), so I do not read too much into green. | rare | minute |  |  |
| P5-W25 | Only the products and environments I approve for. | daily | glance |  |  |

## What they do not expect from the cockpit

- Triggering, scheduling or rolling back a release or deployment.
- A gate inside the pipeline.
- Test results, coverage, performance, vulnerability or licence findings; each has its own tool.
- The change ticket, the approval workflow and its signatures; that is change management.
- Release notes or the list of changes in the version.
- A judgement on whether the release process itself is sound.
