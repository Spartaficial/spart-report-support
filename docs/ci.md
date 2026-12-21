# CI Recipes

These pipelines were written from each platform's documented behaviour. Treat them as starting points and adjust them to your pipeline; if one needs a correction, please [tell us](https://github.com/Spartaficial/spart-report-support/issues/new/choose).

Common to all platforms:

- The reporter recognises the platform from its environment variables and groups shards of one pipeline into one launch.
- `sparta-report/summary.md` is a Markdown summary; `summary.html` is a page that needs no JavaScript; `index.html` is the full report.
- `spart-report gate` is the only step meant to fail the pipeline because of results. Run it after the report is published, so a failed gate still leaves a report.

## History: one folder, one option

History (new failures, "failing 4 runs", trends, the comparison with an earlier test run) needs a store: the folder `.sparta-store`, kept from one pipeline run to the next. There are two ways to fill it, and every platform below has a recipe for each.

**The pipeline is not sharded: cache one folder, set one option.**

```ts
// playwright.config.ts
reporter: [["list"], ["@spartaficial/spart-report", { history: true }]],
```

The test step then adds its results to the store, tidies the store and writes `sparta-report/` with the history. The pipeline only has to bring `.sparta-store` back before the tests and keep it after them. Nothing else changes, and no step is added.

**The pipeline is sharded: merge, import, generate.** A shard holds part of a test run, so the option does nothing in a shard but say so. A report job that runs after all shards does it with three commands:

```bash
npx spart-report merge <the result folders of the shards> -o merged
npx spart-report import merged
npx spart-report generate merged --history
```

and `npx spart-report prune --keep-launches 30 --keep-bundles 5` after them keeps the store from growing, as the option does by itself. A pipeline that merges Playwright's own blob reports with `npx playwright merge-reports` needs none of this: under `merge-reports` the option sees the whole test run and applies.

Three things hold for both ways:

- **Keep the store also when tests failed.** A failed run is the one a history is for. Several platforms save a cache only when the job succeeded; each recipe below says how it saves the folder in any case.
- **One store per branch is enough.** A history compares a test run with earlier ones of the same branch, so the recipes key the folder by branch.
- **A store that is missing or broken never fails the pipeline.** The first run starts an empty one. A store the reporter cannot use leaves the report without history and says why in one line.

The store does not grow without end: with the option it holds 30 test runs per branch and the results of the newest 5. For a suite of 3,000 small tests that is about 40 MB, nearly all of it the database; attachments such as screenshots and traces of the newest five test runs come on top. `SPARTA_STORE` names another folder, such as a mounted volume, for the reporter and the commands alike.

## GitHub Actions

Not sharded, with `history: true` in the config:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 24 }
      - run: npm ci
      - run: npx playwright install --with-deps
      - uses: actions/cache/restore@v4
        with:
          path: .sparta-store
          key: sparta-store-${{ github.ref_name }}-${{ github.run_id }}-${{ github.run_attempt }}
          restore-keys: sparta-store-${{ github.ref_name }}-
      - run: npx playwright test
      - uses: actions/cache/save@v4
        if: always()
        with:
          path: .sparta-store
          key: sparta-store-${{ github.ref_name }}-${{ github.run_id }}-${{ github.run_attempt }}
      - run: cat sparta-report/summary.md >> "$GITHUB_STEP_SUMMARY"
        if: always()
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: sparta-report, path: sparta-report/ }
```

The cache is restored and saved by two separate actions, because the combined `actions/cache` saves only when the job succeeded. A cache cannot be overwritten, so the key ends with the run and its attempt, and `restore-keys` finds the newest one of the branch.

Sharded:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix: { shard: [1, 2, 3, 4] }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 24 }
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test --shard=${{ matrix.shard }}/4
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: sparta-results-${{ matrix.shard }}
          path: sparta-results/

  report:
    needs: test
    if: always()
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 24 }
      - run: npm ci
      - uses: actions/download-artifact@v4
        with: { pattern: sparta-results-*, path: shards, merge-multiple: true }
      - uses: actions/cache/restore@v4
        with:
          path: .sparta-store
          key: sparta-store-${{ github.ref_name }}-${{ github.run_id }}-${{ github.run_attempt }}
          restore-keys: sparta-store-${{ github.ref_name }}-
      - run: npx spart-report merge shards -o merged
      - run: npx spart-report import merged
      - run: npx spart-report generate merged --history
      - run: npx spart-report prune --keep-launches 30 --keep-bundles 5
      - uses: actions/cache/save@v4
        with:
          path: .sparta-store
          key: sparta-store-${{ github.ref_name }}-${{ github.run_id }}-${{ github.run_attempt }}
      - run: cat sparta-report/summary.md >> "$GITHUB_STEP_SUMMARY"
      - uses: actions/upload-artifact@v4
        with: { name: sparta-report, path: sparta-report/ }
      - run: npx spart-report gate merged --max-failures 0
```

`merge-multiple: true` puts the folders of all shards (`shard-1-of-4`, …) side by side in `shards`, which is what `merge` reads. The store is saved before the gate, so a gate that fails still leaves the history of the run.

Viewing: the job summary shows the Markdown summary. The artifact is downloaded as a zip and `index.html` opens from disk. For a link people can click, publish `sparta-report/` with GitHub Pages or use the service.

## Azure DevOps

Azure's cache task saves only when the job succeeded, so the store travels as a pipeline artifact: taken from the last run of the branch, whatever its result, and published again.

Not sharded, with `history: true` in the config:

```yaml
steps:
  - task: NodeTool@0
    inputs: { versionSpec: "24.x" }
  - script: npm ci
  - script: npx playwright install --with-deps
  - task: DownloadPipelineArtifact@2
    continueOnError: true # the first run of a branch has no store to fetch
    inputs:
      source: specific
      project: $(System.TeamProject)
      pipeline: $(System.DefinitionId)
      runVersion: latestFromBranch
      runBranch: $(Build.SourceBranch)
      allowPartiallySucceededBuilds: true
      allowFailedBuilds: true
      artifact: sparta-store
      path: .sparta-store
  - script: npx playwright test
  - publish: .sparta-store
    artifact: sparta-store
    condition: always()
  - script: echo "##vso[task.uploadsummary]$(System.DefaultWorkingDirectory)/sparta-report/summary.md"
    condition: always()
  - publish: sparta-report
    artifact: sparta-report
    condition: always()
```

Sharded:

```yaml
jobs:
  - job: test
    strategy:
      parallel: 4
    steps:
      - task: NodeTool@0
        inputs: { versionSpec: "24.x" }
      - script: npm ci
      - script: npx playwright install --with-deps
      - script: npx playwright test --shard=$(System.JobPositionInPhase)/$(System.TotalJobsInPhase)
      - publish: sparta-results
        artifact: sparta-results-$(System.JobPositionInPhase)
        condition: always()

  - job: report
    dependsOn: test
    condition: always()
    steps:
      - task: NodeTool@0
        inputs: { versionSpec: "24.x" }
      - script: npm ci
      - download: current
        patterns: "sparta-results-*/**"
      - task: DownloadPipelineArtifact@2
        continueOnError: true # the first run of a branch has no store to fetch
        inputs:
          source: specific
          project: $(System.TeamProject)
          pipeline: $(System.DefinitionId)
          runVersion: latestFromBranch
          runBranch: $(Build.SourceBranch)
          allowPartiallySucceededBuilds: true
          allowFailedBuilds: true
          artifact: sparta-store
          path: .sparta-store
      - script: npx spart-report merge $(Pipeline.Workspace)/sparta-results-1 $(Pipeline.Workspace)/sparta-results-2 $(Pipeline.Workspace)/sparta-results-3 $(Pipeline.Workspace)/sparta-results-4 -o merged
      - script: npx spart-report import merged
      - script: npx spart-report generate merged --history
      - script: npx spart-report prune --keep-launches 30 --keep-bundles 5
      - publish: .sparta-store
        artifact: sparta-store
      - script: echo "##vso[task.uploadsummary]$(System.DefaultWorkingDirectory)/sparta-report/summary.md"
      - publish: sparta-report
        artifact: sparta-report
      - script: npx spart-report export junit merged -o junit.xml
      - task: PublishTestResults@2
        inputs: { testResultsFormat: JUnit, testResultsFiles: junit.xml }
      - script: npx spart-report gate merged --max-failures 0
```

Every shard's artifact is downloaded into a folder of its own, so `merge` is given the four folders by name. A run that failed still published its store, and the next run fetches it because of `allowFailedBuilds`.

Viewing: Azure DevOps has no built-in viewer for HTML artifacts. The run's summary tab shows `summary.md`; the Tests tab shows the JUnit export; the full report is the downloaded artifact, a static site (for example Azure Storage), or the service.

## GitLab CI

Not sharded, with `history: true` in the config:

```yaml
test:
  script:
    - npm ci
    - npx playwright install --with-deps
    - npx playwright test
  cache:
    key: sparta-store-$CI_COMMIT_REF_SLUG
    paths: [.sparta-store/]
    when: always
  artifacts:
    when: always
    paths: [sparta-report/]
    expose_as: "Test report"
```

`when: always` on the cache saves the store also when the tests failed.

Sharded:

```yaml
test:
  parallel: 4
  script:
    - npm ci
    - npx playwright install --with-deps
    - npx playwright test --shard=$CI_NODE_INDEX/$CI_NODE_TOTAL
  artifacts:
    when: always
    paths: [sparta-results/]

report:
  stage: .post
  when: always
  script:
    - npm ci
    - npx spart-report merge sparta-results -o merged
    - npx spart-report import merged
    - npx spart-report generate merged --history
    - npx spart-report prune --keep-launches 30 --keep-bundles 5
    - npx spart-report export junit merged -o junit.xml
    - npx spart-report gate merged --max-failures 0
  cache:
    key: sparta-store-$CI_COMMIT_REF_SLUG
    paths: [.sparta-store/]
    when: always
  artifacts:
    when: always
    paths: [sparta-report/]
    reports: { junit: junit.xml }
    expose_as: "Test report"
```

Each parallel job writes to its own `shard-N-of-M` folder inside `sparta-results/`, so the artifacts combine without clashing, and `merge` reads them from that one folder. Viewing: the artifact browser opens `sparta-report/index.html`; GitLab Pages gives a stable address.

A GitLab cache lives on the runner unless the runners share a distributed cache. With several runners and no shared cache, each has a store of its own, and a history has gaps; use a shared cache, or the service.

## Jenkins

Jenkins has no cache of its own. The store is archived with every build and copied from the last completed one, which needs the Copy Artifact plugin. A job that always runs in the same workspace and does not clean it needs neither step: the folder is still there.

Not sharded, with `history: true` in the config:

```groovy
pipeline {
  agent any
  stages {
    stage('Test') {
      steps {
        copyArtifacts(projectName: env.JOB_NAME, selector: lastCompleted(), filter: '.sparta-store/**', optional: true)
        sh 'npm ci'
        sh 'npx playwright install --with-deps'
        catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
          sh 'npx playwright test'
        }
      }
    }
    stage('Report') {
      steps {
        archiveArtifacts artifacts: '.sparta-store/**', allowEmptyArchive: true
        sh 'npx spart-report export junit -o junit.xml'
        junit 'junit.xml'
        publishHTML(target: [reportDir: 'sparta-report', reportFiles: 'summary.html', reportName: 'Test summary', keepAll: true])
        archiveArtifacts artifacts: 'sparta-report/**'
        sh 'npx spart-report gate --max-failures 0'
      }
    }
  }
}
```

`catchError` lets the stages after a failed test step run, and marks the build unstable. On a Windows agent write `bat` where the recipe has `sh`; the commands are the same.

Sharded, with the shards as parallel stages that hand their results over with `stash`:

```groovy
pipeline {
  agent none
  stages {
    stage('Test') {
      parallel {
        stage('Shard 1') {
          agent any
          steps {
            sh 'npm ci'
            sh 'npx playwright install --with-deps'
            catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
              sh 'npx playwright test --shard=1/2'
            }
            stash name: 'sparta-results-1', includes: 'sparta-results/**'
          }
        }
        stage('Shard 2') {
          agent any
          steps {
            sh 'npm ci'
            sh 'npx playwright install --with-deps'
            catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
              sh 'npx playwright test --shard=2/2'
            }
            stash name: 'sparta-results-2', includes: 'sparta-results/**'
          }
        }
      }
    }
    stage('Report') {
      agent any
      steps {
        sh 'npm ci'
        unstash 'sparta-results-1'
        unstash 'sparta-results-2'
        copyArtifacts(projectName: env.JOB_NAME, selector: lastCompleted(), filter: '.sparta-store/**', optional: true)
        sh 'npx spart-report merge sparta-results -o merged'
        sh 'npx spart-report import merged'
        sh 'npx spart-report generate merged --history'
        sh 'npx spart-report prune --keep-launches 30 --keep-bundles 5'
        archiveArtifacts artifacts: '.sparta-store/**', allowEmptyArchive: true
        sh 'npx spart-report export junit merged -o junit.xml'
        junit 'junit.xml'
        publishHTML(target: [reportDir: 'sparta-report', reportFiles: 'summary.html', reportName: 'Test summary', keepAll: true])
        archiveArtifacts artifacts: 'sparta-report/**'
        sh 'npx spart-report gate merged --max-failures 0'
      }
    }
  }
}
```

Viewing: Jenkins' default content security policy blocks all JavaScript in published HTML, so the recipe publishes `summary.html`, which needs none. The full report works after download, from a Jenkins Resource Root URL, or from the service. Do not weaken the policy globally for this.

## With the service

Replace the report job's `generate` step, or add to it:

```bash
SPARTA_TOKEN=$TOKEN npx spart-report upload sparta-results --server https://sparta.example.com --project shop
```

Store the token as a pipeline secret. The project must exist on the service first; [Hosting the service](service.md) covers starting the service, creating the project and the token, and who can read the reports.

Uploads from several shards and pipelines join one launch, so each shard job can upload its own results. A launch from a pipeline is shown as open until it is closed in the service, which needs a signed-in person with the maintainer role. `spart-report launch close` closes a launch in a history store on disk, not in the service.

The service keeps the history itself, so a pipeline that uploads needs neither the option `history` nor a store folder.
