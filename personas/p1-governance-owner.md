# P1 Governance owner

Persona of the cockpit. The kind of document, the ID scheme, the scales for frequency and speed and the meaning of the two status columns are explained in the [README](README.md).

## Definition

A CTO, head of engineering, enterprise architect or security lead who is accountable for a fleet of teams, repositories and increasingly autonomous agents. This person decides which expectations are binding for which kind of repository and from when, and has to answer to a board, a customer or a regulator for whether they are met. In the one-person organization it is the same person who also writes the rules and the code; in the enterprise it is an office of a few people responsible for thousands of repositories they have never opened. Without Please Behave this person governs by documents and trust: standards exist on a wiki page, nobody knows which repositories follow them, a rollout is tracked in a spreadsheet filled by asking teams, and the first reliable signal of a gap is an incident or an audit finding. With agents writing most of the code, even the trust that "the team would have noticed" no longer holds.

## Situations and wishes

### Daily or weekly glance

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P1-W01 | Is there anything that needs me right now, or can I close the tab? | daily | glance | cockpit:REQ-0019 |  |
| P1-W02 | How many of my repositories meet everything that is required of them, how many do not, and how many can I not judge? | daily | glance | cockpit:REQ-0019 |  |
| P1-W03 | What has changed since I last looked: newly failing, newly fixed, newly appeared, newly exempt? | daily | glance |  |  |
| P1-W04 | Can I trust the picture today: is the data fresh, did every source report, is any part of my organization dark? | daily | glance |  |  |
| P1-W05 | Where is it worst, by team, business unit, repository class or requirement, so I know where to look first? | weekly | glance |  |  |
| P1-W06 | Is it getting better or worse over the last weeks and months, overall and per unit? | weekly | glance | cockpit:REQ-0019 |  |
| P1-W07 | Which repositories are outside governance entirely: never reported anything, not classified, not covered by any policy? | weekly | minute |  |  |
| P1-W08 | Which repositories appeared recently, and did they start out compliant? | weekly | minute |  |  |
| P1-W09 | Tell me instead of making me look: a digest of what changed, and an alert when something important turns red or a deadline is at risk. | weekly | glance |  |  |

### Something is red

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P1-W10 | Who answers for this repository (team, lead, a name I can write to), without my leaving the page to find out? | per event | glance |  |  |
| P1-W11 | Since when is it failing, and was it ever fine? | per event | glance | cockpit:REQ-0070 |  |
| P1-W12 | What made it red: a change in the code, a new version of a rule, a requirement that came into force, an exception that ran out, or evidence that stopped arriving? | per event | minute |  |  |
| P1-W13 | How serious is it: what does the unmet requirement protect, and how many others meet it? | per event | minute |  |  |
| P1-W14 | Is this one repository's problem or a pattern: the same rule failing across many repositories, or one team failing many rules? | per event | minute |  |  |
| P1-W15 | Is someone already on it: seen, acknowledged, a fix under way, an exception requested? | per event | minute |  | Solved outside the product: acknowledgement and remediation are tracked in the issue tracker. The cockpit supplies the address that shows the responsible person the same page. |
| P1-W16 | Which violations have been open longest, and which repositories keep coming back? | weekly | minute |  |  |
| P1-W17 | Give me a link to exactly what I am looking at that I can send to the responsible person, and that shows them the same thing. | per event | glance |  |  |
| P1-W18 | Is it a real violation or could the check simply not run? I chase the first and hand the second to the platform team. | per event | glance | cockpit:REQ-0065 |  |

### Deciding what applies: classification and policy

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P1-W19 | For any repository, in one sentence: how it is classified, which policy therefore applies, which Rule Sets in which minimum version that requires, and from when. | per event | glance | cockpit:REQ-0048 |  |
| P1-W20 | The same the other way round: for a policy or a requirement, exactly which repositories it catches, and why each one. | per event | minute |  |  |
| P1-W21 | Which repositories are not classified or carry a classification that looks wrong (for example public but marked internal, or no data protection class at all)? | weekly | minute |  |  |
| P1-W22 | Which classifications changed recently, who changed them, and did a change move a repository out of a requirement? | monthly | minute |  | Solved by the code host: its audit log records who changed a classification. The product records no classification change and no actor. |
| P1-W23 | Which repositories are caught by no policy, and which by several that disagree; what wins? | monthly | minute |  |  |
| P1-W24 | Forecast for a classified but not yet integrated repository: given its classification, which Rule Sets would be required, and would it pass them once integrated? Which rules would fail, and how far is it from green? ⚑ DEC-0049: Please Behave runs no Rule Set against a repository that does not bind it. | per event | session |  |  |
| P1-W25 | For a class as a whole: how many of its repositories are integrated, how many are classified but not integrated, and what is the forecast for those? ⚑ DEC-0049 for the forecast part, as P1-W24. | monthly | minute |  |  |
| P1-W26 | The full text of what is in force today, readable by a non-developer, with the history of how it got there. | monthly | session |  |  |

### A rollout is coming

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P1-W27 | If I make this Rule Set or this version binding on that date for that class: how many repositories are ready today, how many are not, and which? | per event | minute |  |  |
| P1-W28 | Try a policy change before publishing it: show me the effect of a draft (new class, new stage, changed date) without it being in force or even announced. | per event | session |  |  |
| P1-W29 | How is readiness for an announced requirement developing, and at the current pace will everyone be ready by the date? | weekly | glance |  |  |
| P1-W30 | Who has not started at all, and who is stuck on the same failing rule? | weekly | minute |  |  |
| P1-W31 | What comes into force in the next 30, 60 and 90 days across the organization, and what will turn red on each date if nothing happens? | weekly | glance |  |  |
| P1-W32 | After a requirement came into force: what turned red because of it, and how quickly is that being cleared? | per event | minute |  |  |
| P1-W33 | What a realistic date would have been: how long did earlier rollouts take from announcement to everyone ready? | rare | session |  |  |
| P1-W34 | Have the affected teams actually been told, and have they seen it? | per event | minute |  | Solved outside the product: the cockpit sends nothing and therefore cannot know who was told. Announcements happen where the policy is maintained. |

### Exceptions

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P1-W35 | Who is exempt from what, for which reason, until when, and who approved it? | monthly | minute |  |  |
| P1-W36 | Which exceptions run out soon, and is the repository ready for the day after? | weekly | glance |  |  |
| P1-W37 | Are exceptions growing, and which have been renewed again and again? | monthly | minute |  |  |
| P1-W38 | Which repositories are taken out of the overall picture or treated more leniently, by whom, with which justification, and is that still true? | monthly | minute |  |  |
| P1-W39 | How different would my numbers be without any exception? | monthly | glance |  |  |
| P1-W40 | Approve, reject or shorten a requested exception where I see it. ⚑ DEC-0046: waivers are declared and reviewed in the policy repository. | per event | minute |  | Against DEC-0046: waivers are declared and reviewed in the policy repository. |

### Reporting upward and steering

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P1-W41 | One page for the board, a customer or the quarterly review: where we stand, the trend, the largest gaps, the exceptions. Printable, without my assembling anything. | monthly | minute |  |  |
| P1-W42 | A fair comparison of teams or business units, normalized by size and by what is required of each. | monthly | minute |  |  |
| P1-W43 | How long does it take from a violation appearing to it being fixed, and is that getting shorter? | monthly | minute |  |  |
| P1-W44 | Set a target ("95 percent of class A by end of quarter") and see the distance to it. | monthly | glance |  |  |
| P1-W45 | My own question, cut my own way (by any attribute, period, team), when the prepared answers do not fit. ⚑ DEC-0048: a fixed catalog of reports; viewers do not assemble reports. | monthly | session |  | Against DEC-0048: reports are a fixed catalog of computations; viewers do not assemble their own. |
| P1-W46 | Get the numbers out for my own slides or BI tool, and get the same report every month without asking. | monthly | minute |  |  |
| P1-W47 | The number I reported last month is still the number the system shows for last month. | monthly | glance |  |  |

### Autonomous development

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P1-W48 | How much of what my organization ships is written by agents, and do those changes violate expectations more or less often than human ones? | monthly | minute |  |  |
| P1-W49 | Did a change of agent, model or configuration make results worse somewhere? | per event | minute |  |  |
| P1-W50 | How much of my assurance rests on deterministic checks and how much on AI judgement, and where does a green state rest on judgement alone? | monthly | minute |  |  |
| P1-W51 | Where is checking skipped before code leaves the machine, as far as that can be known? | monthly | minute |  |  |
| P1-W52 | What does governance cost my teams: time lost to checks, failed attempts before a push? I must defend the overhead. | monthly | minute |  |  |

### Administering

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P1-W53 | Put a policy into effect for my organization, or take it out, and see who did so before me and when. | rare | minute |  |  |
| P1-W54 | Who can see what, who may administer, and where does that authority come from? | rare | minute |  |  |
| P1-W55 | Let someone else act for me (a governance office, a deputy) without making them an owner of the organization. | rare | minute |  | Solved by the code host: access derives from it (DEC-0037), so a team or role there delegates. |
| P1-W56 | Several organizations or subsidiaries at once, each on its own and all together. | weekly | glance | cockpit:REQ-0019 |  |

### A question out of the blue

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P1-W57 | "Which of our repositories check for X at all?" after an incident elsewhere or a new regulation: find every repository that runs a given rule, and every one that should and does not. | per event | minute |  |  |
| P1-W58 | An acquired company or a migrated organization arrives with hundreds of repositories: what do I have, how is it classified, how far is it from our standard? ⚑ DEC-0049 in part, as P1-W24. | rare | session |  |  |

### First day with the product

| ID | Wish | How often | How fast | Served by | Not served because |
| --- | --- | --- | --- | --- | --- |
| P1-W59 | What do I have: how many repositories, how many report, how many are classified? | rare | glance |  |  |
| P1-W60 | What should I do first, and what does a sensible first policy look like? | rare | session |  |  |
| P1-W61 | What do the words and states mean, exactly, explained where they appear? | rare | glance |  |  |
| P1-W62 | With no policy yet: what are my teams already checking on their own initiative? | rare | minute |  |  |

## What they do not expect from the cockpit

- Writing or editing policies, rules or classifications there; these live in version control and on the code host.
- Blocking a release or a deployment; that is what the repository's own checks and the pipeline do.
- Ticketing, assigning work or tracking remediation tasks; that belongs to the issue tracker.
- A risk register, control catalog or certification workflow; that is a GRC tool.
- Vulnerability findings, licence scans, cost or delivery metrics; other tools own them.
- The organizational chart; at most a pointer to who answers for a repository.
- Making the conversation with a team unnecessary.
