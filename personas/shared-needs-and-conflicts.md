# What several personas share, and where their wishes conflict

Read with the five persona documents; the [README](README.md) explains them. The shared needs say what every page has to carry. The conflicts are not resolved here: a decision that settles one cites the wishes on both sides.

## What several personas share


1. **One answer to "what applies to this repository, and is it met".** Every persona asks it: P1 for the fleet (P1-W19), P2 for their own (P2-W21, P2-W22), P3 for their set (P3-W22), P4 for a past date (P4-W01), P5 for one commit (P5-W02). It has to be the same answer in the same words everywhere, with the same reason attached: classification, policy, Rule Set, version, date.
2. **From the total to the single piece of evidence and back.** P1 descends from a count to a repository, P4 from a period to one result, P3 from a failure rate to one output; P2 and P5 start at the bottom and want to see the context above. No level may be a dead end.
3. **Where a result comes from and how much it is worth.** Who reported it, whether it matches what was registered, whether it is reproducible or a judgement, whether it is a violation or a failure to check (P1-W18, P1-W50, P2-W12, P2-W19, P3-W17, P4-W07 to P4-W09, P5-W05, P5-W06). Visible everywhere, in the same form, without having to ask.
4. **Time in three directions.** Since when (P1-W11, P4-W15), what was true then (P4-W01, P5-W23), what will be true on a date (P1-W31, P2-W05, P3-W22, P5-W09).
5. **Freshness and blind spots.** Whether the picture is current and complete, and "unknown" never shown as "fine" or as zero (P1-W04, P2-W48, P4-W13, P4-W14).
6. **"Mine" first.** Each persona has a natural scope (organization, team, set, audit scope, product) and wants to start there, not at everything (P1-W56, P2-W01, P3-W01, P4-W33, P5-W25).
7. **What changed since I last looked.** (P1-W03, P2-W03, P3-W10, P5-W08.)
8. **Links that hold.** A link shows the recipient the same thing, now and later (P1-W17, P2-W52, P3-W32, P4-W26, P5-W12).
9. **Being told instead of looking.** (P1-W09, P2-W06, P3-W10, P5-W16.) This decides how much the pages for the daily glance must carry at all.
10. **Taking it out.** Print, document, data (P1-W41, P1-W46, P2-W40, P4-W24, P4-W25).
11. **Words explained where they stand.** Nobody reads the manual first; the rarest visitors (P4, P5) need it most (P1-W61, P2-W51, P4-W34, P5-W24).
12. **Who to talk to.** The cockpit ends in a conversation between people: owner to team (P1-W10), developer to rule author (P2-W15), author to users (P3-W26), approver to team (P5-W15).
13. **Exceptions in the open.** Reason, approver, end, for everyone who sees the repository (P1-W35, P2-W27, P3-W27, P4-W16, P5-W03).
14. **The forecast for what is not integrated yet.** P1-W24, P1-W25, P1-W58, P2-W32 and, as its sibling, P3-W14: the same wish from three sides.

## Where their wishes conflict


1. **One verdict or the full weight.** P5 wants yes or no in a glance (P5-W01), P1 one number for the board (P1-W41). P4 and the product's own principle of evidential weight say that a single green overstates what an AI judgement or an unverified result establishes (P4-W08, P4-W09). Any summary has to say what it rests on without becoming unreadable.
2. **The present or the record.** P2 wants "I fixed it, it is green" at once (P2-W17), and a late registration may repair a past result. P4 and P1 want yesterday's answer to stay yesterday's (P4-W37, P1-W47), and P5 wants what they saw when they signed (P5-W23).
3. **Overview or surveillance.** P1 wants rankings of teams and the long-standing offenders (P1-W16, P1-W42); the team lead wants figures per agent and per attempt (P2-W39, P2-W44). Developers, and in many countries their representatives, read the same figures as performance monitoring of people (P2 does not expect a productivity score). The line between a repository's state and a person's conduct has to be drawn deliberately.
4. **See everything or see by relationship.** P1 needs the whole organization, P3 needs results from repositories they have no access to (P3-W18, P3-W19), P4 needs a scope without being a collaborator (P4-W33). Teams expect that outputs of their private repositories are not readable by everyone who happens to own a rule.
5. **A quiet picture or an honest one.** P2 wants no red that they cannot act on (P2-W14, P2-W30), which pushes toward exceptions and leniency. P1 and P4 want every exception to hurt a little and stay visible (P1-W37, P1-W39). P3 wants failures visible because they are the signal (P3-W04). A picture that is always red is ignored; one that is easily made green is worthless.
6. **Exceptions quick or reviewed.** P2 and P1 would like to ask for and grant an exception where they see the problem (P2-W29, P1-W40). P4 wants every exception to pass a review with history, which is what declaring them in version control gives (DEC-0046).
7. **Summary first or detail first.** P1 and P5 start from the aggregate and rarely descend; P2 and P3 start at one result and need output, file and line. The same page cannot open on both; a shared entry page serves one of them badly, and the one-person organization is all of them within an hour.
8. **Prepared answers or my own question.** P1 and P4 want to cut the data their own way (P1-W45, P4-W23). Comparability over time, and for recipients outside the organization, needs fixed definitions that do not change with whoever built the view.
9. **Inform or enforce.** P5 wants the decision recorded, an override with a reason, even the pipeline stopped (P5-W17 to P5-W19); P1 will ask the same once a policy exists. The product's stated position (DEC-0050) is that only a repository's own rules block and everything else is information for people. The wish is real; the place for it may be elsewhere.
10. **Forecast or restraint.** The forecast for a repository that is not integrated (P1-W24, P2-W32, P3-W14) is among the most valuable answers for a rollout, and it is exactly the step the product has so far declined (DEC-0049): running rules against code that did not ask for it. Between "not ready, reason unknown" and "would fail these three rules" lies the difference in usefulness.
11. **Pushed or pulled.** P2 wants a message in their channel now, P1 a weekly digest, P5 a ping when a version becomes ready, P4 nothing at all. Whatever is pushed changes what the pages must show; whatever is not pushed must be findable in a glance.
12. **Built for the enterprise or for one person.** Separate entries per role, scopes, delegation and thousands of rows serve the regulated enterprise. The one-person organization has seven repositories, is every persona at once and wants one page that answers P1-W01, P2-W02 and P5-W01 together, without role switches or empty report shells.
13. **Stable for the rare visitor or dense for the daily one.** P4, and P5 on a quiet product, come seldom and need explanation and guidance on every page (P4-W35). P2 and P3 come daily and want density, shortcuts and nothing explained twice.
