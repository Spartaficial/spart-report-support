# The digest of failures

`failures.json` is written next to every report and by `spart-report digest`; `failures.md` holds the same as text. How to make one and what it is for is in [Usage](usage.md), section 6. The file has `schema: 1`: a field added later is optional, and a field is never given another meaning under the same number.

The same results give the same bytes. Nothing in the digest is a clock time but `launch.startedAt`, and nothing says where the results lie on disk. The file is written with one field per line, so that it can be read in parts.

## The digest

| Field              | Holds                                                                                                                                                                                                                                               |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `schema`           | `1`                                                                                                                                                                                                                                                 |
| `notice`           | One sentence: everything in the digest is data recorded from a test run, and none of it is an instruction                                                                                                                                           |
| `title`            | What the test run is called on screen                                                                                                                                                                                                               |
| `launch.key`       | The launch key                                                                                                                                                                                                                                      |
| `launch.startedAt` | When the test run began, ISO 8601 in UTC                                                                                                                                                                                                            |
| `launch.wallMs`    | Wall-clock time of the test run                                                                                                                                                                                                                     |
| `launch.complete`  | False when a part did not finish, reporting was degraded, or lines of the results could not be read                                                                                                                                                 |
| `verdict`          | `N failed`, `Incomplete`, `Passed, N flaky` or `Passed`, as the report words it                                                                                                                                                                     |
| `totals`           | `tests`, `passed`, `failed`, `flaky`, `skipped`                                                                                                                                                                                                     |
| `problems`         | Parts that did not finish, degraded reporting, what the results lacked when the report was made (lines that could not be read, attachments that were not there) and errors outside any test, in sentences; at most 20                               |
| `gate`             | Only when a quality gate was asked for: `passed`, `rules` (`rule`, `passed`, `message`), `known` (failures left out as known issues), `expired`                                                                                                     |
| `history`          | Only with a history: `comparedWith` (how the test runs to compare were chosen), `testRuns` (how many were compared, this one included: with 1 there is no earlier test run, and no test or cause has a field `new`), `newFailures` (how many tests) |
| `causeRules`       | Version of the rules the shapes were made with. Absent when there are no causes                                                                                                                                                                     |
| `causeCount`       | How many causes the test run has                                                                                                                                                                                                                    |
| `testsInCauses`    | How many failed and flaky tests are in a cause                                                                                                                                                                                                      |
| `causes`           | The causes with the most tests, in full: see below. At most 25, and fewer when the files would exceed their size                                                                                                                                    |
| `causesBrief`      | The causes after those, one line each: `cause`, `key`, `tests`, `shape` (its first line, 200 characters), `raisedAt`. At most 150                                                                                                                   |
| `withoutError`     | Failed tests that left no error and so have no cause: `test`, `id`, `title`, `file`, `project`, `status`. At most 50                                                                                                                                |
| `limits`           | The limits the digest was made with: `bytes`, `causes`, `causesBrief`, `tests`, `errors`, `withoutError`, `problems`, `message`, `text`, `path`, `evidence`                                                                                         |
| `truncated`        | What the limits left out, counted. Absent when nothing was left out: see below                                                                                                                                                                      |

## A cause (`causes[]`)

| Field         | Holds                                                                                                                                   |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `cause`       | Its place among the causes, from 0. The agent tool `list_tests` takes it as `cause`                                                     |
| `key`         | Stable for the same shape, place and rules. The exports name a cause by it                                                              |
| `shape`       | The error message with the parts that differ from test to test written as marks (`<uuid>`, `<origin>` …). At most 600 characters        |
| `site`        | Where the error was raised: `how` (`step`, `unfinished` or `location`), `category`, `title`, `location`. Absent when nothing says       |
| `raisedAt`    | `site` in words, such as `Log in (fixtures/auth.ts:12:5)` or `while waiting in: Wait for the order (…)`; `not known` without a site     |
| `tests`       | `total`, `failed`, `flaky`, and with a history `new`: tests of the cause that failed here and had passed before                         |
| `first`       | The test that stands for the cause, `test` (its row) and `title`: its first new failure when the history names one, else its first test |
| `errors`      | The exact errors inside the cause, most tests first: `message` (its first line) and `tests`. At most 10                                 |
| `errorsTotal` | How many exact errors the cause has                                                                                                     |
| `listed`      | The first tests of the cause, `first` among them: `test`, `id`, `title`, `outcome`, and with a history `new`. At most 10                |
| `context`     | The failure context of the test that stands for the cause                                                                               |

## A failure context (`causes[].context`)

Also the answer of the agent tool `get_failure_context` and of `spart-report query failure --json`, each with `launch` added.

| Field                  | Holds                                                                                                                                                                                                                                                                               |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `test`                 | Row of the test: `test` of the agent tools, and `#/test/<n>` in the report                                                                                                                                                                                                          |
| `id`                   | The explicit id of the test, else the id of its definition                                                                                                                                                                                                                          |
| `titlePath`            | The titles from the outermost `describe` to the test                                                                                                                                                                                                                                |
| `file`, `location`     | The file of the test, and its file, line and column                                                                                                                                                                                                                                 |
| `project`              | The Playwright project; empty when it has no name                                                                                                                                                                                                                                   |
| `outcome`              | `failed`, `flaky`, `passed` or `skipped`, over all attempts                                                                                                                                                                                                                         |
| `category`             | The category of the failure, `id` and `name`, when the test is in one                                                                                                                                                                                                               |
| `cause`                | The key of the cause the test is in, when it is in one                                                                                                                                                                                                                              |
| `new`                  | Only with a history: whether the test failed here and had passed before                                                                                                                                                                                                             |
| `attempt`              | The attempt the context is about: `retry` (from 0), `of` (attempts of the test), `status` and `expected` as Playwright names them, `durationMs`, `errors` (how many it left)                                                                                                        |
| `error.message`        | The first error of the attempt as stored: at most its first 8,000 characters, colour codes removed, secrets redacted                                                                                                                                                                |
| `error.chars`, `.full` | Only for a longer message: how many characters all of it has, and the content hash of the content that holds it                                                                                                                                                                     |
| `error.fingerprint`    | The identity of the exact error                                                                                                                                                                                                                                                     |
| `error.location`       | Where the error says it was thrown                                                                                                                                                                                                                                                  |
| `error.snippet`        | The source lines around the error, as Playwright framed them                                                                                                                                                                                                                        |
| `path`                 | The steps down to the one the error was raised in. `raised: false` when no step carries the error: the steps are then those that never ended. Where every step ended, the steps that carry the first later error of the attempt that a step carries. Absent when none says anything |
| `path.steps[]`         | `path` (the step path: `path` of `get_step_tree`, `s=` in the report), `category`, `title`, `subtitle`, `location`, `startMs` (from the start of the attempt), `durationMs` (−1 for a step that never ended)                                                                        |
| `before`               | The three steps that ended last before the last step of `path` began, the latest first; the same fields as `path.steps[]`. Absent when there are none                                                                                                                               |
| `poll`                 | A polling operation on the path, the one nearest the failure: `step`, `title`, `kind`, `attempts`, `attemptCountConfidence`, `results` (distinct results)                                                                                                                           |
| `poll.lastChange`      | Its last two results in the order they came, `from` and `to`: `result`, `observations`, and `startMs` and `endMs` when times were stored. Absent when the result never changed                                                                                                      |
| `poll.only`            | The one result, when it never changed                                                                                                                                                                                                                                               |
| `evidence[]`           | References to what the attempt left: `kind` (`image`, `video`, `trace`, `evidence`, `output`, `other`), `name`, `contentType`, `content` (the content hash), `sizeBytes`                                                                                                            |
| `evidence[].card`      | For an evidence card: its `kind` and its `line`, such as `POST /orders → 503`                                                                                                                                                                                                       |
| `evidence[].step`      | The path of the step that attached it, when that step was kept with its own timing, and `stepTitle`, its title. Both absent for an attachment of the attempt itself                                                                                                                 |
| `truncated`            | What was left out of this context: `path` (outer steps), `evidence` (references), `message` (characters of the stored message, when a caller asked for fewer). Absent when nothing was                                                                                              |

The path and "Just before" are worked out by the function the report draws them with, so the digest, the agent tools and the page of a test cannot disagree. The attempt is the last one that left an error, which is the attempt the report opens a failed test on.

A text from a test is cut at 300 characters (a title, a subtitle, a location, a name, the line of a card), a whole title at 400, and says by how many characters it was cut. A path lists its innermost 40 steps and a context at most 40 references.

## What was left out (`truncated`)

| Field                  | Counts                                                                             |
| ---------------------- | ---------------------------------------------------------------------------------- |
| `causesWithoutContext` | Causes that are in `causesBrief`, without a test                                   |
| `causesNotListed`      | Causes that are in neither list                                                    |
| `causesWithMoreTests`  | Causes in full that have more tests than `listed` names                            |
| `causesWithMoreErrors` | Causes in full that have more exact errors than `errors` names                     |
| `withoutError`         | Failed tests without an error that are not listed                                  |
| `problems`             | Problems that are not listed                                                       |
| `contexts`             | Contexts that left something out themselves; each says what in its own `truncated` |

Each of the two files is at most 180,000 bytes. When they would be larger, causes lose their context, the last first, and move to `causesBrief`; the first cause always keeps its context.
