# P4 Auditor

Persona of the cockpit. The kind of document, the ID scheme, the scales for frequency and speed and the meaning of the two status columns are explained in the [README](README.md).

## Definition

An internal auditor, a compliance or quality officer, or an external assessor (certification body, customer audit, regulator). This person does not build or steer anything; they test whether the organization's stated controls exist and operated over a period, draw samples, collect evidence and write findings. They come rarely, with little product knowledge, a defined scope and a deadline, and they distrust anything they cannot trace. The one-person organization meets this role as a customer questionnaire; the regulated enterprise has it in-house all year. Without Please Behave the audit is screenshots of CI runs, interviews and spreadsheets assembled by engineers for weeks; what applied at a past date is reconstructed from memory, and nobody can show that the evidence was not produced after the fact.

## Situations and wishes

### An audit request arrives: a sample

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P4-W01 | What applied to this repository on that date: classification, policy and its version, required Rule Sets and versions? | per event | minute | cockpit:REQ-0071 |  |
| P4-W02 | What was the outcome on that date, and on what was it based? | per event | minute |  |  |
| P4-W03 | For this release: which commit, which rules in which version were checked, with which result? | per event | minute |  |  |
| P4-W04 | The unbroken chain in one place: requirement, policy version, Rule Set version, rule definition, result, commit, release, deployment. | per event | minute |  |  |
| P4-W05 | What did that rule actually check in the version that ran then? | per event | session |  |  |
| P4-W06 | Everything about one repository over the audit period on one page. | per event | minute |  |  |

### Can I trust it

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P4-W07 | Who reported this evidence, and how was the sender authenticated? | per event | glance |  |  |
| P4-W08 | Is this result established or merely claimed: does the rule that ran match the registered one? | per event | glance |  |  |
| P4-W09 | Was it a reproducible check or an AI judgement? I weigh them differently. | per event | glance |  |  |
| P4-W10 | When was each fact recorded, by the system and not by the sender, and can it have been changed or removed afterwards? | per event | minute |  |  |
| P4-W11 | What the system guarantees and what it does not, stated plainly: what can be bypassed, what is a sample, what is self-reported. | rare | session |  |  |
| P4-W12 | Who was able to change policies, exceptions and settings in the period, and who actually did? | per event | minute |  | In part. Who was able to change something is decided and recorded by the code host (DEC-0037). Who actually did is the part of the wish the cockpit can serve. |
| P4-W13 | Is the population complete: how do I know every repository of the organization is in here? | per event | minute |  |  |
| P4-W14 | For which periods and which repositories is there no history, said outright and not shown as zero? | per event | glance |  |  |

### The whole period

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P4-W15 | Every violation in the period, with start, end and duration. | per event | minute |  |  |
| P4-W16 | Every exception in the period, with reason, approver, start and end, and whether it was renewed. | per event | minute |  |  |
| P4-W17 | Every change to what applied (policy versions, stages, bindings, classifications), with who and when. | per event | minute |  |  |
| P4-W18 | Every release and deployment in the period, and for each whether the evidence was complete when it shipped. | per event | minute |  |  |
| P4-W19 | What reached production without complete evidence? | per event | minute |  |  |
| P4-W20 | Proof that a control operated continuously: no gaps in checking over the period, or the gaps listed. | per event | minute |  |  |

### Sampling and population

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P4-W21 | The full list from which I sample (repositories of a class, releases in a period), with a count I can cite. | per event | minute |  |  |
| P4-W22 | Draw a random sample for me and record how it was drawn. | per event | minute |  | Solved by the auditor's own tools on the exported list. |
| P4-W23 | Filter the population by classification as it was then, not as it is now. | per event | minute |  |  |

### Taking evidence away

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P4-W24 | Export what I see as a document I can file: with date of retrieval, scope, identifiers and the state of the data. | per event | minute |  |  |
| P4-W25 | Export the underlying data in a form I can check myself. | per event | minute |  |  |
| P4-W26 | A link that shows the same thing in a year, when the finding is reviewed. | per event | glance |  |  |
| P4-W27 | An evidence package for a whole scope (a product, a class, a period) in one go. | per event | days |  |  |
| P4-W28 | Evidence that the export itself is authentic and unaltered. | per event | minute |  |  |

### Following up on findings

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P4-W29 | The gap I raised last time: was it closed, when, and did it stay closed? | per event | minute |  |  |
| P4-W30 | Mark what I have examined and leave a note for my working papers. | per event | minute |  | Solved by the auditor's own tools: the cockpit holds no data that belongs to a viewer. Its lasting addresses go into the working papers. |

### Mapping to my framework

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P4-W31 | Which rules stand for which control of my standard (ISO 27001, SOC 2, an internal control catalog), and how did each control fare? | per event | session |  |  |
| P4-W32 | Which controls of my framework have no rule behind them? | rare | session |  |  |

### Access and first day

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P4-W33 | Read-only access limited to my scope and my period, also when I have no account on the code host. ⚑ DEC-0037: access derives from collaborators on the code host. | rare | days |  | Against DEC-0037: access derives from collaborators on the code host. Read access there for the audit, or an exported statement, is the answer. |
| P4-W34 | A precise definition of every state and term, citable in a report. | rare | session | cockpit:REQ-0064 |  |
| P4-W35 | Find my way without training: I come twice a year. | rare | minute |  |  |
| P4-W36 | How long is evidence kept, and what happens to it afterwards? | rare | minute |  |  |
| P4-W37 | Nothing moves while I look: the state I examined on Monday is the state I can cite on Friday. | per event | glance |  |  |

## What they do not expect from the cockpit

- A judgement on whether the organization is compliant with a standard; the auditor concludes that.
- A verdict on code quality, on the release process or on the adequacy of the rules themselves.
- Managing the audit: plan, findings, remediation tracking; that is the audit or GRC tool.
- Source code, pull request discussions or personal data of developers beyond who acted.
- Interviews and walkthroughs replaced; the cockpit supplies evidence for them.
- Proof that nothing was bypassed outside what the system can observe.
