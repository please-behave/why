# Cockpit restructure: target picture

The cockpit is restructured by what people ask instead of by the kind of record. This document is the target: structure, vocabulary, addresses, the order of work. Every issue of the restructure refers to it, and whoever implements one reads it first. It does not repeat what the requirements say in detail; where a requirement and this document differ on structure or vocabulary, that is a defect to report, not a choice.

The document is temporary. It is deleted when stage 4 is complete and the requirements, decisions and persona documents carry everything that holds.

## Status

Updated when a stage or a ledger step completes.

| Part | State |
|---|---|
| Decisions and requirements (section 8) | DEC-0052 and the interface principles are done (please-behave/why#144, please-behave/why#145); the requirements follow with each stage |
| Stage 1: foundation | done (please-behave/cockpit#426 to please-behave/cockpit#429) |
| Stage 2: Overview and Repository | done (please-behave/cockpit#431 to please-behave/cockpit#442, please-behave/cockpit#450, please-behave/cockpit#451) |
| Stage 3: Policies, Rules and Rule Set | done (please-behave/cockpit#453 to please-behave/cockpit#461). Fallbacks that remain: readiness counts on the policies page carry no link; "Who lags" on a Rule Set names no date; the reports with a policy, class or custom property scope stay until stage 4 |
| Stage 4: Evidence, statement, removal of Reports | done (please-behave/cockpit#464 to please-behave/cockpit#476) |
| Ledger steps 1 to 6 | steps 1, 2, 3 and 5 done and released (please-behave/ledger#336 to please-behave/ledger#340, please-behave/ledger#342 to please-behave/ledger#349, please-behave/ledger#354, please-behave/ledger#355); step 6 and the release verdicts of step 4 done and released (please-behave/ledger#358 to please-behave/ledger#361, please-behave/gateway#242, please-behave/gateway#243); the other reads of step 4 done and released (please-behave/ledger#363 to please-behave/ledger#369) |
| Closing round | done (please-behave/cockpit#479 to please-behave/cockpit#487, please-behave/cockpit#489): labels and readable tables, the names under "What changed", the release page from ledger data, Policies as of a day, the versions in use, every unmet outcome in the statement of an organization, and reports that leave out archived repositories as the overview does |

## 1. Why

The cockpit shows correct data on pages that each look sound, and still does not answer the questions people bring to it. Three findings carry the restructure:

1. **The structure follows the records, not the questions.** Seven entries name kinds of data (attestations, releases, deployments, rules, reports). A person with a question ("are we in order", "why is this red", "may this ship") has to know which record holds the answer and assemble it across pages.
2. **History lives apart from its object.** Whether something gets better, since when it fails and what applied on a past day are seven separate reports with their own scope and period controls, instead of parts of the page of the repository, policy or rule they are about.
3. **Pages state facts without a verdict, in words that mix meanings.** "Fail" is shown for a repository that never reported, the same concept has several names, and a number rarely leads to the list it counts.

The persona documents (`P1` to `P5`, 211 wishes) are the yardstick. Held against them, the target structure answers 127 wishes; section 10 says what happens to the rest.

## 2. Target structure

### 2.1 Areas

Five entries in the header, in this order. Nothing else is a top-level entry.

| Area | The question it answers | Pages |
|---|---|---|
| **Overview** | Are we in order, is it getting better, what needs me? | Overview |
| **Repositories** | Which repositories, in which state, since when, and why? | Repository list · Repository · Local checks |
| **Policies** | What is required of whom, from when, and who is excused? | Policies of an organization |
| **Rules** | Which standards exist, who has adopted them, do they earn their place? | Rule Sets and rules list · Rule Set · Rule |
| **Evidence** | What was reported, by whom, for which commit, and what shipped on it? | Runs, Releases, Deployments (three tabs of one list page) · Run · Commit · Release |

Outside the areas: the **statement for a period** (2.7), the **glossary**, **"Where things moved"** (section 5), the scope control, a field **"Go to"** in the header that accepts a repository, a rule, a Rule Set or a release tag and opens its page, and in the footer the setup guide and sign-out.

There is no Reports area, no dashboard map, no activity feed.

### 2.2 The four states of a repository

One state per repository, used in every count, list and history.

| State | Meaning |
|---|---|
| **In order** | Checked, and nothing that is required is open. Without a policy: the latest check passed. |
| **To fix** | A requirement in force is not met, or the latest CI run failed. The reason is always named. |
| **Not checked** | The cockpit cannot say: never set up, no CI run, or the latest commit unchecked for too long. Never counted as in order. |
| **Exempt** | Monitoring is ignored, or it is lenient and thereby keeps a finding from counting. A requirement in force that is not met makes a lenient repository To fix. |

The words Pass, Fail, Warn, Error, Not run and No evidence stay the words for a run and for the result of a rule, and are used for nothing else.

### 2.3 Anatomy of a page

Every page answers in the same order.

| Part | Content | Rule |
|---|---|---|
| **Where** | Breadcrumb, title, links to the code host | The title names the object, never its type. The breadcrumb shows the object hierarchy and never depends on where the viewer came from. |
| **Verdict** | One sentence that states the answer with numbers and "since" | No page without it. It is computed from the same data as the page. |
| **Now** | What is required or wrong; exceptions first, the healthy rest collapsed to a line with a count | Each row gives its reason as a sentence and links to its proof. |
| **Then** | The history of what "Now" shows, with a period control | Starts where the records start and says so ("History starts …"). Dates that change a state appear as markers. |
| **Proof** | The newest records, with a link to the full list filtered to this object | Ten rows at most on the page. |

Rules that hold on every page:

1. A number is a link to the list it counts, with the same filter and the same count.
2. Zero, unknown and not applicable look different: the digit 0, a phrase ("not recorded", "not checked"), or an omission with one sentence that says why. No dash as a filler.
3. One word per concept (section 3), explained once per page in a visible definition line that links to the glossary.
4. A history with fewer than 7 recorded days shows today's distribution and the day the trend will appear, not a line.
5. Every chart has "The same as a table" folded directly under it, reachable and operable by keyboard: one row per week on the page, daily values in the export.
6. Trust is stated in the same place and the same words on every evidence page: who reported, how the sender was authenticated, how many results are verified.
7. A state the product knows gets a designed page: first day, young history, stale list, nothing reported, not found, ledger unavailable, archived.
8. A list that holds its complete data set (Repositories, Rules, Releases, Deployments, the repositories of a Rule Set) sorts on every column, and the order is part of the address. The run list is paged by the ledger: it is filtered, never sorted, and stays newest first.
9. A long list has presets with counts for the frequent questions and, beside them, a free bar of `key:value` pairs and search words. Every filter is a parameter of the address.
10. Every list shows the age of its data and a Refresh button. There is no setting for a refresh interval.
11. Writes are dialogs with validation and a stated consequence: monitoring of a repository (a reason is required for lenient and ignored), binding and unbinding a policy. They are offered only to administrators of the organization.

### 2.4 Paths

The structure is right when these paths need no knowledge of record types.

| From | To | Through |
|---|---|---|
| "Something is wrong" | the cause | Overview → To fix → Repository → requirement row → deciding run → rule |
| An upcoming date | who is not ready | Overview, Coming up → Policies, Coming up → list with "why not ready" → Repository |
| A suspicion about a rule | its definition and effect | Rules → rule → Rule Set |
| Today | a past day, and out | Repository → History → a day → Export for a period → statement |
| A version about to ship | what was shown for it | "Go to" by tag → Release → CI run → Commit |
| An address of the previous cockpit | the page that answers it now | section 5 |

### 2.5 Scope

Scope is a set of repositories chosen by an attribute the code host knows. Each attribute is one parameter of the address, and every link from a page keeps the scope.

| Attribute | Parameter | Available |
|---|---|---|
| Organization | `org` | from stage 1 |
| Mine: repositories the viewer can at least push to | `mine` | from stage 1 |
| Class of a policy | `class` | with ledger step 2: no read serves the repositories of one class before it |
| A custom property of the code host (business unit, product, audit scope) | `prop` | with ledger step 2 |

Teams of the code host are not collected. A custom property "team" serves as a scope with ledger step 2.

**Default.** A viewer who administers an organization starts on all repositories they can see. Everyone else starts on "mine" when that is a real subset of what they can see. A choice is kept in the address and wins over the default.

Object pages have no scope: a repository is its own scope. A history for a scope counts the repositories that belong to it today, also for past days.

### 2.6 Period and day

**Period** is the window of a history: 30 days (default), 90 days, or 400 days, the longest the ledger serves. It is a parameter of the address (`period`) and travels along a path, not across areas. The statement defaults to 90 days and takes two dates.

**Day** shows a page as of the end of one past day (`on`). A bar across the page names the day and leads back to today.

| Page | As of a day |
|---|---|
| Repository | from stage 2. Shows the policies in force with their version and classes, and per requirement the minimum version, the date of its stage, the policy, a waiver and the outcome. The version in use on that day is not recorded, and the page says so. |
| Policies of an organization | with ledger step 4 |
| Overview | not planned. Its trend answers the question. |

"What changed" on the Overview compares with seven days ago. It is not relative to a viewer's last visit.

### 2.7 What reporting means

Three things, none of them an area:

1. **The history of an object**, on its page.
2. **A page as of a day** (2.6).
3. **The statement for a period**: one printable and exportable document for a scope and a period, built from the same blocks as the pages in a fixed order: summary, what was required, how it developed, what was not met and for how long, what could not be judged, exemptions, releases, the rules that ran, what the statement does not contain. It has its own address, is reached through "Export for a period" on the Overview, a repository and a policies page, and leaves names of people out unless they are asked for.

The fixed catalog of computations of DEC-0048 stays on the ledger's side. Only its presentation as separate pages ends. Local checks (hook coverage and reruns across a scope) are a page under Repositories; repository states over time are the second view of the Overview trend.

## 3. Vocabulary

One word per concept, the same on every page. The display terms hold in the cockpit only. The command line, the ledger, their contracts and the documentation keep their terms; the glossary names the product term beside each display term that differs.

| Product term, or the cockpit until now | Display term | Meaning |
|---|---|---|
| Health: Pass, Fail, Warn, Not run | **State**: In order, To fix, Not checked, Exempt | 2.2 |
| Attestation | **Run** | One reported execution of the rules for one commit at one checkpoint. "Attestation" stays the name of the record and of its identifier. |
| Execution point | **Checkpoint**; the value `check` is shown as **CI** | Where a run happens: pre-commit, commit-msg, pre-push, CI, release, deploy. |
| Context | **Variant** | One leg of a matrix build. Each variant reports its own run for the same commit and checkpoint. |
| Owner | **Organization** | |
| Sender | **Reported by** | The authenticated identity that sent a run, a release or a deployment. |
| Agent | Agent, marked "self-reported" | |
| Policy (as a table heading on a repository) | **Requirements** | What a policy requires of this repository. "Policy" stays the name of the document. |
| Stage in force | **Required now**: "required since 3 December" | |
| Announced stage | **Upcoming requirement**: "required from 3 January" | A version of a Rule Set that becomes mandatory on a date. |
| Ready, Not ready | kept, always with the reason | Whether the repository would meet the upcoming requirement today. |
| Bound version | **Uses** 2.1 | The version of the Rule Set the latest CI run used. |
| Minimum version | **Needs** 2.0 or newer | |
| Outcome: Met | Met | |
| Outcome: Outdated | **Version too old** | |
| Outcome: Failing | **Not passed in full** | A sufficient version is used, but not every rule has a verified pass. |
| Outcome: Missing | **Not adopted** | The latest CI run does not use the Rule Set. |
| Outcome: No evidence | **No CI run** | |
| Outcome: Waived | **Waived until** a date | |
| Complete, Incomplete (Rule Set in a run) | **Passed in full**, Not passed in full | |
| Exceptions, Exemptions | **Exemptions**: waiver, lenient, ignored | Every way of being excused. |
| Monitoring: Monitored, Lenient, Ignored | Monitoring: **Full**, Lenient, Ignored | |
| Kind: check, review | check · **deterministic**; review · **judged by a model** | The evidential weight of a result. |
| Verified, Unverified | kept, with "the files that ran match the registered rule" | |
| Error (result of a rule) | Error for one result; **Could not run** in counts and filters | Not a violation. |
| Violation | **Finding**, "open since" | A requirement not met, or a failed check. |
| Hook coverage | **Local checks before push** | The share of pushed commits that have a local run. A gap is never called a bypass. |
| Hook friction | **Local reruns** | Further local runs for a commit after one that did not pass. |
| Push evidence | **Push record** | What the pre-push hook reports about a push. |
| Local rules, Unassigned (groups of a run) | kept | Rules defined in the repository itself; results that name no Rule Set. Neither counts for a requirement. |
| Repositories using, meeting | **Used by**, **Met by** | |
| Holding back most | **Blocked most by** | The member rule that keeps the most repositories from passing in full. |
| Point in time | **As of** a day | |
| (none) | **History starts** | The first day of a history, per history. |
| (none) | **Evidenced in full**, Not evidenced in full, Not knowable | The verdict of a release: whether every Rule Set required on the day of the release was met for exactly its commit. It states what was shown, never that a release may ship. |
| Reports | **Statement for a period** | 2.7 |
| Archived | kept | A retired repository, rule or Rule Set: left out of every count and list unless asked for. |

## 4. Deliberately not carried over

| # | Gone | Reason | What answers the question |
|---|---|---|---|
| 1 | The Reports area and its catalog | A report is a question without a home | The object pages and the statement; the addresses redirect |
| 2 | The repository map with status filter and previews | Does not scale and answers "how many", which a number does better | Four state numbers, each a link to its list |
| 3 | The mixed feed of recent activity | Answers no question of a persona | Evidence, newest first; "What changed" |
| 4 | The refresh interval setting | Nobody should need it | Age of the data and Refresh |
| 5 | Return links that depend on where the viewer came from | Break on a shared address | Breadcrumbs |
| 6 | Health as Pass, Fail, Warn, Not run | "Fail" for a repository that never reported is wrong | The four states with their reason |
| 7 | Releases and Deployments as top-level entries | They are evidence | Tabs of Evidence |
| 8 | Scope kept out of the address | A shared link must show what the sender saw | Scope parameters |
| 9 | A full table beside every chart | Doubles every page | The folded table (2.3, rule 5) |
| 10 | Single reporters and agents listed across a scope | Ranks people | Local checks by kind of reporter and by agent across a scope; by single reporter only within one repository, for viewers with push access to it |
| 11 | Sorting the run list by column | The list is paged | Filters, newest first |

## 5. Address map

Every address of the cockpit until now keeps working. The addresses that the command line prints and CI logs link (cockpit:REQ-0063) are unchanged and are the only form for their pages.

| Page | Address until now | Address from the restructure | Change | Stage |
|---|---|---|---|---|
| Overview | `/` | `/overview` | redirect | 2 |
| Repository list | `/repositories?health=…&monitoring=…&organization=…` | `/repositories?s=…&mon=…&org=…` | parameters renamed, old ones accepted | 2 |
| Repository | `/repositories/detail?repository=…` | `/repositories/<organization>/<name>` | redirect | 2 |
| Local checks | `/reports/hook-coverage`, `/reports/hook-friction` | `/local-checks` | redirect | 2 |
| Repository as of a day | `/reports/point-in-time?repository=…&date=…` | `/repositories/<organization>/<name>?on=<day>` | redirect | 2 |
| Policies | `/organizations/policies?platform=…&host=…&owner=…` | `/policies/<organization>` | redirect | 3 |
| Exemptions | `/reports/exemptions` | `/policies/<organization>` | redirect | 3 |
| Rules | `/rules` | `/rules` | unchanged | 3 |
| **Rule** | `/rules/detail?source=…&path=…&id=…&version=…` | unchanged | **stable** | 3 |
| Rule Set | `/rule-sets/detail?source=…&path=…&id=…&version=…` | unchanged | kept | 3 |
| Rule effectiveness | `/reports/rule-effectiveness` | `/rules` | redirect | 3 |
| Compliance over time | `/reports/compliance` | by scope: `/overview`, `/policies/<organization>`, the repository, the Rule Set | redirect | 2 and 3 |
| Runs | `/attestations` | `/evidence` | redirect, filters kept | 4 |
| Run | `/attestations/<id>` | `/runs/<id>` | redirect | 4 |
| **Commit** | `/commits/detail?repository=…&commit=…` | unchanged | **stable** | 4 |
| Releases | `/releases`, `/releases/repository?repository=…` | `/evidence?tab=releases` (`&repository=…`) | redirect | 4 |
| Release | `/releases/detail?repository=…&version=…` | `/releases/<organization>/<name>/<tag>` | redirect | 4 |
| Deployments | `/deployments` | `/evidence?tab=deployments` | redirect | 4 |
| Violations | `/reports/violations` | `/statement` | redirect | 4 |
| Report catalog | `/reports` | `/moved` | redirect | 4 |
| Statement, glossary, "Where things moved" | none | `/statement`, `/glossary`, `/moved` | new | 4, 1, 4 |

A redirect is added in the stage that builds its target, keeps scope and filters where the target has them, and stays permanently. `/moved` lists this table for viewers.

## 6. Three kinds of data, and the ledger steps

Nothing the ledger stores has to change. Every block of the target structure is one of three kinds:

| Kind | Meaning |
|---|---|
| **Works today** | A read of the ledger serves it. |
| **Needs a ledger read** | The data is stored; only a read is missing. Once the read exists, the block works for the whole recorded past. |
| **Needs new data** | Nothing is collected yet. The block exists only from the release that starts collecting. |

The four stages are built on what works today. A block of the second or third kind is built in its stage in the fallback form of the table below and switches when its ledger step is released. A fallback says in one sentence on the page what it shows instead and why.

| Ledger step | Reads it adds | Blocks it unlocks | Fallback until then |
|---|---|---|---|
| **1** Small reads | the run that decided an outcome · errors apart from failures · the first recorded day per history · intervals of every outcome · a registered policy version whole | "Deciding run" on a requirement · "Could not run" as a column, preset and filter · one history row per requirement on a repository · every outcome in the statement's findings · policy versions of a period, definitions of classes, waivers declared and not yet in effect | "Latest CI run" · one column "Failed or could not run" · the state row and stretches of "not passed in full" · the same · members of classes without definition, waivers in effect only |
| **2** Bounded history scan, then scope on the reads (all visible, mine, class, custom property) | | one trend, one "What changed", one Rules list, one Local checks page and one statement for any scope · custom property as scope · class across organizations | per organization: one line per organization on the Overview, the Rules list and Local checks of one chosen organization, a statement per organization |
| **3** Where a rule failed | | Rule page "Where it fails" with the latest failing run per repository · the run list filtered by rule | failures by organization |
| **4** History, second set | what changed with names · point in time for a scope · the run in force on a past day · adoption over time · release verdicts in a batch | "What changed" naming repositories · Policies as of a day · "the run in force then" · Rule Set "Adoption over time" · "Evidenced in full" in the release and deployment lists and in the statement | how each count moved (one organization) · no date field on Policies · none · adoption as it is today · the check verdict of each release commit; the full verdict on each release page |
| **5** Kept daily counts. Measured with step 2: the compliance, violation and exemption reports over every visible repository take 11 to 13 seconds for 10,000 repositories, whatever the period, so the ledger keeps counts per day. It follows step 2 directly | none new for the cockpit | the trend and the statement for every visible repository within the report budget | the same reads within an interim budget of 15 seconds, softened by the cockpit's cache |
| **6** Across components | the address of the CI run, derived by the gateway from the token it validates; how the sender of a run was authenticated, sent by the gateway | "CI log" on a CI run (new data) | a link to the checks of the commit on the code host |
| later | durations · counts by agent | duration on a rule page · Local checks by agent | left out |

**The output of a failed rule** is new data and needs a product decision first (size, secrets in output, retention, who may read it). Until then a run page states that the cockpit holds the result and not the output.

Three facts every implementer needs:

- A release is judged on its own page by joining what applied to its repository at the end of the release day with the CI run of its commit. The page states two limits: a requirement that started later on that day counts as required, and "verified" is judged against the rules as they are registered today.
- History reads are too slow to run on every page view. The cockpit caches the overview read and histories (stage 2). A history counts the repositories a viewer can see today, so a cached history belongs to one viewer and expires; only the stored intervals behind a closed day never change.
- Rule numbers are served per organization, and each list ends at its top 100, so lists of several organizations are never added up in the cockpit.

## 7. Stages

Each stage leaves a complete, usable cockpit. No stage needs a ledger release.

| Stage | Delivers | After it, a viewer |
|---|---|---|
| **1 Foundation** | Header with the five areas, existing views placed under them unchanged (Reports stays reachable as a sixth entry until stage 4); the entry Policies opens the organizations of the viewer and goes straight to the policies of the only one · scope control with organization and mine, the default by role, scope in the address · the glossary · the folded chart table on the existing charts | reaches every existing page under the new areas, with a scope that carries |
| **2 Overview and Repository** | The four states of 2.2 · caching of the overview read and of histories · Overview: verdict, four state numbers, "What changed", To fix by age, Not checked by reason, Coming up, trend with the views Requirements and Repositories, organizations, classes, local checks · Repository list with presets, filter bar, sorting, the views State and Delivery, archived · Repository page: verdict, Requirements with the classification line, Checks with variants and latest runs, Delivery, History, as of a day, the monitoring dialog · Local checks · the dashboard map and the activity feed end | gets from "something is wrong" to the reason on two pages |
| **3 Policies, Rules and Rule Set** | Policies of an organization: required now, coming up with readiness, exemptions, classes, bindings with the two dialogs, history · Rules: Rule Sets with adoption, rules with presets, search, kind, archived · Rule page: effectiveness per checkpoint, where it fails, why the rule exists, definition with versions · Rule Set page: adoption by version, who lags, stages, members, repositories, history | follows an upcoming date to who is not ready, and a rule to its effect |
| **4 Evidence, statement, removal of Reports** | Evidence with Runs, Releases, Deployments · Run, Commit and Release pages · statement for a period · "Go to" · "Where things moved" · the Reports area and its seven pages end; all redirects of section 5 are in place | finds no page of the previous structure, and every old address still lands |

A shared block (verdict sentence, reason sentence, definition line, trust line, period control, the dialogs) is built with the first page that uses it, never ahead of it. The filter bar (cockpit:REQ-0036) and sorting of complete lists (cockpit:REQ-0018) exist and are reused. The vocabulary of section 3 and the four states arrive with each page as its stage rebuilds it; no stage relabels a page that a later stage replaces. Until stage 4 a page that is not rebuilt yet keeps its previous words, and the glossary names both.

Ledger steps run beside the stages and in their own order. A step that is released before the stage of a block is used when the block is built; a step released later switches the block in a small follow-up.

| Ledger step | Earliest use in the cockpit |
|---|---|
| 1 | stage 2 (repository), stage 3 (rules, policies), stage 4 (statement) |
| 2 | stage 2 (Overview, Local checks), stage 3 (Rules), stage 4 (statement) |
| 3 | stage 3 (rule page), stage 4 (run list) |
| 4 | stage 2 ("What changed"), stage 3 (Policies as of a day, adoption), stage 4 (lists, statement) |
| 6 | stage 4 (run page) |

## 8. Why artifacts that change

Changed before the stage that relies on them. IDs of new artifacts are assigned when they are written.

**Central Why**

| Artifact | Change |
|---|---|
| DEC-0048 | Amended: reports are no third mode of the cockpit. The catalog stays as the ledger's fixed computations; the cockpit presents them on object pages and in one statement. Adoption over time enters the catalog (ledger step 4). |
| Interface principles | Added: the verdict sentence; a number links to its list; zero, unknown and not applicable; a history starts with its records; scope, period and day in the address. "Chart tables" becomes the folded, keyboard-operable table. New display forms: reason sentence, readiness, trust line, definition line. |
| Persona documents | New: `P1` to `P5`. Requirements of the cockpit name the wishes they serve. |

**Cockpit**

| Artifact | Change |
|---|---|
| cockpit:REQ-0015 | Five areas, scope control, "Go to", breadcrumbs |
| cockpit:REQ-0019, cockpit:REQ-0028, cockpit:DEC-0021, cockpit:DEC-0018 | Rewritten as the Overview; the health roll-up becomes the four states; map and activity feed end |
| cockpit:REQ-0033, cockpit:REQ-0042, cockpit:REQ-0048 | Rewritten as the repository page |
| cockpit:REQ-0039, cockpit:REQ-0062 | Repository list: presets, filter bar, sorting, scope |
| cockpit:DEC-0030 | Superseded: scope is part of the address |
| cockpit:REQ-0046, cockpit:REQ-0047, cockpit:REQ-0049 | Rewritten as the Policies area with a header entry; the writes stay |
| cockpit:REQ-0026, cockpit:REQ-0029 | Rules list, rule page, Rule Set page |
| cockpit:REQ-0010, cockpit:REQ-0021, cockpit:REQ-0030, cockpit:REQ-0032, cockpit:REQ-0034, cockpit:REQ-0037 | Evidence with three lists; run, commit and release pages; breadcrumbs replace return links |
| cockpit:REQ-0052 to cockpit:REQ-0061 | Replaced by requirements for the history blocks, the day view, Local checks and the statement. cockpit:REQ-0051 (charts), cockpit:REQ-0057 (JSON) and cockpit:REQ-0058 (print) stay and move with their blocks. |
| cockpit:REQ-0063 | Kept. Extended by the redirect table of section 5. |
| cockpit:REQ-0016, cockpit:REQ-0017, cockpit:REQ-0018, cockpit:REQ-0036, cockpit:DEC-0014, cockpit:DEC-0019, cockpit:DEC-0024, cockpit:DEC-0029 | Unchanged; the restructure relies on them |
| New | One requirement each for: the page anatomy and its states; every shared block; the vocabulary and glossary; scope and its default; the three writes as dialogs; caching |

**Ledger**

| Artifact | Change |
|---|---|
| ledger:API-0002 | Additive per ledger step; the compatibility version of the read contract moves where a response changes shape, and the cockpit release that uses it follows the ledger release |
| New requirements | One per read of steps 1 to 4; the bounded history scan with result equality and a benchmark |
| Unchanged | Everything that governs what is stored. No migration and no backfill for steps 1 to 5. Step 6 adds one nullable column. |

**Gateway:** the address of the CI run and the authentication of the sender of a run, both derived by the gateway (step 6). **Action and command line:** nothing, unless the output of a failed rule is decided.

## 9. Fixed points of design

Decided, so that no issue reopens them:

- The Overview is one opinionated page with a scope. It is not configurable.
- "What changed" covers seven days.
- Default period 30 days on pages, 90 days in the statement. Trend from 7 recorded days.
- "Never set up" is Not checked, not To fix. It stays its own number and its own filter.
- A release page states evidence, not permission.
- Local runs are self-reported and count for no requirement. Only CI runs do.
- Names of people stay out of the statement unless asked for.

## 10. What is not built in the stages

By cluster, with the wishes it concerns. "Next" and "later" are planning and live only here; the persona documents record durably what is served and what is deliberately not.

**Next: after stage 4, each with a home in the structure**

| Cluster | Wishes | Needs |
|---|---|---|
| Blocks waiting for a ledger step (built in their fallback form in the stages) | P1-W03, P1-W05, P1-W14, P2-W14, P3-W12, P3-W17, P3-W19 | ledger steps 2, 3, 4 |
| More of the history: what flipped an outcome, recurrence, time to fix, renewals, readiness over time, new repositories, a trend for "mine", failures by version | P1-W08, P1-W12, P1-W16, P1-W29, P1-W37, P1-W43, P2-W11, P2-W38, P3-W13 | ledger steps 1, 2 and 4, then interface |
| The past as it was: the run an outcome rested on, every change to what applied, classification as it was | P4-W02, P4-W17, P4-W23 | ledger steps 1 and 4; classification history is not collected |
| One page of plain statements: what is guaranteed and what not, where the repository list comes from, retention, who may see and administer, what counts as the same rule | P1-W54, P2-W35, P3-W35, P4-W10, P4-W11, P4-W13, P4-W36 | wording to be agreed; no data |
| Where a rule runs, is skipped or does not apply | P1-W57, P2-W45, P3-W09, P3-W29 | sibling of ledger step 3 |
| Difference between two versions of a Rule Set | P2-W23, P3-W15 | interface on the registrations |
| Lists of repositories that two policies cover differently, and of doubtful classifications | P1-W21, P1-W23 | interface; "doubtful" needs a rule of its own |
| Deployments over a period | P4-W18 | interface on the deployment records |
| Products and environments as scope | P5-W14, P5-W25 | ledger step 2 and a property on the code host |

**Later: real demand, larger or dependent on a decision**

| Cluster | Wishes | Needs |
|---|---|---|
| Digest and alerts | P1-W09, P2-W06, P3-W10, P5-W16 | an outbound channel, subscriptions, a decision. First step: one weekly digest per scope from "What changed". |
| Who answers: owners and teams from the code host | P1-W10, P3-W26, P5-W15 | new data from the code host |
| Breakdown by reporting agent | P1-W48, P2-W42, P2-W44, P3-W07 (durations) | ledger reads marked "later"; the line to figures about people |
| Reports that did not arrive | P2-W48 | rejected reports kept (new data) |
| The output of a failed rule | P2-W09, P3-W18, P3-W25 | the decision of section 11 |
| Single additions | P1-W39, P1-W50, P1-W62, P2-W10, P2-W13, P2-W20, P2-W39, P3-W27 | each a sentence, a column or a link |

Three further roles are later extension stages and are not considered now: the operator of the platform, the evaluator of the product and the recipient without an account. They have no persona documents yet. The architecture has a place for each of their 13 wishes; none needs a new area.

**Open whether at all**

| Cluster | Wishes | Why it is open |
|---|---|---|
| Forecast for repositories that are not integrated, and trying a draft policy | P1-W24, P1-W25, P1-W28, P1-W58, P2-W24, P2-W32, P3-W14, P3-W23 | A vision with a question mark. It runs against DEC-0049, and cheap answers exist: integrate on a branch, announce a stage with a far date, watch the first adopters. |
| Rules mapped to the controls of a standard | P4-W31, P4-W32 | Only the regulated enterprise asks. A table outside the product that cites rule identifiers answers. |
| Targets, comparisons of teams, before and after | P1-W33, P1-W42, P1-W44, P1-W49, P2-W43 | One persona, monthly or rarer; the comparison of teams carries the conflict between overview and surveillance. |
| New measurements: cost in time, stability of model verdicts, orphaned Rule Sets, signed exports | P1-W52, P3-W08, P3-W33, P4-W28 | Each needs data the product does not collect. |
| "Since yesterday" and "since my last visit" | P2-W03 | Needs a stored state per viewer; seven days is decided. |

**Not planned**, with the reason recorded in the persona documents: solved outside the product (P1-W15, P1-W22, P1-W34, P1-W55, P2-W25, P2-W26, P4-W12, P4-W22, P4-W30) and against a decision (P1-W40, P1-W45, P2-W29, P4-W33, P5-W17, P5-W18, P5-W19).

## 11. What stays open

| Open | What depends on it |
|---|---|
| **The agent as consumer** of the read side | Not a page. It runs against DEC-0050 and DEC-0001. |
| **Product-wide terms.** "Run" and "Checkpoint" are display terms of the cockpit. Whether the command line, the ledger and the documentation follow is a separate, later decision. | The glossary carries both until then. |
| **The output of a failed rule** in the ledger | The developer's first question on a failed run; three components; who may read output of a repository they cannot access. The CI log link (step 6) comes first. |
| **Measurements in production**: how often states and outcomes change, how many intervals a year holds, concurrent page views, size and transfer time of the overview read at scale, timings of repository-scope and fleet-scope history reads | Whether daily counts are kept (ledger step 5), and how the caches are sized |
| **The values of the old `health` parameter** mapped to the four states | The redirect of the repository list (section 5); to be taken from the code in stage 2 |
| **Which custom properties are offered as a scope** | The scope control after ledger step 2 |
| **One real auditor reading the statement** before stage 4 | Its sections and their order |
