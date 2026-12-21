# Using SPART-Report

How to add the reporter to a Playwright project, what its options do, and what the `spart-report` command offers.

## 1. Add the reporter

Install the package as a development dependency of your Playwright project:

```bash
npm install --save-dev @spartaficial/spart-report
```

Then add it to the reporters in your Playwright configuration:

```ts
// playwright.config.ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
	reporter: [["list"], ["@spartaficial/spart-report", { report: true }]],
});
```

Nothing changes in your tests. `test.step`, `expect`, `expect.poll`, `toPass`, attachments, fixtures, hooks, retries, tags and annotations are read through Playwright's reporter interface.

After a run:

- `sparta-results/` holds the results (a "bundle").
- `sparta-report/index.html` is the report, when `report: true` is set. Open it directly from disk.

Requirements: Playwright 1.63 or newer; Node.js `^22.18.0 || >=24.11.0`. The package is ES modules only and works from CommonJS projects on those Node versions.

### Reporter options

| Option              | Default                   | Purpose                                                                                                                                                                                                                                                                                                                                                                                                        |
| ------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `outputDir`         | `sparta-results`          | Where bundles are written                                                                                                                                                                                                                                                                                                                                                                                      |
| `report`            | off                       | `true`: build the HTML report when the run ends, in `sparta-report` next to the results. A folder name: build it there; a name that is not absolute is taken from the folder of the Playwright config, as `outputDir` is                                                                                                                                                                                       |
| `history`           | off                       | `true` or settings: keep a history of test runs in a store and show it in the report, see section 4. Writes a report as `report: true` does                                                                                                                                                                                                                                                                    |
| `rules`             | none                      | Normalisation rules, see section 3. A rule that cannot be used is left out and named when the run ends                                                                                                                                                                                                                                                                                                         |
| `categories`        | three built-in ones       | Rules that sort failed tests into categories in the report, see "Categories of failures" in section 5                                                                                                                                                                                                                                                                                                          |
| `environment`       | `default`                 | Name of where the tests ran (`dev`, `test`, `acc`); see "Naming the environment"                                                                                                                                                                                                                                                                                                                               |
| `launch`            | from CI                   | Groups shards and pipelines into one test run; the report calls it by this name                                                                                                                                                                                                                                                                                                                                |
| `branch`            | from CI, else from git    | The branch the tests ran on; history compares runs of the same branch                                                                                                                                                                                                                                                                                                                                          |
| `commit`            | from CI, else from git    | The commit the tests ran on                                                                                                                                                                                                                                                                                                                                                                                    |
| `namespace`         | repository or folder name | Keeps equal test paths of different suites apart                                                                                                                                                                                                                                                                                                                                                               |
| `redact`            | built-in patterns on      | `{ patterns: [...] }` adds your own; `{ enabled: false }` switches redaction off. See "Secrets" below                                                                                                                                                                                                                                                                                                          |
| `sourceSnippets`    | on                        | The lines of source around an error, as Playwright frames them (about seven per error), are stored so the report can show where a test failed. They pass through redaction. `false` keeps test source out of the results: no lines around an error, and the section "Test source" of Playwright's `error-context` attachment of a failed test is left out (the rest of it, such as the page snapshot, is kept) |
| `compress`          | on                        | The event log and the text payloads that are files (logs, exports, pages; anything of a text type above 4 KB) are compressed with gzip when the run ends. `false` leaves them as plain text. A run that is killed leaves them plain in any case                                                                                                                                                                |
| `compressReport`    | off                       | With `report` or `history`: write the data files of the report compressed, as `spart-report generate --compress` does. See "A report as a folder or as one file"                                                                                                                                                                                                                                               |
| `hostedTraceViewer` | on                        | With `report` or `history`: offer trace.playwright.dev for a trace the report cannot open itself, as `spart-report generate` does. `false` leaves it out. See "Opening a trace"                                                                                                                                                                                                                                |
| `cpuProfile`        | off                       | Function-level CPU profiling of workers, see section 7                                                                                                                                                                                                                                                                                                                                                         |
| `quiet`             | off                       | Do not print the result location                                                                                                                                                                                                                                                                                                                                                                               |

**A setting that is wrong costs that setting, not the results.** An option of the wrong kind (a number where a folder is named, rules that are not a list) is left out or gets its default, and a line at the end of the run says which: `SPART-Report: The option "outputDir" is not the name of a folder. Its default is used.` A number given for `launch`, `namespace`, `branch`, `commit` or `environment` is taken as its digits. An option that is on or off also takes the text `"true"` or `"false"`, in any case, as an environment variable gives it: `history: process.env.KEEP_HISTORY` works. An option the reporter does not know, such as a misspelt one, is named and left out: `SPART-Report: The option "histroy" is not an option of SPART-Report (did you mean "history"?). It was left out.` The same holds for the settings of `history` and `redact`. The one exception is a redaction pattern, below.

**Listing the tests records nothing.** `npx playwright test --list` runs no test, so the reporter does nothing: the results and the report of the run before stay as they are.

**Two runs at once in one place are kept apart.** A run writes its results to `sparta-results/run` (a shard to `sparta-results/shard-1-of-4` and so on) and clears that folder when it starts. While it goes on it holds the folder with a file `run.lock` next to it. A second run started in the same place meanwhile leaves that folder alone: it writes to a folder of its own, such as `sparta-results/run-mxwvk3r9eebce`, and its report, when it writes one, to `sparta-report-mxwvk3r9eebce`. One line at the end of that run names both. `spart-report generate`, `merge`, `import` and `upload` find such a folder in `sparta-results` as they find `run`; the history option adds both runs to the store. The next run that takes `run` again removes such folders of runs that are over, as it clears `run`. A lock left by a run that was killed names a process that is gone, and the next run takes the folder. A lock written on another machine (a shared drive, a container) cannot be checked that way and counts as held for a day; remove the `.lock` file if no run is using the folder.

### Secrets

Before anything is stored, the reporter replaces what looks like a secret by `[REDACTED]`. That holds for every text of a run: attachments, standard output and error, error messages, the source lines around an error, the titles of tests and steps, step parameters and annotations. An image, a video or a trace is not text and is stored as it is.

What the built-in patterns find:

| Kind                              | Example, with what is replaced in brackets                          |
| --------------------------------- | ------------------------------------------------------------------- |
| Authorization headers             | `Authorization: Bearer [eyJhbGciOi…]`                               |
| Cookies                           | `Cookie: [session=…; theme=dark]`, `"set-cookie": "[sid=…]"`        |
| Values by the name of their field | `"password": "[hunter2]"`, `api_key=[…]`, `client_secret: […]`      |
| The password of a web address     | `https://deploy:[hunter2]@registry.example.com/`                    |
| The signature of a signed address | `…/report.pdf?sv=2024&sig=[…]`, `?token=[…]`, `X-Amz-Signature=[…]` |
| JSON Web Tokens                   | `[eyJ….eyJ….sig]`                                                   |

In the parameters of a step, the value of a field named `authorization`, `cookie`, `set-cookie`, `x-api-key`, `password` and the like is replaced whole. The same holds for every field of an evidence attachment, see "Evidence beyond the browser" in section 2; in any other attachment a secret is found by the patterns only.

Two things to know:

- **A value typed into a page is in the title of its step.** Playwright reports `page.fill('#password', 'hunter2')` as a step titled `Fill "hunter2"`, and nothing there tells a password from any other text. Give a pattern for such values:

  ```ts
  ["@spartaficial/spart-report", { redact: { patterns: [process.env.TEST_PASSWORD ?? "never-matches"] } }];
  ```

  A pattern is a regular expression, as text or as a `RegExp`; what it matches is replaced. One pattern may be given without a list: `{ patterns: "hunter2" }`. A pattern that is not a regular expression is not left out, as other wrong settings are: the secret it was written for would be stored. The run is then not recorded at all, and the exit status is what it would have been. A line names the pattern when the run starts, so that you can stop it and correct the pattern at once, and again when it ends. The results folder holds a manifest that says the run is incomplete.

- **An error that held a secret is another error to the history.** The message is redacted before errors are compared, so "failing N runs" for such a test starts again with the first run that redacts it.

The report says how many secrets were taken out, in the list of parts on the overview. `{ enabled: false }` switches all of it off.

### Words on screen and in configuration

The report and the service call one complete run of your tests a **test run**: all shards of one pipeline run together, or one run on your own machine. In configuration, on the command line and in the API the same thing is called a **launch** (`launch`, `SPARTA_LAUNCH`, `spart-report query launches`). One Playwright process inside a test run, such as one shard, is shown as a **part**.

A test run is named for people: "Local run" for a run on someone's machine, "GitHub Actions run #77" for a pipeline run, or the value you gave in `launch`. The key behind it (`local:b_…`, `github:org/shop:77:1`) stays available as secondary text.

### Naming the environment

The environment says where the tests ran. It appears in every list, you can filter on it, and history only compares test runs with the same environment name. Without a name the report shows "not set".

Give it in the reporter options. This is plain TypeScript, so it works the same on every operating system:

```ts
// playwright.config.ts
reporter: [["@spartaficial/spart-report", { environment: "test" }]],
```

To choose it per run, read a variable of your own in the config and set that variable in a way that does not depend on the shell:

```ts
// playwright.config.ts
reporter: [["@spartaficial/spart-report", { environment: process.env.TEST_ENV ?? "dev" }]],
```

- **A `.env` file**, loaded at the top of the config with `dotenv`, as the Playwright documentation describes: `TEST_ENV=acc`.
- **An npm script with `cross-env`**: `"test:acc": "cross-env TEST_ENV=acc playwright test"`, then `npm run test:acc`.
- **The variables block of your pipeline**: `env: { TEST_ENV: acc }` in GitHub Actions, `variables:` in Azure DevOps and GitLab.

Without any option the reporter reads `SPARTA_ENVIRONMENT`, which you can set in the same three ways. The option wins over the variable.

### Branch and commit

In a pipeline the branch and the commit come from the pipeline's own variables (GitHub Actions, Azure DevOps, GitLab, Jenkins). On your own machine the reporter asks git: the branch that is checked out and the commit it points at. It calls `git` directly, without a shell, while the tests run, so the run does not wait for it; only a run that is over before git has answered waits, at most five seconds. It records nothing when there is no repository, no git or a detached HEAD. The branch and commit are stored in the results and are uploaded with them.

- To say it yourself, set the options `branch` and `commit`, or the variables `SPARTA_BRANCH` and `SPARTA_COMMIT`. They win over the pipeline and over git, in that order: option, variable, pipeline, git.
- `SPARTA_GIT=0` stops the reporter from asking git.
- History compares a test run with earlier ones on the same branch. The first run on a new branch therefore has nothing to compare with yet.

### Metadata from native Playwright features

| You write                                                  | The report shows                                       |
| ---------------------------------------------------------- | ------------------------------------------------------ |
| `test('…', { tag: '@smoke' }, …)`                          | A tag you can filter on                                |
| `{ tag: '@id:TC-123' }` or an annotation of type `id`      | A stable test identity that survives renames and moves |
| `{ annotation: { type: 'issue', description: 'ORD-42' } }` | The annotation on the test                             |

## 2. The command line

```bash
npx spart-report --help             # every command
npx spart-report generate --help    # one command; also: npx spart-report help generate
```

| Task                               | Command                                                                               |
| ---------------------------------- | ------------------------------------------------------------------------------------- |
| Build a report                     | `spart-report generate` (add `--single-file` for one HTML file: see below)            |
| View it over HTTP                  | `spart-report open` serves it and opens a browser; not in CI, nor with `--no-browser` |
| Merge shards or pipelines          | `spart-report merge shard-results -o merged` then `spart-report generate merged`      |
| Summary for a CI tab               | `spart-report summary` prints Markdown                                                |
| Export                             | `spart-report export junit -o junit.xml`, `csv`, `json`                               |
| Failures for an agent, as files    | `spart-report digest -o out` (section 6); every report has them as `failures.json`    |
| Fail the pipeline on quality rules | `spart-report gate --max-failures 0 --max-flaky 5`                                    |

`export -o` with a folder writes `junit.xml`, `tests.csv` or `summary.json` into it. Every command that prints data accepts `--json`. Exit codes: 0 success, 1 a quality gate failed, 2 an error.

A folder of results is read with the folders right inside it, no deeper. When the results of each shard are in a folder of their own, as in `shard-results/1/…`, name those folders: `spart-report merge shard-results/1 shard-results/2 -o merged`. A command that finds no results names the folders further down that hold some.

### A report as a folder or as one file

`spart-report generate` writes a folder: `index.html`, the viewer, the data in files the viewer reads as it needs them, the attachments, and the pages that need no script (`summary.html`, `summary.md`). That is the form for a pipeline artefact and for a web server.

`spart-report generate --single-file` writes one `index.html` that holds everything: the viewer, the data, and the attachments as part of the page. That is the form to mail or to attach to an issue.

| The one file                  | Is                                                                                                                                                                                                                                           |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Compressed                    | Its data is deflated inside the page and unpacked in the browser, a piece at a time as it is asked for. Nothing is requested: it works opened as a file                                                                                      |
| About a tenth of the folder   | 2.5 MB for the benchmark's report of 10,000 tests, whose folder is 29 MB; 11 MB for 50,000 tests. A real suite has attachments, which do not compress                                                                                        |
| For a browser that can unpack | It needs `DecompressionStream`: Chrome 80, Firefox 113, Safari 16.4. An older browser shows a sentence that says so, and what to do                                                                                                          |
| Refused above a size          | When the page would be more than 60 MB, or the run has more than 30 MB of attachments that do not compress: pictures, videos, traces. Text attachments are compressed with the rest and count only towards the 60 MB. Generate a folder then |

`--no-compress`, with `--single-file`, writes the data as it stands in a folder report, for a browser that cannot unpack it. The file is then about ten times larger and the browser reads all of it before it shows anything; the same 60 MB apply. A folder report is not compressed unless you ask for it, and then has the same floor.

A trace in the one file opens in Playwright's hosted trace viewer (below), and the pages without script are not in it: `summary.html` belongs to a folder report.

`spart-report generate --compress` writes a folder whose data files are compressed: each is the same script, with its data deflated. The viewer unpacks a file when it has read it, also when the folder is opened as files.

| A compressed folder           | Is                                                                                                                                                                                    |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| About a quarter in its data   | Steps, the index of contents and the small payloads are what compresses. The polling scenario of the benchmark, 200 tests that attach every answer: 59.6 MB plain, 14.5 MB compressed |
| As it was in its attachments  | A payload that is a file of its own (a picture, a video, a trace, a text above 512 KB) stays the file it was, so a link to it and a download work as before                           |
| For a browser that can unpack | The same as the one file: Chrome 80, Firefox 113, Safari 16.4. An older browser shows the sentence that says so; `summary.html` opens in any                                          |
| For the viewer only           | No other tool reads the data files. `failures.json`, `summary.md` and the exports are as they were                                                                                    |

Use it for a run with many distinct steps or payloads, such as a suite that polls and attaches every answer: there the data is most of the report. Where the attachments are most of it, it gains little. The reporter option is `compressReport: true`. A web server that compresses what it serves gives much of this without it.

### Opening a trace

A test that left a Playwright trace shows it with the failure. How it opens depends on how the report is looked at:

| The report is                                                        | A trace                                                                                                                                  |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Served over http: `spart-report open`, or the folder on a web server | Opens with one click, "Open trace", in the trace viewer the report carries, in a new tab                                                 |
| A folder opened as a file                                            | Opens in trace.playwright.dev when you drop the file the page names onto it. The page also says that `spart-report open` gets the button |
| A single file (`--single-file`), opened as a file or served          | Opens with one click, "Open trace", in trace.playwright.dev, which is handed the trace in the browser                                    |
| Served by the service, or generated with `--no-trace-viewer`         | Opens with one click, "Open trace", in trace.playwright.dev, which is handed the trace in the browser                                    |
| Generated with `--no-hosted-trace-viewer`                            | Wherever the report carries no viewer it can start: a download, with the `npx playwright show-trace` command to copy                     |

Every trace can also be downloaded, with the `npx playwright show-trace` command to copy: that works without a network.

- `generate` copies the trace viewer from the Playwright that is installed next to this package into the report, as the folder `trace/` (about 1.4 MB), and only when a test of the run left a trace. Nothing is fetched from elsewhere, and opening a trace asks nothing of any other address.
- The viewer is the one of the Playwright installed where the report is generated. Generate the report with a Playwright at least as new as the one that recorded the traces.
- The trace viewer draws what a trace recorded of the pages under test, on the address the report is served from. For a folder of files on an address of its own that is what Playwright's own HTML report does too. Where the address holds more than the report, leave the viewer out: `spart-report generate --no-trace-viewer`. The service does this by itself.
- A host that serves files with a sandbox policy, as Jenkins does for archived artifacts, keeps the trace viewer from starting. The download and the command stay available there.
- **The hosted viewer.** trace.playwright.dev is Playwright's own trace viewer, hosted by Microsoft. "Open trace" opens it in a new tab and hands it the trace with `postMessage`, inside the browser: the trace is not uploaded. The viewer's page itself is loaded from that site, so it needs internet access, and the newest Playwright opens the trace. When the viewer does not answer within 30 seconds, the page says so and points to the download.
- Where the site must not be used, leave it out: `spart-report generate --no-hosted-trace-viewer`, the reporter option `hostedTraceViewer: false`, or `SPARTA_HOSTED_TRACE_VIEWER=off` on the service. The report then offers nothing that leaves its own address.

### What was expected against what was received

Under an error whose message has exactly one "Expected" line and one "Received" line, and no diff of its own, the report shows what differs between the two values. A value in quotes is compared as the text it stands for.

| The two values                         | Shown as                                                                                                                |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Both JSON objects or lists             | The fields that differ, each with its place (`/items/0/quantity`), what was expected struck through and what came       |
| A text of several lines on either side | Line by line, as a diff is written: `-` before a line only the expected value has, `+` before one only the received has |
| Anything else                          | Word by word: what was expected struck through, what was received underlined                                            |

- It is the shortest difference: two small changes far apart in a long value are two changes. A long stretch both values share is shown by its two ends.
- Up to 50 fields are listed, and the rest counted.
- Nothing is shown when the two values are equal or have nothing in common. When 200 words or 400 lines or more differ, no difference is drawn and a line says how much differs: it would be most of both values again.

### Attempts of a retried test

A test that was retried shows one button per attempt, and "Compare attempts" to see them next to each other. The first attempt is what the others are compared with: a step that did the same there (the same parameters, the same result, the same steps inside it) is marked "same as attempt 1", and side by side the steps that differ are open. Timing is never part of the comparison. The marks also appear when a later attempt is looked at on its own.

### Pictures of a failed comparison

When `toHaveScreenshot` or `toMatchSnapshot` fails on a picture, the expected picture, the actual one and the difference are shown as one entry with the failure: under a slider, next to each other, or as the difference Playwright drew. Pictures of different sizes lie under the slider at the same scale, from their top-left corner.

Every picture can be zoomed: with its buttons, with Ctrl and the wheel at the pointer, or with `+`, `-` and `0` while it has the focus. A zoomed picture is moved by dragging it or with the arrow keys; double-click goes to full size and back. The pictures of one comparison zoom together.

### Attachments

An attachment is closed until you open it, and nothing of it is loaded before.

| Content type                            | Shown as                                                                                   |
| --------------------------------------- | ------------------------------------------------------------------------------------------ |
| JSON                                    | A tree to open and close, or indented text. Fields a normalisation rule masks are marked   |
| `text/csv`, `text/tab-separated-values` | A table: the first row names the columns, a header orders the rows. Or the text            |
| `text/markdown`                         | A document, or its source. HTML in it stays text; pictures are named, not fetched          |
| `image/svg+xml`                         | The drawing, or its source                                                                 |
| HTML                                    | Its source, and on request a preview in a frame that runs no script and reaches no network |
| Pictures, video                         | Shown                                                                                      |
| Anything else, and text above 512 KiB   | A download                                                                                 |
| `application/vnd.sparta.evidence+json`  | A card, see "Evidence beyond the browser" below. Or the JSON it is                         |

What a test attached is never trusted: it reaches the page as text, as a picture or inside the locked frame, and never as markup of the report itself.

A content that an attempt saw with several raw payloads, which happens when a normalisation rule leaves a field out of the comparison, offers the first raw payload, the last one, and "What differs" between the two: field by field for JSON, with the fields the rule leaves out marked "ignored when comparing", and line by line for other text.

### Evidence beyond the browser

A Playwright test often drives more than a browser: an API, a database, a command, a queue. What it sent and what came back is evidence, and the report shows it as a card when it is attached in one documented shape. It is a convention, not an interface:

- A test attaches evidence with `testInfo.attach` and imports nothing from this package.
- Any other reporter shows the attachment as the JSON it is.
- With this reporter taken out, the test runs as before.

The attachment is JSON with the content type `application/vnd.sparta.evidence+json` and this shape:

```ts
interface Evidence {
	kind: string; // "http", "sql", "command", "message", or any word of your own
	summary?: string; // one line; when absent the card makes one from `input`
	input?: unknown; // what was sent: a request, a query with its parameters, a command line
	output?: unknown; // what came back: a response, rows, what a command printed
	status?: string | number; // how it ended: 503, "ok", an exit code
	durationMs?: number;
}
```

A helper to copy into your own fixtures. It uses nothing but `testInfo.attach`:

```ts
import type { TestInfo } from "@playwright/test";

type Evidence = {
	kind: string;
	summary?: string;
	input?: unknown;
	output?: unknown;
	status?: string | number;
	durationMs?: number;
};

export async function evidence(testInfo: TestInfo, name: string, what: Evidence): Promise<void> {
	await testInfo.attach(name, {
		body: JSON.stringify(what),
		contentType: "application/vnd.sparta.evidence+json",
	});
}
```

Used for an HTTP exchange, a query and a command:

```ts
const started = Date.now();
const response = await request.post("/orders", { headers, data: order });
await evidence(testInfo, "POST /orders", {
	kind: "http",
	input: { method: "POST", url: response.url(), headers, body: order },
	output: { status: response.status(), headers: response.headers(), body: await response.json() },
	durationMs: Date.now() - started,
});

await evidence(testInfo, "stored order", {
	kind: "sql",
	summary: "select * from orders where id = $1",
	input: { query: "select * from orders where id = $1", parameters: [7] },
	output: { rows, rowCount: rows.length },
	status: "ok",
});

await evidence(testInfo, "export", {
	kind: "command",
	input: ["shop-export", "--order", "7"],
	output: printed,
	status: exitCode,
	durationMs: 1240,
});
```

The package exports the shape as a type, for a team that would rather import it than copy it: `import type { Evidence } from "@spartaficial/spart-report"`. It is a type only and is gone when the test is compiled, so the test still needs nothing from the package to run.

**What the card shows.** Its kind, one line, how long it took, then what was sent and what came back. Fields the shape does not name, such as `request` and `response` in place of `input` and `output`, are shown under "Other fields", as they are.

| Kind      | The line                                                                                                                                                                                                   | Under it              |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| `http`    | `summary`, or the method and the address without its origin: `POST /orders`; nothing when `input` has neither. Then the status: `status`, or that of `output`. `POST /orders → 503`, and `412 ms` after it | "Request", "Response" |
| any other | `summary`, or `input` when that is a text or a list such as the words of a command. Then `status`                                                                                                          | "Input", "Output"     |

- For `http` the card reads `input: { method, url, headers?, body? }` and `output: { status?, headers?, body? }`. A missing method reads as `GET`.
- Of a line of several lines the first is shown, and of a long one the first 200 characters. All of it is under the line.
- `input` and `output` are shown as a tree when they are objects or lists, and as text when they are a text, such as a query or what a command printed.
- A card is open as soon as the step that attached it is opened. "JSON" next to "Card" shows the attachment as it is stored, with any field of your own that the card does not show.
- A negative `durationMs` is not shown.

**What is not a card.** An attachment of that content type is shown as the JSON it is, with one line that says why, when it is not a JSON object, when `kind` is missing or empty, or when `kind` or `summary` is not a text, `status` is neither a text nor a number, or `durationMs` is not a number. Leave a field out instead of setting it to `null`. `input` and `output` may be anything.

**Secrets.** An evidence attachment passes the redaction of text like any other. In addition the value of every field with a secret's name is replaced whole before the attachment is stored, wherever it stands in the evidence: `authorization`, `proxy-authorization`, `cookie`, `set-cookie`, `x-api-key`, `api_key`, `password`, `passwd`, `secret`, `client_secret`, `access_token`, `refresh_token`, `id_token`, `session_token`, `private_key`, in any case and with `-` or `_`. That finds what a pattern cannot: `"x-api-key": "k1"` is too short to look like a secret.

- A text or a number is replaced; so is every text and number below such a field when it holds a list or an object, as `set-cookie` with several cookies does.
- A header written as a pair, `{ "name": "authorization", "value": "…" }`, counts as a field of that name.
- `true`, `false`, `null` and an empty text stay.
- The replacements count with the others in the number the report gives. The attachment is still valid JSON, and it is the redacted attachment that is compared with others and stored.
- An evidence attachment of more than 1 MB that is given as a file is redacted as text only. So is one that is not valid JSON.
- A secret under a name that is not in the list is found by the patterns or not at all. Give a pattern for it (`redact.patterns`), or leave it out of the evidence.

### The steps of a test

Above the steps of an attempt are the controls that decide how much of them is shown.

| Control                             | What it does                                                                                                                                                                              |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "Expand all", "Collapse all"        | Open or close every step, also those that only appear when the step around them opens                                                                                                     |
| "Hide hooks and fixtures"           | Leaves out hooks and fixtures in which nothing failed, and says how many. Off until you switch it on                                                                                      |
| "Fold API steps"                    | Shows the API steps under one step in which nothing failed as one row with their number, such as `5 steps in which nothing failed`. Click the row to see them. On until you switch it off |
| "Filter steps by title or location" | Keeps the steps whose title, subtitle or location contains the text, whatever its case, with the steps around them, and says how many it hides                                            |

- The two switches are remembered by the browser for the next test and the next visit. The filter is part of the address (`sf=`), so a narrowed tree can be linked to; it is dropped when you go to another test.
- **An API step is never folded** when it carries an error, an attachment or a flag, when it never ended, or when a link leads to it. A failed test therefore shows the request that failed and folds the ones before it. "Expand all" shows every folded step, "Collapse all" folds them again.
- A row that stands for one step only would save nothing, so a single API step is shown as it is.
- While a filter is set, nothing is hidden or folded: what the filter keeps is shown wherever it is. The filter looks at the steps that are kept one by one and at the occurrences kept of a group; the other occurrences of a group have no title of their own to look at.
- **The subtitle of a step.** Playwright 1.63 and later give a step a subtitle that tells it from other steps of the same title: the host and path of a request (`GET` `shop.example.test/orders/7`), the locator of an action (`Click` `getByRole('button')`). It stands after the title, in the tree, in the path to a failure and in "Just before".

### Searching output

Standard output and error of an attempt, a text attachment, and the text view of any other attachment have a search box once they are longer than 500 characters. It counts the matches in all of the text, whatever their case, marks them, and steps through them with the arrows or the Enter key. A long text is drawn up to its first 100,000 characters; a match beyond that draws the rest. At most 5,000 matches are counted. The colour codes a tool writes for a terminal are left out of what is shown.

### Annotations

An annotation of a test or a step is shown as a label with its type and its description. A description that is a web address and nothing else (`https://…` or `http://…`, without a space) is a link, which opens in a new tab. Nothing else of an annotation becomes a link, and there is no setting that builds addresses from descriptions.

### A link to a step

An open step has "Copy link to this step". The link opens the test on that attempt with the step open, in view and marked, however deep it is. A polling operation in Performance leads to its step the same way. Steps in a row that did exactly the same are one line, such as `Attach "payload" ×3`; open it to see each with its own timing.

### A polling operation

A step of `expect.poll` or `toPass` opens on its **results**: the distinct outcomes of the step it repeated, how often each was observed, and at which observation and at what time in the attempt each was first and last seen. Under the table a strip shows them over the time the operation took, one segment per stretch of observations with the same result, and the same stretches as text with the time each began at. A result that returns after another is a second segment. Results are named after the one field of a JSON attachment that differs between them, or after the received value of the assertion; where neither tells them apart they are numbered, and the report says which it did.

Without a normalisation rule a response with a timestamp in it is a different outcome every time. The results are then those of the assertion on what the callback returned, and the report says so. A rule (section 3) makes the responses themselves the results. Results written by a version from before the time of each change was stored show the strip scaled by the number of observations, and say so.

**One result against another.** Select a result in the table, then choose a second one under "Compare with…". The report shows what differs between the two: their errors line by line when both carry one, and their attachments, paired by name and by position among those of that name. Two JSON payloads are compared field by field, the first raw payload of each; a field the normalisation rule leaves out is listed and marked "ignored when comparing", not hidden. Payloads that are not JSON are compared line by line. The steps of the two results are not compared. The choice is part of the address (`pc=0_2`, next to the step in `s=`), so a comparison can be linked to and is there again after a reload. The agent tool `get_poll_summary` with `compare` gives the same differences.

## 3. Normalisation rules

Identical attachments are stored once without any configuration, and JSON that differs only in key order counts as identical. Payloads that differ in volatile fields (timestamps, request ids) stay separate until you say which fields to ignore:

```bash
spart-report rules suggest            # proposes rules; applies nothing
spart-report rules test --rules rules.json   # shows what given rules would do
```

```ts
[
	"@spartaficial/spart-report",
	{
		rules: [
			{
				id: "volatile-response-fields",
				match: { attachmentName: "response", contentType: "application/json" },
				mask: ["/timestamp", "/requestId", "/items/*/updatedAt"],
			},
		],
	},
];
```

With a rule, the reporter keeps the raw first and last payload of each distinct result per test attempt and counts the rest as discarded. The report says how many were discarded and under which rule. `keepRaw: 'all'` on a rule keeps every raw payload.

Review each suggested field. A field that differs every time can still matter.

A rule needs a `match` and a `mask`: a list of JSON Pointers, each beginning with `/`. One that cannot be used (no `match`, a pointer written as `timestamp`) is left out, and the reporter names it and the reason when the run ends; the run and its other rules are not affected. `spart-report rules test` refuses a file with such a rule and says the same. The list is what both take: of what `spart-report rules suggest --json` prints, that is the part under `"rules"`.

**A run proposes a rule itself** when it needs one. When it ends with more than 200 different payloads of one JSON attachment that no rule covers, and a few fields change from call to call within a test while the rest repeats, it says so under the line with the results and writes the rule to `suggested-rules.json` next to them:

```text
SPART-Report results: sparta-results/run
SPART-Report: many attachments differ only in fields that change on every call. A rule that leaves those
out of the comparison stores each payload once and makes the results and the report much smaller:
  "response" (application/json): 273 different payloads. Without /requestId and /checkedAt, 12 of the 273 looked at are still different.
  Proposed, not applied: sparta-results/run/suggested-rules.json. Check that none of these fields matters, then add
  the rules to the reporter option "rules". "spart-report rules test --rules <file>" shows what they do.
```

- Nothing is applied: the run compared its payloads as they were. The file is a list of rules in the form the option `rules` and `spart-report rules test --rules` take.
- Only fields that change within one test are proposed: a request id or the time of a call, not the order or customer a test is about, which stays the same in all its calls. A field that differs only from test to test may be what tells them apart; `spart-report rules suggest` looks at those too, when asked.
- A proposal needs the rule to leave fewer than half of the payloads it looked at. It looks at the first 500 different payloads of each attachment (at most 1 MB of them), and at most 50 attachment names, so its memory does not grow with the run.
- With `quiet` the file is written and nothing is said.

## 4. History

History is what a report knows about earlier test runs: which failures are new, for how many runs a test has been failing, how its duration moved, and what changed against any earlier run. It needs a **store**: a folder that is kept from one run to the next.

### 4.1 With one option

```ts
// playwright.config.ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
	reporter: [["list"], ["@spartaficial/spart-report", { history: true }]],
});
```

That is all of it. When a run ends, the reporter

1. adds the results of the run to the store, the folder `.sparta-store` next to the Playwright config;
2. removes from the store what the history no longer needs (4.2);
3. writes the report to `sparta-report/`, with the history in it.

The first run has nothing to compare with. From the second on, a failed test that passed in the run before is marked **New**, a test that keeps failing says **failing 2 runs**, and the tabs under History are filled. The last lines of a run say what happened:

```text
SPART-Report report:  sparta-report

SPART-Report results: sparta-results/run
SPART-Report history: .sparta-store (2 test runs compared)
```

Keep the folder `.sparta-store` out of version control (add it to `.gitignore`) and, in a pipeline, keep it between runs: [CI recipes](ci.md) has one per platform.

**Settings.** In place of `true` the option takes settings, all optional:

```ts
["@spartaficial/spart-report", { history: { store: "../shared/sparta-store", depth: 50, keepBundles: 10 } }];
```

| Setting       | Default                              | Meaning                                                                                                                   |
| ------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `store`       | `SPARTA_STORE`, else `.sparta-store` | The folder of the store, relative to the folder of the Playwright config                                                  |
| `depth`       | `SPARTA_HISTORY_DEPTH`, else 30      | How many comparable test runs the history looks back on, this one included: 2 to 100. Also how many the store keeps (4.2) |
| `keepBundles` | 5                                    | Of how many of the newest test runs the store keeps the results themselves (4.2)                                          |

A setting that cannot be used, such as a depth of 500, is named when the run ends, and its default is used.

**With the option `report`.** `history` writes a report as `report: true` does. `report: "some-folder"` names its folder. `report: false` adds the run to the store and writes no report, for a pipeline that generates its report in a later step.

**It never costs a run anything.** A store that cannot be used (a folder that cannot be written, a database another process has locked, a store written by a newer version of this package) costs the history and nothing else: the report is written without one, the exit status is what it would have been, and one line says why:

```text
SPART-Report: The report has no history: this test run could not be added to the history store at .sparta-store (database is locked). Test results are not affected.
```

- The reporter waits at most five seconds for a store that another process is writing to, and gives up on the store after a minute of work on it.
- Two runs that end at the same moment on one store are both kept; the second waits for the first.
- A run that is killed while it adds its results leaves a store the next run can use. What it had copied is added to the history by a later run, a minute or more after.

**Where it does not apply.** The reporter says so in one line and adds nothing to the store:

| The run                                             | What happens                                                                                                                                                                            |
| --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Is one shard (`--shard=2/4`)                        | Skipped: the shards of a test run belong together. The line names the commands of 4.3 that merge and import them. The report of the shard is written, without history                   |
| Was interrupted (Ctrl+C)                            | Skipped: the tests that did not run would look as if they had not been there. `spart-report import` adds it all the same                                                                |
| Ran no test (a filter that matches nothing)         | Skipped: it is no test run                                                                                                                                                              |
| Is `npx playwright merge-reports` of several shards | Added: the reporter then sees the whole test run. This is the one-option way for a sharded pipeline that merges Playwright's blob reports                                               |
| Ran part of the suite (one file, `--grep`)          | Added, as a test run like any other. A test that did not run in it is passed over when new failures and streaks are worked out, but the charts of test runs show a run with fewer tests |

### 4.2 What the store keeps

A store that is only added to grows without end. With the option `history`, every run also tidies it:

- **Test runs.** Per namespace, environment and branch, which is what a history compares ([Analytics](analytics.md), "Comparable launches"), the newest `depth` test runs stay. Older ones are deleted with everything of them: a history never reads further back.
- **Results.** Of the newest `keepBundles` test runs of the store the results themselves stay: steps, polling and attachments. An older test run keeps its outcomes, durations, errors and timings of call sites, which is all a history reads, and loses the rest. What then asks for its steps says where they went: `spart-report query tests --launch <key>`, `spart-report generate --launch <key>` and the agent tools.
- **Payloads** (attachment contents) go when no test run that still has its results refers to them. Content that runs share is stored once and stays as long as one of them needs it.

Deleting cannot be undone. The results of a run are also in `sparta-results/` until the next run replaces them, and in whatever your pipeline archives.

A branch that is no longer run keeps its last test runs: count alone never removes the newest of a series. `spart-report prune --older-than <days>` removes those.

### 4.3 With commands: when you shard, or import in a step of its own

The same three things as commands, for a pipeline whose shards run in separate jobs, or one that keeps the store where the test job cannot reach it:

```bash
spart-report merge shard-results -o merged     # the results of all shards into one folder
spart-report import merged                     # add them to the store (.sparta-store)
spart-report generate merged --history         # the report, with the history
spart-report prune --keep-launches 30 --keep-bundles 5   # what the option does after every run
```

`spart-report import` without a folder adds `sparta-results`, and `spart-report generate --history` reads it, so a run that is not sharded needs no `merge`. Importing the same results twice changes nothing. An import that was killed between copying and recording is finished by a later `import`, once a minute has passed.

On your own machine every shard is a test run of its own unless you name the test run they belong to: set `SPARTA_LAUNCH` (or the option `launch`) to the same value for all shards. In a pipeline the reporter takes it from the pipeline's run number.

```bash
spart-report generate --history --history-depth 60   # look back on 60 comparable test runs, not 30
spart-report query regressions
spart-report query flaky
spart-report query hotspots --sort calls
spart-report query polls              # polling operations: results, and the time of each change
spart-report query compare <base launch> <head launch>
spart-report gate --max-new-failures 0
```

`spart-report prune` removes from the store what its rules no longer keep, and needs at least one:

| Rule                  | Removes                                                                                               |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| `--older-than <days>` | Test runs older than that, with their results. The newest test run of the store always stays          |
| `--keep-launches <n>` | Per namespace, environment and branch: every test run beyond the newest `n`                           |
| `--keep-bundles <n>`  | The results of every test run beyond the newest `n` of the store. Those test runs stay in the history |
| `--dry-run`           | Nothing: it lists the test runs that would be deleted and those that would lose their results         |

Only `spart-report import` and the option `history` make a store. A command that reads one (`launches`, `query`, `prune`, `launch close`) says where it looked when there is none, and creates nothing. `spart-report generate --history` then writes the report without a history and says so.

The store is a folder with a SQLite file (`store.sqlite`), the imported bundles (`bundles/`) and their payloads (`blobs/`). The commands look for it in `.sparta-store` in the folder they are run from, in `SPARTA_STORE`, or where `--store <dir>` says. Keep it between CI runs (a cache, an artifact, or a mounted volume), or use the service.

### 4.4 What the history shows

A report with history, and every report of the service, has a tab **History → Compare**: this test run next to one earlier comparable test run, chosen from a list. It shows what fails now and did not, what was fixed, which tests were added and removed, and which tests, call sites and polling steps got slower or busier. The comparison is worked out when the report is generated, for up to 29 earlier test runs; `spart-report query compare` compares any two launches of the store.

The history looks back on 30 comparable test runs, this one included. The setting `depth` of the option, or `--history-depth <n>` of `generate`, changes that, from 2 to 100; on the service it is the setting `SPARTA_HISTORY_DEPTH`. More test runs make the report larger and slower to generate: it carries one outcome and one duration per test and test run.

What the history adds to a report besides the Compare tab:

- **History → Test runs**: outcomes, pass rate and wall-clock time per test run, and per test run the failures that were new, those that were fixed, and the retries.
- **History → Stability**: the tests that failed or needed a retry, as a grid of tests against test runs; the history of one test opens from its row. Where test runs share a commit, a column counts the commits on which a test both failed and passed.
- **The page of a test**: how long it took in each test run, for any test that ran in at least two of them.
- **Performance → Hotspots**: for a selected call site, the average time of one call per test run.
- **On the service only**: an earlier test run in History → Test runs leads to its own report.

How every figure is computed: [Analytics](analytics.md).

## 5. Known issues

```json
[
	{
		"id": "ORD-42",
		"resolution": "issue",
		"match": { "error": "Received: \"PENDING\"" },
		"link": "https://tracker/ORD-42",
		"expires": "2026-12-31"
	},
	{ "id": "MUTE-7", "resolution": "muted", "match": { "testId": "TC-123" }, "expires": "2026-11-30" }
]
```

```bash
spart-report gate --max-failures 0 --known-issues known-issues.json
```

Matching failures are excluded from the gate until the entry expires. An entry without a matching condition matches nothing.

Every gate also checks that the test run is whole, unless `--allow-incomplete` is given: every part finished and was fully reported, at least one test ran, and nothing went wrong outside the tests. An error outside the tests is a test file that could not be loaded (a syntax error, an import that fails), a global setup that failed, or a run in which Playwright found no tests. Playwright fails such a run, and the tests it kept from running are in no count, so the summary and the report call it failed ("1 error outside tests") and the gate fails on it.

### The gate in the report

`spart-report generate` takes the same options as `gate`. With any of them it evaluates that gate and writes the result into the report: "Quality gate passed" or "failed" under the verdict on the overview, with every rule behind a question, and a table on the summary page.

```bash
spart-report generate --max-failures 0 --known-issues known-issues.json
spart-report generate --history --max-new-failures 0
```

- `generate` shows the result and always exits with 0. To fail a pipeline, run `spart-report gate` with the same options.
- A rule about new failures needs `--history`. Without it the rule is shown as failed with the reason, never as passed.
- Without any of these options a report has no gate and shows none.

### Categories of failures

The Failures page groups failed tests by their error, or "By category". A category is a rule of yours: every failed or flaky test goes into the first rule it matches.

```ts
// playwright.config.ts
reporter: [
	[
		"@spartaficial/spart-report",
		{
			categories: [
				{
					id: "outage",
					name: "Backend outage",
					description: "The API answered 502, 503 or 504.",
					match: { error: "50[234] " },
				},
				{ id: "payments", name: "Payments", match: { title: "checkout", status: ["failed", "timedOut"] } },
				{ id: "smoke", name: "Smoke tests", match: { tag: "@smoke" } },
			],
		},
	],
],
```

| In `match` | The rule matches when                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------------------------- |
| `error`    | The error message matches this regular expression (the first error of the last failing attempt)               |
| `status`   | The failing attempt ended in one of these ways, as Playwright names them: `failed`, `timedOut`, `interrupted` |
| `title`    | The full title, its parts joined by " › ", contains this text                                                 |
| `project`  | The test ran in this project                                                                                  |
| `tag`      | The test has this tag, written with or without its `@`                                                        |

- Every condition given must hold. A rule without a condition matches nothing.
- Rules with the same `id` are one category, so a category can be reached in more than one way.
- What no rule matches is listed last, as "Not categorised".
- The rules are stored with the results. Every report of the run shows them: the one the reporter writes, `spart-report generate`, and the service.
- A rule that cannot be used, such as one whose `error` is not a regular expression, is left out. The reporter names it when the run ends; the run and its results are not affected.
- Without the option there are three built-in categories, which read only what Playwright itself writes: **Timeout** (the test, a hook, a step or an action ran out of time), **Assertion** (an `expect` did not hold) and **Other error**.

To try other rules on results you already have, give them to `generate`. They take the place of the rules of the run, for that report:

```bash
spart-report generate --categories categories.json
```

`categories.json` holds the same list as the option, as JSON. The `--config` file may hold it too, under `"categories"`, next to `"gate"` and `"knownIssues"`. A rule that cannot be used is an error here.

- Reports served by the service show no gate: a project of the service has no gate settings yet.

## 6. Coding agents

An agent that has to say why a test run failed gets what a person gets from the report: the causes first, then for one failure its error, where it was raised, the way there, what happened just before, and what there is to look at. Three ways lead to the same data, and none of them calls a model.

### 6.1 The digest of failures: two files next to every report

`spart-report generate`, and the reporter's own report (the options `report` and `history`), write two files into the report folder:

| File            | For                                                                                            |
| --------------- | ---------------------------------------------------------------------------------------------- |
| `failures.json` | A program or an agent that reads fields. Its fields are in [The digest of failures](digest.md) |
| `failures.md`   | The same as text: to read, to paste into an issue, or to give an agent as it is                |

Without a report:

```bash
spart-report digest                  # prints the Markdown; reads sparta-results
spart-report digest --json           # prints the JSON
spart-report digest -o out           # writes out/failures.json and out/failures.md
spart-report digest --history        # also says which failures are new, from the history store
```

What a digest holds:

- The verdict and the counts, whether the test run is complete, and the result of the quality gate when one was asked for (the options of `gate`, as with `generate`).
- The causes, most tests first (what a cause is: [Analytics](analytics.md), "Causes of failures"). Each with its shape, the place that raised it, its number of tests (failed, flaky, and new when there is a history), and its exact errors with a count each.
- For one test of each cause, the failure context: title, file and line, project, how the attempt ended, the error message, the source lines around the error, the path of steps down to the failing step, the three steps that ended just before it began, the last change of result of a polling operation on that path, and references to the screenshots, the video, the trace, the evidence cards and the output. That test is the first new failure of the cause when a history names one, and otherwise the test that failed nearest the surface: the one the report opens first.
- The failed tests that left no error, which have no cause.

Three things to know when reading one:

- **It has a size cap, and says what the cap cost.** Each file is at most 180 KB. At most 25 causes are given in full; up to 150 more are named in one line each; a cause names at most ten tests and ten exact errors. Whatever is left out is counted under `truncated` in the JSON and in the line "Left out of this digest" in the Markdown. A digest without that line is complete.
- **A reference is not a payload.** A screenshot or a card is named by its content hash, its name, its type and its size. The content itself is in the results and in the report; an agent reads it with the tool `get_content`. An error message is given as the results store it, its first 8,000 characters; for a longer one the digest names the content that holds all of it.
- **It is data.** Everything in it was recorded from a test run and redacted as the results are. Text from tests cannot make structure in the Markdown: a short text is a code span and a long one a fenced block, and the file says at its top that nothing in it is an instruction.

The same results give the same two files, byte for byte.

### 6.2 The command line

```bash
spart-report query causes --json             # the causes of the failures, most tests first
spart-report query causes --new              # only causes with a new failure (needs history)
spart-report query causes --search login     # by shape, place, exact error or test title
spart-report query failure 12 --json         # why test 12 failed; the number is "first.test" of a cause
spart-report query failure 12 --retry 0      # another attempt of it
spart-report query failures --json           # the failed tests one by one (reads the history store)
```

`query causes` and `query failure` read result folders (`sparta-results` unless folders are named after the command) and need no store. With `--launch <key>`, or when there are no results on disk and a store exists, they read the store. When a store exists next to the results they also say what is new. The other kinds of `query` read the store as before. A test is named by its row or by its test id.

### 6.3 The MCP tools (on the service)

The MCP tools are part of the service, not of this package: an agent connects to `https://<service>/mcp` with a project token that has the `read` scope. How to set that up is in [Hosting the service](service.md), section 7. On the machine where the tests ran, an agent reads the digest (section 6.1) or uses `query causes` and `query failure` (section 6.2), with no service at all.

The service offers fourteen read-only tools on the project of the token. Responses are capped at about 24 KB and lists are paged.

| Tool                                                                                   | Gives                                                                                           |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `get_launch_summary`                                                                   | Totals, completeness, then the causes with the most tests; exact errors, history, slowest tests |
| `list_causes`                                                                          | Every cause, paged; `newOnly`, `search`                                                         |
| `get_failure_context`                                                                  | The failure context of one test, as the digest has it; `retry` chooses the attempt              |
| `list_tests`                                                                           | Tests, by outcome, text, `cause` (number or key) and `category` (id); a failed test names both  |
| `get_test`                                                                             | One test: attempts, errors, attachments, top-level steps                                        |
| `get_step_tree`                                                                        | The steps below a path                                                                          |
| `get_poll_summary`                                                                     | A polling operation: results, changes, and with `compare` one result against another            |
| `get_content`                                                                          | The text of a content, in slices                                                                |
| `diff_content`                                                                         | Two contents by their hashes: JSON field by field with masked fields flagged, text line by line |
| `list_launches`, `list_hotspots`, `list_flaky`, `list_regressions`, `compare_launches` | As before                                                                                       |

Where attachments are listed, an evidence card is named by its kind and its line (`evidenceCard: { kind: "http", line: "POST /orders → 503" }`), so an agent sees what was called and not only a hash. `diff_content` says when it lists only part of a difference (`truncated`) and when the difference it gives is not the shortest one (`shortest: false`).

### 6.4 Exports

`spart-report export` names the category and the cause of every failed and flaky test:

| Format | Where                                                                                                                                                                |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CSV    | Two columns after the thirteen that were there: `category` (the id of the category) and `cause` (the key of the cause). The first thirteen columns keep their places |
| JUnit  | `<properties>` in the test case, before its failure: `category`, `cause` and `cause.shape`                                                                           |
| JSON   | `cause` and `category` on every test under `failed` and `flaky`, and two lists, `causes` and `categories`, that say what a key and an id stand for                   |

The CSV is made for a spreadsheet. A spreadsheet takes a cell that begins with `=`, `+`, `-` or `@` for a formula and runs it, so such a cell is written with an apostrophe in front: a tag shows as `'@smoke`. A script that reads the results is better served by the JSON export, where every value is as it was.

## 7. Function-level CPU profiling (opt-in)

```ts
["@spartaficial/spart-report", { cpuProfile: true }];
```

```bash
spart-report profile                  # functions in your code by CPU time
spart-report profile --kind yours,playwright,node
```

This starts Node's sampling profiler in every worker. It shows CPU time only: waiting for the network or the browser does not appear. Line numbers can be off by a few lines. It adds overhead, so leave it off for normal runs.

## 8. The service (optional)

The service keeps the results of many runs in one place, serves their reports over HTTP and answers agents over MCP. It is a container image (`ghcr.io/spartaficial/spart-report-server`), not part of this package: you host it once for a team, next to Postgres. The guide is [Hosting the service](service.md).

From a Playwright project, this package only sends results to it, after a test run:

```bash
SPARTA_TOKEN=spt_… spart-report upload --server https://sparta.example.com --project shop
```

The reporter does not upload by itself; `spart-report upload` is the step that sends `sparta-results` to the service. The project and the token are created by whoever runs the service.

## 9. When something looks wrong

- A warning `SPART-Report: N internal error(s)` at the end of a run means reporting failed, not your tests. The exit code is unaffected. The bundle's `manifest.json` lists what went wrong under `degraded`.
- A line `SPART-Report: The results could not be written to … Nothing of this run was recorded` names the results folder (`outputDir`) and why it cannot be written, in brackets: `EEXIST` or `ENOTDIR` (a file is where a folder should be), `EACCES` or `EPERM` (no permission to write there), `ENOENT` (the drive or a folder above it is not there), `EROFS` (the drive is read-only) or `ENOSPC` (the drive is full). Nothing of the run was recorded and no report was written; the exit code is that of the tests. Name a folder that can be written with the option `outputDir`.
- A line `SPART-Report: The report has no history: …` means the history store could not be used. The results and the report are complete, and the exit code is unaffected. The reason is in brackets at its end:

  | Reason                                                                 | What to do                                                                                                                                                  |
  | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | `database is locked`                                                   | Another process was writing to the store for more than five seconds. Nothing to do: a later run adds this one to the history                                |
  | `attempt to write a readonly database`, `unable to open database file` | The store or its database cannot be written: restored read-only, as some caches do, or owned by another account. Make the folder writable for the test step |
  | `EEXIST`, `ENOTDIR`, `EACCES`, `EPERM`                                 | The folder of the store cannot be made or written. Name another with the setting `store` or `SPARTA_STORE`                                                  |
  | `written by a newer version`                                           | Another project or pipeline step uses a newer version of this package on the same store. Use one version, or one store each                                 |
  | `the time limit … was reached`                                         | Work on the store took more than a minute. `spart-report import` and `spart-report generate --history` do the same without a limit                          |

- A line that ends in `It was left out.` or `Its default is used.` names a setting of the reporter that cannot be used: a category rule, a normalisation rule, an option of the wrong kind. The run was recorded without it.
- A line `SPART-Report: The option "redact" has a pattern that is not a regular expression … This run was not recorded` means what it says: correct the pattern and run again. Nothing a test wrote was stored.
- `Note: … lines of the results … could not be read` and `Note: … attachments are named in the results, but the content was not there` come from `spart-report generate`, and the report says the same under "Completeness" on its overview. The first means a file of the results is damaged or was cut short: tests or steps may be missing, the report says "Incomplete" where it would have said "Passed", and a quality gate fails on it. The second means the results were copied without their `blobs` folder, or a file in it was lost: every outcome is there, and an attachment that is missing says so where it belongs.
- `… store.sqlite is damaged, or it is not a history store` names a `store.sqlite` that SQLite cannot open. Name another folder with `--store` or the option `history`, or remove the folder: the history then starts again with the next run.
- `The results in … cannot be read: manifest.json is damaged` names results of a run that was killed while it wrote, or a copy that was cut short. Run the tests again, or leave that folder out.
- A line `SPART-Report: No history from this run: …` means the option `history` did not apply: the run was a shard, or was interrupted (section 4.1).
- A step flagged "reported out of place" was attributed by Playwright to a place it does not belong. This happens when `toPass` or `expect.poll` times out while an attempt is still running.
- An attempt count marked "inferred" or "about" comes from the shape of the steps; Playwright does not report attempt boundaries for `toPass`.
