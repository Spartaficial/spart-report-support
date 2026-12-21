# Analytics: Definitions and Formulas

Every figure SPART-Report shows is computed from stored results by the rules below. No language model is involved.

## Outcomes

One **execution** is one test in one project in one launch. It has one or more **attempts** (Playwright retries).

| Outcome | Meaning                                                                                       |
| ------- | --------------------------------------------------------------------------------------------- |
| passed  | The final attempt had the expected status. A test marked `test.fail()` that fails is "passed" |
| failed  | The final attempt did not have the expected status                                            |
| flaky   | An earlier attempt failed and a later one passed, **within this launch**                      |
| skipped | The test did not run                                                                          |

When a test has several executions in one launch (repeats, or several pipelines), the launch counts the worst: failed, then flaky, then passed, then skipped.

## Time

| Figure                      | Definition                                                                                                        |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Wall-clock time of a launch | From the first run starting to the last run ending                                                                |
| Sum of test times           | Sum of the durations of all attempts. With parallel workers this exceeds wall-clock time                          |
| Step duration (inclusive)   | The step's own duration as Playwright reported it                                                                 |
| Step self time (exclusive)  | Duration minus the time during which at least one child step was open. Overlapping children are not counted twice |
| Call-site totals            | Sum over every call of that site, across tests and workers. Never comparable with wall-clock time                 |

Percentiles of step durations come from a log-bucket histogram with about 2% relative error. Count, sum, minimum and maximum are exact.

## Comparable launches

History compares a launch (on screen: a test run) with earlier launches of the same namespace and environment, and of the same branch when the launch has one. The namespace is the suite's own name, taken from the repository or from the folder of the Playwright config; it is not the project of the service. The report states which rule was used, for example: Test runs of "webshop" in environment "acc" on branch "main". The default depth is 30 launches; `spart-report generate --history-depth <n>`, the setting `depth` of the reporter option `history` and the variable `SPARTA_HISTORY_DEPTH` (read by that option and by the service) change it, from 2 to 100.

Runs on someone's own machine carry the branch git has checked out, so they too are compared per branch. A launch recorded before that, without a branch, is not part of the comparison of a launch that has one.

**What a store keeps of them.** The launches of one namespace, environment and branch are a **series**. Retention by count (`spart-report prune --keep-launches <n>`, and the reporter option `history`, which uses its depth for `n`) keeps the newest `n` launches of every series and deletes older ones, so a history that looks back on `n` launches finds all of them. A launch without a branch is compared with launches of all branches; the newest `n` of those are each among the newest `n` of their own series, so they are kept too. A history never reads more than rows: a launch whose bundle retention has removed (`--keep-bundles`) counts in every figure of this document as before.

## Stability

"Flaky" is reserved for a pass after a retry inside one launch. A test whose result differs between launches is **unstable**.

For one test over the comparable launches:

- **runs**: launches in which it ran and was not skipped.
- **failures**: runs with outcome failed.
- **flaky runs**: runs with outcome flaky.
- **flips**: changes between "failed" and "not failed" from one run to the next.
- **failure rate**: stated only when runs ≥ 5, and always as a 95% Wilson score interval:

```text
p = failures / runs,  z = 1.96
centre = (p + z²/(2·runs)) / (1 + z²/runs)
half   = z · sqrt(p(1−p)/runs + z²/(4·runs²)) / (1 + z²/runs)
interval = [centre − half, centre + half]
```

Below 5 runs the report says "not enough data" and shows no percentage. No single stability score is computed; a score would hide the sample size.

Ranking of unstable tests: by changes of outcome, then by the lower bound of the interval, then by failures. The changes of outcome are the flips plus the flaky runs: a flaky run failed and then passed within its launch. A test that is flaky in every launch is therefore unstable, and ranks above a test that always fails.

Limit: without the same commit on both sides, a change of result between launches can be a real fix or a real regression. The report cannot tell these apart and does not call them flaky.

**Flaky commits.** Where two or more of the compared launches are of the same commit, the code was the same, and a test that failed in one of them and did not fail in another was flaky on that commit:

```text
for every commit that at least one compared launch names:
    failed    = the test failed in a launch of that commit
    notFailed = the test passed, or passed after a retry, in a launch of that commit
flaky commits = the number of commits for which both hold
```

A launch in which the test did not run or was skipped says nothing about its commit. A launch without a known commit is left out. The report shows the count per test where at least two compared launches share a commit; without that it would be zero for every test.

Limit: the same commit is not the same environment. A test that fails on one commit because a service it calls was down is counted as flaky on that commit, which is what a reader of the test would call it, but the cause is not in the test.

## New and resolved failures

Compared with the most recent earlier comparable launch in which the test ran and was not skipped:

- **new failure**: failed now, passed or flaky then.
- **resolved**: passed or flaky now, failed then.

**Failing N runs.** For every test that failed in the current launch: the number of comparable launches in a row, ending with the current one, in which it failed. A launch in which the test did not run or was skipped neither counts nor ends the streak. Shown from two runs on, and only for a failure that is not new.

Limit: the count looks back over the compared launches only (30 unless told otherwise). When none of them ended the streak and as many launches were compared as were asked for, the figure is shown as "failing 30+ runs": the test may have been failing for longer.

**Per launch.** The same two counts are made for every compared launch, each against what came before it, and drawn as trend lines in History → Test runs:

- **new failures** of a launch: tests that failed in it and passed, at once or after a retry, in the most recent earlier compared launch in which they ran and were not skipped.
- **fixed** in a launch: tests that failed in that earlier launch and do not fail in this one.

The oldest compared launch has nothing before it and gets neither count. A test that ran for the first time in a launch is neither new nor fixed there. For the launch of the report, the new failures counted this way are the ones the report lists.

**Retries** of a launch: the attempts beyond the first, added up over its tests. A test that failed twice and then passed adds two; so does a test that failed three times with two retries allowed.

## Trends of one test and of one call site

A report generated with history carries, for every one of its tests that has a duration in at least two compared launches, the outcome and the duration per launch. The duration of a test in a launch is all its attempts added up; where a test ran more than once in a launch (several pipelines, repeats), it is the median, and the outcome is the worst. A launch in which the test was skipped or did not run has no duration.

For every call site of the report that was called in at least two compared launches it carries the mean duration of one call per launch:

```text
mean of a launch = sum of the durations of every call of the site in that launch / number of those calls
```

over every worker and every project. Both are read by the viewer when a reader opens a test or a call site, from data files of their own.

## Comparing two launches

`spart-report query compare <base> <head>`, the MCP tool `compare_launches`, the service's API and the Compare tab of a report all use the same rules. A report compares its own launch (the head) with each earlier comparable launch (the base); the command line compares any two.

| List              | A test, call site or polling step is in it when                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Newly failing     | The test failed in the head and ran without failing in the base (passed or flaky)                                               |
| Fixed             | The test failed in the base and ran without failing in the head                                                                 |
| Added, removed    | The test ran in only one of the two                                                                                             |
| Slower tests      | The test passed in both, and took more than 25% longer and at least 200 ms longer                                               |
| Slower call sites | The mean time of one call grew by more than 25%, and the growth times the calls in the head is at least 200 ms. In reports only |
| More polling      | The attempts of a polling step, added up over the launch, grew by more than 25% and by at least 5                               |

- Several executions of a test in one launch (repeats, several pipelines) count as their worst outcome and the median of their durations.
- A test that was skipped on either side is not compared: its failure in the head is not called new.
- Unlike the duration regressions below, this compares two launches and nothing else, so one unusually fast or slow launch shows. Regressions against a baseline of several launches are the steadier figure.
- A report keeps at most 50 entries of each list and the number there were; the lists are ordered by how much changed.

## Categories of failures

Every test that failed or was flaky is in exactly one category. What a rule looks at: the message of the first error of the last failing attempt (the error that also decides the cluster of the test), how that attempt ended, and the title, project and tags of the test. A test goes to the first rule it matches; rules with one `id` are one category.

Without rules of the run, three built-in categories apply, in this order:

| Category    | A test is in it when                                                                                                       |
| ----------- | -------------------------------------------------------------------------------------------------------------------------- |
| Timeout     | The failing attempt ended as `timedOut`, or its message says `Timeout 30000ms exceeded` or `timeout of 30000ms exceeded`   |
| Assertion   | A line of the message begins with `expect(` or `expect.…(`, also after `Error: ` and after `Timed out 5000ms waiting for ` |
| Other error | Neither, including a failure without a message                                                                             |

They read only text and statuses Playwright itself writes. An `expect` that waited for its condition and gave up is an assertion; a `toPass` or `expect.poll` that ran out of time is a timeout.

## Causes of failures

A hundred failed tests are seldom a hundred problems. A **cause** is the failed and flaky tests whose error has the same **shape** and was raised at the same **place** in the code. A cause never takes the place of the exact errors: it lists them. Causes are worked out when a report is built, from what a run stored, so results from before they existed get them too.

**The error that counts** is the one that decides the exact error of a test: the first error of its last attempt that left one.

**The shape** is that message up to Playwright's call log, with these parts replaced by a mark, in this order and nothing else:

| Mark         | What it stands for                                                                                   |
| ------------ | ---------------------------------------------------------------------------------------------------- |
| `<time>`     | A date with a time as ISO 8601 writes it                                                             |
| `<uuid>`     | A UUID                                                                                               |
| `<hex>`      | A number written as `0x…`, or eight and more hexadecimal digits with a letter and a digit among them |
| `<origin>`   | Scheme, host and port of a web address. Its path stays: it says what was asked for                   |
| `<query>`    | What follows the question mark of an address                                                         |
| `<host>`     | An IPv4 address with or without a port; `localhost` with a port                                      |
| `<file>`     | A source file with its line, and column when given                                                   |
| `<duration>` | A number with `ms`, `s`, `sec`, `min` and their long forms                                           |
| `<number>`   | A whole number of five digits or more                                                                |
| `<text>`     | A text of up to 200 characters in quotes                                                             |

What is never replaced:

- A whole number of up to four digits. A status code tells causes apart: at one place, thirty tests that got 503 and two that got 404 are two causes.
- Quoted text on a line that begins with `Expected` or `Received`, and on a line of a diff (`- ` or `+ `). The other marks apply there too.
- The kind of error, the method and the matcher (`TimeoutError: locator.click`, `toBe`): they are plain text of the message.
- A message that is one quoted text and nothing else. That is what a test leaves that throws a text and not an error (`throw "payment failed"`). The text stays, with the other rules applied inside it: taken out, every thrown text would be the same shape, `<text>`.

**The place** is found in this order:

1. `step`: the innermost step that carries the error. Playwright gives an error to the step it was raised in and to every step around it, so the way down along steps with this error ends where it was raised. A step is named by its category and source location, as a call site is.
2. `unfinished`: when no step carries the error, the innermost step that never ended. This is the case of a test that ran out of time: Playwright writes one message for it ("Test timeout of 30000ms exceeded."), gives it to no step, and reports no end for the steps that were open. The step it was waiting in is the place.
3. `location`: when neither says anything, where the error itself says it was thrown.
4. When the error that counts has no place by these three, the first later error of the same attempt that has one gives it, by its step or else its location. A test that runs out of time in `page.click` leaves two errors: "Test timeout of 30000ms exceeded.", with no step and no location, and "page.click: Test timeout of 30000ms exceeded.", in the step of the click and at its line. The shape stays that of the first; the place is that of the click.

**When failures are one cause.** When shape and place are both equal. In two cases a failure joins only the tests of its own exact error: when no place was found, and when its message was longer than the 8,000 characters that are stored, since two such messages may differ where they were cut.

This is on purpose the careful side. A cause that holds too little shows as two causes at one place, which a reader sees. A cause that holds too much hides a failure that needs work of its own; Sentry measured that in 8% of the groups of its first algorithm and calls it the worse of the two ([Sentry](https://blog.sentry.io/enhancing-issue-grouping)).

A cause can also be narrower than an exact error. Three tests that ran out of time in two different steps are one exact error and two causes; each cause names that exact error with its own number of tests.

**Order.** Causes with the most tests first. Within a cause, the test that failed nearest the surface (the fewest steps around the place), then the earliest: the one worth opening first.

**The rules are a contract.** Changing one sorts existing failures into other causes. The list and the way the place is found have a version (`CAUSE_RULES`, now 3), which a report carries as `causeRules`. Version 2 keeps a thrown text. Version 3 takes the place of an error that has none from a later error of the attempt. The key of every cause changes with the version, since the version is part of the key.

## Duration regressions

For a test: the current duration, when the test passed, against its durations in earlier launches where it passed. For a call site: the mean duration per call in the current launch against the mean per earlier launch.

```text
baseline = median(earlier values)            (at least 5 values required)
spread   = 1.4826 · median(|value − baseline|)
regression when  current > baseline + max(3·spread, 0.25·baseline, floor)
floor = 200 ms for tests, 50 ms for call sites
```

All three margins must be exceeded: three scaled median absolute deviations (so a noisy test needs a larger change), 25% of the baseline, and an absolute floor (so fast operations do not alarm on jitter).

## Polling

| Figure                           | Definition                                                                                                                    |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Attempts, confidence `exact`     | `expect.poll`: number of inner matcher steps                                                                                  |
| Attempts, confidence `high`      | `toPass`: every attempt ends at a failed child, starts at the same call site, and failed attempts are prefixes of the longest |
| Attempts, confidence `low`       | A repeating pattern exists but those checks fail. Shown as "about N"                                                          |
| No attempt count                 | `toPass` reported no steps, or no consistent boundary exists                                                                  |
| Distinct results                 | Number of results of the polling operation, as defined below                                                                  |
| More polling (launch comparison) | Total attempts of a polling step grew by more than 25% and by at least 5                                                      |

Polling attempts are never counted as retries.

### The results of a polling operation

One definition for the report, `spart-report query polls`, the agent tool `get_poll_summary` and the list of polling operations in Performance.

**A result** (a state) is a distinct outcome of one call site directly under the polling step: one variant of that step, with everything below it. Two occurrences are the same result when they did the same, returned the same error and attached the same contents, after normalisation.

**Which call site.** The one with the most distinct outcomes; of several with as many, the one that began first. Unless every occurrence of that site had another outcome, which tells no states apart, and another site that ran once per attempt (as often as the attempt count says, or as often as the first site when there is no count) has at least two outcomes and fewer outcomes than occurrences: then that site (of several, the one with the most outcomes), and a note says which was taken and why. A site that ran fewer than three times is never set aside this way. In practice: with a normalisation rule the callback's own step; without one, when every payload differs, the assertion on what the callback returned.

**Count, first, last.** How many occurrences had the result, and the position of the first and the last of them among the occurrences, in the order they ended. Positions count from 0 in data and from 1 on screen.

**Runs and times.** The results in order, as stretches of occurrences in a row with one result, each with the earliest start and the latest end of its occurrences, in ms from the start of the attempt. They are read from the group as stored, or worked out from the steps when a site ran sixteen times or fewer and was kept step by step. A result's own times are the earliest start and the latest end over its runs. More than 256 runs are the first 128 and the last 128, with what lies between counted; the times of a result then come from what the group stores per outcome, and are absent for a group with more than 256 outcomes. Results written before runs were stored have no times: the order is that of the stored sequence, in which the steps began, and the summary says `timing: "none"`.

**The name of a result.** Tried for 2 to 12 results, in this order:

1. _A field of a payload._ For each attachment that every result has, by name and by position among those of that name, with a JSON content type and not the same content everywhere: the first raw payload of each result is taken apart into its fields. Left out are the fields a normalisation rule masks, with everything below them, and the fields that differ between the first and the last raw payload of one result. When exactly one field then differs between the results, and its value is different for every result, the values are the names, cut at 48 characters. The first attachment for which this holds is taken. A payload of more than 200,000 characters is not taken apart, and a value nested deeper than 64 levels counts as one field.
2. _The received value._ When every result but at most one carries an error with a `Received:` line, and those lines all differ: `received <value>`, and `passed` for the result without an error.
3. _A number._ `Result 1`, `Result 2` and so on, in the order the results were first seen, with a note that says so.

**Failed.** A result is marked failed when its own step carries an error. Whether the attempt it was observed in went on is not said by this: for a callback's step that returns a value, the error is on the assertion after it.

**Raw payloads.** Per attachment name under the results: how many raw payloads were kept and how many discarded, the rule, and the fields that rule leaves out. The attachments of the first 50 results are read.

**Duration per attempt.** The statistics of the group under the polling step that took the most time in all: for a callback with steps, the callback's own step. The summary names the step.

## Quality gates

Evaluated by `spart-report gate`; the only feature that sets a failing exit code.

| Rule                           | Passes when                                                                                                                                                                                                 |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `requireComplete` (default on) | Every run finished, was reported without degradation, and its results were read in full; no error outside any test (a test file that could not be loaded, a run that found no tests); at least one test ran |
| `maxFailures`                  | failed − known issues ≤ limit                                                                                                                                                                               |
| `minPassRate`                  | (passed + flaky) / (tests − skipped − known issues) ≥ limit                                                                                                                                                 |
| `maxFlaky`                     | flaky ≤ limit                                                                                                                                                                                               |
| `maxNewFailures`               | new failures − known issues ≤ limit. Fails with an explanation when there is no history                                                                                                                     |
| `minTests`                     | tests − skipped ≥ limit                                                                                                                                                                                     |
| `maxWallMs`                    | wall-clock time ≤ limit                                                                                                                                                                                     |

A **known issue** entry excludes matching failures until its expiry date. An entry with no matching condition, or with an invalid pattern, matches nothing.
