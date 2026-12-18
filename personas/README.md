# Personas

The people the cockpit is built for, and what each of them wants to see and do.

| Document | Persona | Wishes |
| --- | --- | ---: |
| [p1-governance-owner.md](p1-governance-owner.md) | P1 Governance owner | 62 |
| [p2-developer-or-team-lead.md](p2-developer-or-team-lead.md) | P2 Developer or team lead | 52 |
| [p3-rule-author.md](p3-rule-author.md) | P3 Rule author | 35 |
| [p4-auditor.md](p4-auditor.md) | P4 Auditor | 37 |
| [p5-release-approver.md](p5-release-approver.md) | P5 Release approver | 25 |
| [shared-needs-and-conflicts.md](shared-needs-and-conflicts.md) | What several personas share, and where their wishes conflict | |

## What kind of document this is

A persona document holds the definition of a persona, the situations in which the persona comes to the cockpit, and the wishes of each situation. It is a yardstick: the wishes were collected from the working life of such people and from what comparable products have taught them to expect, without regard to what the product can do.

**A wish is not a requirement.** It promises nothing. A requirement that serves a wish names the wish; the persona document records that in return. A wish that no requirement names is open: nothing serves it yet, and nothing has decided against it.

Wishes are not filtered for feasibility. A wish that runs against a recorded decision is still listed and carries the mark ⚑ with the decision, so that a later change of that decision can find the wishes that pressed on it.

The documents contain no planning. When a wish will be served is not recorded here.

## IDs

A wish has the ID `P<persona>-W<number>`, for example `P1-W07`. IDs are permanent: a wish that is dropped keeps its number, and no number is used twice. `P6` to `P9` are reserved for an agent as consumer and three roles of later extension stages (operator, evaluator, recipient without an account); they have no document.

## Frequency and speed

| How often | Meaning |
| --- | --- |
| daily | every working day, often several times |
| weekly | once or a few times a week |
| monthly | monthly or quarterly rhythm |
| per event | whenever the named situation occurs, however often that is |
| rare | a few times a year or once |

| How fast | Meaning |
| --- | --- |
| glance | under ten seconds, without a click or with one |
| minute | within a minute or two, a few clicks, no reading of documentation |
| session | a focused sitting of up to half an hour is acceptable |
| days | the answer may be prepared, exported or requested and arrive later |

## The two status columns

| Column | Content |
| --- | --- |
| **Served by** | The requirements that serve the wish, as qualified IDs such as `cockpit:REQ-0033`. Empty while no requirement names the wish. |
| **Not served because** | Filled only where the wish is deliberately not served: it is solved outside the product, or it runs against a decision, which is named by its ID. A wish that is served in part says which part is not. |

Both columns empty means open.

## How requirements cite wishes

- A requirement lists the wishes it serves by ID, in the place the repository of the requirement provides for references.
- The change that adds or amends such a requirement adds the qualified ID of the requirement to "Served by" of each wish it names, in the same piece of work. The change that removes the requirement removes the ID.
- A requirement names a wish only when its acceptance criteria answer the wish for the persona, at the speed the wish states. Coming close is not serving.
- A decision that rules a wish out fills "Not served because" with the reason and its ID.

## Vocabulary of the wishes

The wishes use the words of the people who have them, not the display terms of the cockpit.

- **Classification**: the attributes of a repository on the code host (on GitHub: custom properties such as open source, data protection class, criticality) from which follows which policy and which Rule Sets apply.
- **Integrated**: the repository runs its rules and reports the results.
- **Required**: demanded of a repository by a policy, as opposed to what the repository chose to run on its own.
- **Exception**: any way a repository is treated more gently than its class: a waiver with reason and expiry, or a reduced or switched-off monitoring.
