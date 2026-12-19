# P2 Developer or team lead

Persona of the cockpit. The kind of document, the ID scheme, the scales for frequency and speed and the meaning of the two status columns are explained in the [README](README.md).

## Definition

Someone who builds and ships software in a handful of repositories, alone, in a team or as the lead of one, and who increasingly supervises agents doing the writing. This person is responsible for those repositories meeting what is required and for fixing it when they do not. They meet Please Behave first and mostly in the terminal and in CI, where a failing rule stops them; they come to the cockpit when that feedback is not enough: to understand what is asked of them and by when, to see everything of theirs at once, to prove that a fix arrived, to prepare for a requirement before it bites, or because someone sent them a link. Without it they learn about expectations by being told off, each repository's status lives in a different CI log, upcoming requirements arrive as an e-mail from the platform team, and "are we compliant?" is answered by gut feeling.

## Situations and wishes

### Daily glance

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P2-W01 | Only what is mine: my repositories and my team's, without wading through the organization. | daily | glance |  |  |
| P2-W02 | Is everything of mine fine? If not, what exactly, in order of urgency? | daily | glance | cockpit:REQ-0019 |  |
| P2-W03 | What is new since yesterday? | daily | glance |  |  |
| P2-W04 | Did the commit I just pushed arrive, and what was the result? | daily | glance | cockpit:REQ-0033 |  |
| P2-W05 | What is due soon: a requirement coming into force, an exception running out? | weekly | glance | cockpit:REQ-0019 |  |
| P2-W06 | Do not make me look: tell me in the channel I already use when something of mine turns red or a deadline nears. | daily | glance |  |  |

### Something of mine is red

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P2-W07 | Which rule, on which commit, in which run? | per event | glance | cockpit:REQ-0048 |  |
| P2-W08 | What does the rule ask for, in plain words, and why does it exist? | per event | minute |  |  |
| P2-W09 | What exactly did it find: the output, the file, the line, or for an AI review the reasoning and the evidence it was given? | per event | minute |  |  |
| P2-W10 | How do I fix it, and how do I run the same check locally before pushing again? | per event | minute |  |  |
| P2-W11 | Did I break it, or did the rule or the requirement change under me? | per event | minute |  |  |
| P2-W12 | Is it a violation or could the check not run (tool missing, provider down, timeout)? | per event | glance |  |  |
| P2-W13 | For an AI review: does it fail every time, or did it pass on the previous run of the same code? | per event | minute |  |  |
| P2-W14 | Does this fail for everyone at the moment? Then it is probably not me. | per event | glance |  |  |
| P2-W15 | Who wrote the rule, and how do I reach them or report a false alarm? | per event | minute |  |  |
| P2-W16 | Where is the rule defined, so I can read what it really does? | per event | minute |  |  |
| P2-W17 | My fix is pushed: has it arrived, and is the repository green again? | per event | glance |  |  |
| P2-W18 | Why is my repository shown as failing although my CI is green? What is missing between "my checks pass" and "what is required"? | per event | minute | cockpit:REQ-0048 |  |
| P2-W19 | Why is a result of mine marked as not trustworthy, and what do I change so that it counts? | per event | minute |  |  |
| P2-W20 | Take me from here to the commit, the pull request and the CI run in one click. | per event | glance |  |  |

### A requirement is coming

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P2-W21 | What will be required of each of my repositories, from which date, and why this repository? | per event | minute | cockpit:REQ-0048 |  |
| P2-W22 | Am I ready? If not, what precisely is missing: the Rule Set, a newer version, or particular rules that fail? | per event | minute |  |  |
| P2-W23 | What changed between the version I run and the version that will be required? | per event | minute |  |  |
| P2-W24 | How much work is it: how many rules fail today, and how did other teams get there? | per event | session |  |  |
| P2-W25 | Can I see the effect before I merge the change that adopts it? | per event | minute |  | Solved by the code host: the CI run of the pull request shows the effect before the merge. |
| P2-W26 | Is the date realistic for me, and to whom do I say so if not? | per event | minute |  | Solved outside the product: the conversation about a date happens in the repository of the policy, which the requirement names. |

### Exceptions

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P2-W27 | Which exceptions hold for my repositories, why, until when? | monthly | glance |  |  |
| P2-W28 | What must be true on the day an exception ends, and am I there? | per event | minute |  |  |
| P2-W29 | How do I ask for an exception, and where is my request? ⚑ DEC-0046: waivers are declared in the policy repository. | rare | minute |  | Against DEC-0046: waivers are declared and reviewed in the policy repository. The cockpit can say how to ask and where; it tracks no request. |
| P2-W30 | Why is my repository treated more leniently or left out, who decided that, and may I change it? | rare | minute | cockpit:REQ-0042 |  |

### A new repository, or joining a team

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P2-W31 | I am about to create a repository of this kind: what will be required of it? | per event | minute |  |  |
| P2-W32 | My repository is classified but not integrated yet: what will be expected, and will it pass? ⚑ DEC-0049 for the "will it pass" part. | per event | session |  |  |
| P2-W33 | How do I integrate it, step by step? | per event | session |  |  |
| P2-W34 | Did the first report arrive, and does the system now consider the repository integrated? | per event | glance |  |  |
| P2-W35 | My repository is classified wrongly, or shown although it is only a scratch repository: who corrects that? | rare | minute |  |  |
| P2-W36 | I am new in this team: which repositories are ours, what state are they in, what is pending? | rare | minute |  |  |

### As team lead

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P2-W37 | My team at a glance: all repositories, what is open, what is due, who is on it. | weekly | glance |  |  |
| P2-W38 | Are we improving, and how do we compare with the rest of the organization? | monthly | minute |  |  |
| P2-W39 | How much time do the checks cost us locally and in CI, and which rule causes the most failed attempts? | monthly | minute |  |  |
| P2-W40 | Something to show in the stand-up or to the governance owner without preparing slides. | weekly | minute |  |  |
| P2-W41 | Evidence that we did what was asked, with dates, when someone challenges it. | per event | minute |  |  |

### Working with agents

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P2-W42 | Which agent, model or configuration produced which violations? | weekly | minute |  |  |
| P2-W43 | After I changed an agent's instructions or model: did it get better? | per event | minute |  |  |
| P2-W44 | How many attempts does an agent need before its work passes, and which rules does it keep running into? | weekly | minute |  |  |
| P2-W45 | Which changes reached the default branch without having been checked on the way? | weekly | minute |  |  |

### Before a release of my own

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P2-W46 | Is the commit I am about to release fully evidenced, so the release approver will not send it back? | per event | glance |  |  |
| P2-W47 | What is running where, and was each deployed version in order when it shipped? | per event | minute |  |  |

### When reporting itself is broken

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P2-W48 | My CI ran, but nothing shows up: did the report arrive, was it rejected, and why? | per event | minute |  |  |
| P2-W49 | Is the system waiting for something from me (a head without evidence), and since when? | per event | glance |  |  |

### First day with the product

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P2-W50 | I signed in: I see my repositories and nothing confusing from elsewhere. | rare | glance | cockpit:REQ-0062 |  |
| P2-W51 | The states and words are explained where they appear; I should not need the manual to read a page. | rare | glance |  |  |
| P2-W52 | I arrived through a link someone sent me: I land on exactly that thing and understand where I am. | per event | glance |  |  |

## What they do not expect from the cockpit

- Fixing code or opening pull requests.
- Running or re-running a check; the terminal and CI do that.
- Full build logs, test reports or coverage; the cockpit shows what the rule reported and points to the run.
- Code review, or a second place to discuss a change.
- Being the first place they hear about a failure; the hook and CI tell them sooner.
- Editing rules or policies.
- A productivity score of individual people.
