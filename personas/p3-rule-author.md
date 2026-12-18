# P3 Rule author

Persona of the cockpit. The kind of document, the ID scheme, the scales for frequency and speed and the meaning of the two status columns are explained in the [README](README.md).

## Definition

An engineer in a platform, developer-experience or security-engineering team who writes rules, bundles them into Rule Sets, versions and publishes them, and supports the teams that run them. Responsible for rules being correct, fast, understandable and neither too lax nor too strict, and for new versions landing without breaking everyone. In the small organization this is the governance owner on another day; in the enterprise it is a team with dozens of sets, and often several such teams (security, architecture, data protection) each owning their own. Without Please Behave the author publishes into the void: no idea who uses which version, whether a rule ever catches anything, whether a failure wave after a release is a bug in the rule, or whether someone quietly edited a copy. Feedback arrives only as complaints.

## Situations and wishes

### Regular look at my sets

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P3-W01 | Only what is mine: my rules and Rule Sets, across every repository that uses them. | weekly | glance |  |  |
| P3-W02 | How widely is each set adopted: which repositories run it, in which version? | weekly | glance |  |  |
| P3-W03 | Who lags behind on the version, and by how much? | weekly | minute |  |  |
| P3-W04 | Which rules fail unusually often? Those are wrong, too strict or badly explained. | weekly | minute |  |  |
| P3-W05 | Which rules never fail? Either everyone complies or the rule checks nothing. | monthly | minute |  |  |
| P3-W06 | Which rules often cannot run at all (errors, not violations), and where? That is my bug. | weekly | glance |  |  |
| P3-W07 | How long do my rules take, and which got slower? | monthly | minute |  |  |
| P3-W08 | For AI reviews: how stable are the verdicts on unchanged code, and do they shift with a provider or model change? | monthly | minute |  |  |
| P3-W09 | Where a set is bound but some of its rules do not apply: how often, and is that intended? | monthly | minute |  |  |
| P3-W10 | Tell me when the failure or error rate of one of my rules jumps. | per event | glance |  |  |

### Publishing a version

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P3-W11 | Did my new version arrive and is it known under the identity and content I intended? | per event | glance |  |  |
| P3-W12 | How fast is it picked up, and by whom first? | per event | minute |  |  |
| P3-W13 | Did failures or errors jump with the new version compared with the previous one? | per event | minute |  |  |
| P3-W14 | Before I publish: which repositories would fail the new version? ⚑ DEC-0049 where it means running rules against repositories centrally. | per event | session |  |  |
| P3-W15 | Show me the difference between two versions of a set: members added, removed, changed. | per event | minute |  |  |
| P3-W16 | I published something wrong: who already has it? | per event | glance |  |  |

### Something is off

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P3-W17 | Where are results reported for my rule that do not match what I published: altered copies, unknown versions? | weekly | minute |  |  |
| P3-W18 | A team says my rule is wrong: show me their failing result with output and context. | per event | minute |  |  |
| P3-W19 | A spike: which repositories, since when, which commits, what do the outputs have in common? | per event | minute |  |  |
| P3-W20 | Does it fail only in certain environments (local hook versus CI, one operating system, one adapter)? | per event | minute |  |  |

### Retiring and supporting versions

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P3-W21 | Who still runs the version or the rule I want to retire? | per event | minute |  |  |
| P3-W22 | Which policies require my set, in which minimum version, with which stages ahead? That tells me what I must keep alive and when demand will arrive. | monthly | minute |  |  |
| P3-W23 | For an announced requirement on my set: who is not ready, and which of my rules holds them back? | weekly | minute |  |  |

### Helping teams

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P3-W24 | From any rule: its definition, entry point and configuration in one click. | per event | glance |  |  |
| P3-W25 | What a developer sees when my rule fails: is my description and fix hint good enough? | per event | minute |  |  |
| P3-W26 | Who uses my set, so I can announce a change to exactly those people? | per event | minute |  |  |
| P3-W27 | Collected feedback on a rule: reports of false alarms, exceptions granted against it. Many exceptions against one set mean the set is the problem. | monthly | minute |  |  |

### Friction

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P3-W28 | How many failed attempts do my rules cause before a push, and at which point (commit, push, CI)? | monthly | minute |  |  |
| P3-W29 | Where are my rules skipped locally, as far as that can be known? | monthly | minute |  |  |
| P3-W30 | Which rule should move to a later or earlier point because of its cost or its catch rate? | rare | session |  |  |

### The catalog as a whole

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P3-W31 | Which rules and sets exist in the organization, who owns each, and where do two do the same thing? | monthly | minute |  |  |
| P3-W32 | A page per rule and per set that I can link to from documentation and that teams can find. | per event | glance |  |  |
| P3-W33 | Which sets are orphaned: owner gone, no release in a long time, still required somewhere? | rare | minute |  |  |

### First day with the product

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P3-W34 | I published my first set: I see it appear, and I see the first repository reporting it. | rare | minute |  |  |
| P3-W35 | What the system considers "the same rule" and "a new version", so I do not break identity by accident. | rare | minute |  |  |

## What they do not expect from the cockpit

- Authoring, testing or debugging rules there; that happens in the rule's repository.
- Distributing versions to repositories; dependency update tooling does that.
- Running a rule on someone else's code on demand.
- Seeing the source code of the repositories that run their rules.
- Managing AI provider accounts, prompts or spend.
- A support desk or chat.
