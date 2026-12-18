# Interface principles

[DEC-0026](../why/decisions/DEC-0026.yaml) applies these principles to Please Behave web surfaces, including the cockpit and the documentation site.

1. **Purpose.** State the question each view answers in the view's requirement. Show the information needed to answer it in the view.
2. **Exceptions.** Put exceptions ahead of healthy states. Give healthy states subdued visual treatment.
3. **Records and summaries.** Give each record one row in a table and present summaries as widgets. Keep cells that identify a record on one line.
4. **Density and targets.** Use compact spacing by default and increase spacing around controls for coarse pointers. Give every interactive target a width and height of at least 24 CSS pixels.
5. **Hierarchy.** Give each region one visually primary element. Put links on names and use muted text for secondary content and zero counts. Use the [interface palette](palette.md) for text, links, focus and surfaces.
6. **Display forms.** Follow the [display forms](#display-forms).
7. **Previews.** Make all information and navigation available without hover, including when details appear in a preview. Keep a preview that contains links open while the pointer is over it or keyboard focus is inside it.
8. **Shared components.** Implement each recurring element as one shared component and use its styling consistently across views.
9. **Review.** Review each interface change on the component repository's review sheet before and after the change, and record both sets of measurements in the commit message body. For the cockpit, use the [cockpit preview review sheet tracked in issue 116](https://github.com/please-behave/cockpit/issues/116).
10. **Verdict.** State the answer of a page in one sentence with its numbers and since when it holds, above everything else. Compute it from the same data as the page.
11. **Numbers lead to their list.** Make a count a link to the list it counts, with the same filter and the same count. Where no such list can be served, show the count as plain text and say what it counts.
12. **Zero, unknown, not applicable.** Show them differently: the digit `0`, a phrase such as `not recorded` or `not checked`, or an omission with one sentence that says why. Never fill a gap with a dash.
13. **Histories.** Start a history where its records start and state that day. Draw nothing before it. With fewer than seven recorded days, show the distribution of today and the day from which the trend appears.
14. **State in the address.** Keep scope, period, day, filters and sort order in the address, so that a shared link shows what its sender saw.

## Display forms

- **Outcomes.** Show each verdict, status or verification result as a distinct symbol and a visible text label, both in the corresponding [status color](palette.md#status-tokens). Leave both unframed.
- **Outcome wording.** Use exactly one label per outcome. Use `Pass`, `Warn`, `Fail`, `Error`, `Not run` and `No evidence` for a run and for the result of a rule, and for nothing else, with the same wording and capitalization in every view, popup and count. Convert API outcome values to these labels before display.
- **Repository states.** Give a repository exactly one of `In order`, `To fix`, `Not checked` and `Exempt`, shown as an outcome in the [status color](palette.md#status-tokens) `status-passed`, `status-failed`, `status-not-run` and `status-allowed` in that order. Show the reason with every state other than `In order`.
- **Reason sentence.** Give the reason of a row that is not in order as one sentence that names the object, what is wrong and the numbers, such as `Version too old: uses 1.2, needs 1.5 or newer`.
- **Readiness.** For a requirement that starts on a date, show `Ready` or `Not ready` with the reason, and for a group the two counts.
- **Counts.** Show outcome counts as `<number> <outcome label>`, such as `1 Warn` or `3 Not run`. Use the same label for every count without inflecting it.
- **Row classifications.** Show a rule kind, blocking state or other row classification in a tinted rectangle with a small corner radius.
- **Object references.** Show references such as a Rule Set or a repository on the dashboard map as fully rounded capsules that link to the referenced object. In a table heading, make the object's name the heading link and omit the capsule.
- **Repository references.** If the group's heading names the repository's organization, show only the repository name. Everywhere else, show `organization/repository` on one line. In both forms, link the repository name to the repository.
- **Emphasis.** Use semibold only for table column headers, region and section headings, the current navigation segment and outcome labels. Use regular weight for table cell text, links, control labels and control values unless they serve one of those roles.
- **Popups.** Use a popup only to add information the view does not already show, such as the full value of truncated text or the exact time of a relative one. Never put an explanation a viewer needs to understand the view only in a popup. Omit repeated visible text.
- **Definition line.** Explain each term a page introduces once, in one visible line that links to the glossary.
- **Trust line.** On an evidence page, state in one place and in the same words who reported, how the sender was authenticated and how many results are verified.
- **Times.** Show timestamps relative to now, for example `4 days ago`. Show the exact time in the viewer's local time zone in a popup that follows the popup rule, in accordance with [DEC-0027](../why/decisions/DEC-0027.yaml). Label the time when the system received a fact `Reported` in every view.
- **Dates.** A calendar date without a time of day, such as the day a policy stage takes effect or a waiver expires, is not a timestamp: "Times" does not apply to it. Show the full date in the viewer's locale. Add its distance from today in whole days in a popup that follows the popup rule: `today`, `tomorrow`, `yesterday`, `in 16 days` for a future date and `16 days ago` for a past date. Compare the day in the time zone in which the date is defined, which is UTC for policy stages and waivers under [DEC-0046](../why/decisions/DEC-0046.yaml) and for report days under [DEC-0048](../why/decisions/DEC-0048.yaml). Keep the date on one line.
- **Report dates.** In histories, charts, chart tables and the statement for a period, show every date and the period in full in the viewer's locale and omit the distance from today: they compare days with each other, not with the moment they are read. A chart axis may shorten a date, such as `17 Dec`, when the period and the chart table show it in full.
- **Versions.** Wherever a Rule Set or rule name appears, append its version, when available, in the form `Name · major.minor`. Use the middle dot as the separator and omit any version prefix. Display release versions exactly as reported, as free text.
- **Line breaks.** Keep a number on one line with the word or unit that belongs to it: a count with its label, a version with its name where they appear together, a duration or size with its unit and a date in full. Let text break only between such units, for example by joining them with non-breaking spaces or wrapping them in a no-wrap span. Correct: `…until 2027-01-01: 7 ready,` / `9 not ready`. Incorrect: `…until 2027-01-01: 7` / `ready, 9 not ready`.
- **Separators.** Use a middle dot only between two pieces of information in a row. Omit it after the last item.
- **Time series.** Show a quantity per day as a line, or as a stacked area when the parts add up to a whole. Draw one series per outcome or category in its [status color](palette.md#status-tokens) or palette token, label the axes and mark the forecast part of the period distinctly from the recorded part.
- **Ranked bars.** Show a ranking, such as rules by failures, as horizontal bars sorted by value in descending order. Put the label at the start of each bar and the number at its end, link the label to the object where one exists, and use one palette token for all bars unless a bar carries an outcome.
- **Interval timeline.** Show when a state held as horizontal segments on a shared time axis, one row per object and one segment per interval, in the status or palette token of the state. Draw an open interval to the end of the period and a forecast interval distinctly from a recorded one.
- **Chart tables.** Give every chart its data as a table folded directly under it, closed by default and opened and operated by keyboard, so that no value depends on color or hover. On a page, show one row per week for a time series; carry one row per day in the export and in print. Give a chart a title that states the question it answers.
