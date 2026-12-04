# SparkDiff report

Report a check to SparkDiff: its name and how it ended, or that it is
coming or running. The check shows on the Spark whose revision is the
commit the run is on.

## The workflow

Once revision refs are turned on for the repository, SparkDiff pushes each
revision of a Spark as a branch named `spark/<change>/<rev>`, so a workflow
that runs on every branch push runs on it. This one reports the check
`unit tests`; put your test command where `go test ./...` is:

<!-- spark-report:example:begin -->
```yaml
name: CI
on:
  push:
    branches: ["**"]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: go test ./...

  report:
    needs: test
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Report unit tests to SparkDiff
        uses: sparkdiff/report@v0.4.0
        with:
          token: ${{ secrets.SPARKDIFF_TOKEN }}
          name: unit tests
          status: ${{ needs.test.result == 'success' && 'success' || needs.test.result == 'failure' && 'failure' || 'error' }}
          summary: go test ./...
```
<!-- spark-report:example:end -->

The report runs in a job of its own that checks out nothing, so the job
holding the reporting token never runs your repository's code. A test job
that was cancelled, timed out or never ran is reported as `error`. Send
`skipped` only when your pipeline decided the check had nothing to run for
this commit: a repository can let a skipped check pass.

## Before a check finishes

A check can say it is coming before it starts, and say it is running. This
job, at the start of the same workflow, announces two checks and reports
one of them as running; the report job above then says how it ended:

<!-- spark-report:progress:begin -->
```yaml
  started:
    runs-on: ubuntu-latest
    steps:
      - uses: sparkdiff/report@v0.4.0
        with:
          token: ${{ secrets.SPARKDIFF_TOKEN }}
          announce: |
            unit tests
            lint
      - uses: sparkdiff/report@v0.4.0
        with:
          token: ${{ secrets.SPARKDIFF_TOKEN }}
          name: unit tests
          status: running
```
<!-- spark-report:progress:end -->

A running report can carry how far along the check is, as `done` of
`total` or as `percent`. A check may report running once every ten
seconds; one sent sooner is not recorded. An announce or a running report
that SparkDiff did not record never fails the job, an empty secret
included, unless the step itself is written wrong (an input that is not a
number, or inputs that do not go together).

## The reporting token

<!-- spark-report:setup:begin -->
The workflow reads one secret, `SPARKDIFF_TOKEN`: the repository's
reporting token. The token is made in the repository's settings in
SparkDiff and shown once; store it on GitHub as the repository secret
`SPARKDIFF_TOKEN`. It reports checks for that repository and does nothing
else.
<!-- spark-report:setup:end -->

## The progress token

The repository's settings in SparkDiff also make a progress token, beside
the reporting token, and show it once. It can say a check is running and
how far along it is, and it can never report a result, so it is the one
to give the job that runs your tests. Store it as a second secret, here
`SPARKDIFF_PROGRESS_TOKEN`, and pass it as `token`. This test job sends
`done` of `total` between its two parts:

<!-- spark-report:progress-token:begin -->
```yaml
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: go test ./store/...
      - uses: sparkdiff/report@v0.4.0
        with:
          token: ${{ secrets.SPARKDIFF_PROGRESS_TOKEN }}
          name: unit tests
          status: running
          done: 1
          total: 2
      - run: go test ./api/...
```
<!-- spark-report:progress-token:end -->

The progress shows on a check from when the reporting token announces it
or reports it running, as the `started` job does, until the reporting
token reports how it ended.

The step's log says `unit tests: running, 1 of 2 (progress recorded)` when
SparkDiff recorded the report, and `not recorded:` with the reason when it
did not.

## Land signals

After a Spark lands, a deploy can say what happened to the landed commit:
that a run started, how each of its steps went, and how the run ended. The
run shows on every Spark landed after the last earlier commit where a run
of the same name succeeded, up to and including the run's own commit. With
no such commit, it shows on the last Spark landed at or before its own. It
is reported with the same
reporting token, by the program in the image, `spark-report`. A deploy
script's three calls:

<!-- spark-report:land-signals:begin -->
```sh
spark-report --run "Deploy web" --start
spark-report --run "Deploy web" --step rollout --place 1 --state succeeded \
  --text "Running on 30 of 30 hosts" --measure 30 --of 30 --unit hosts
spark-report --run "Deploy web" --end succeeded
```
<!-- spark-report:land-signals:end -->

The commit is the one the pipeline runs on, as for a check. It is on the
first-parent history of a branch Sparks land on (a merge commit is on it,
the commits the merge brought in are not), at most 10,000 commits after the
landing before it, if there is one, and at most 20,000 commits before the
next landing or the branch's tip. A run is named by `--run` and by the pipeline's own run
id with its retry count (`GITHUB_RUN_ID` with `GITHUB_RUN_ATTEMPT`,
`CI_PIPELINE_ID` with `CI_JOB_RETRY_COUNT`, `BUILDKITE_BUILD_ID` with
`BUILDKITE_RETRY_COUNT`, or `CIRCLE_WORKFLOW_ID`), so a call made again
reaches the same run and a retry starts a new one. `--run-key` names a run
where none of those is set, or where the pipeline's id does not change on a
retry. On GitHub, re-running one job gives the whole workflow run a new
attempt, so a run whose start and end are in different jobs keeps one key
only when it is named by the run id alone:

```sh
spark-report --run "Deploy web" --run-key "$GITHUB_RUN_ID" --start
```

A step has a place, 1 to 50, and a state: `queued`, `running`, `failed`,
`succeeded` or `skipped`. A step that ended stays as it ended. `--text` is
one line, `--url` a link, and `--measure` a number with its `--unit`, with
`--of` for a share of a whole or `--budget` for a timing held to a budget.
`--end` is `succeeded` or `failed`, and a run that ended takes no further
report. A run's report that SparkDiff did not record never fails the job:
it prints one line saying so and why, and the step exits 0. Only a call
written wrong exits 2: a flag the program does not have, a value its flag
cannot read, such as a place that is not a number, a word that belongs to
no flag, or flags that do not go together. Version 0.4.0 is the first with these flags.

## Inputs

| Input | Required | What it is |
|---|---|---|
| `token` | yes | The repository's reporting token, `${{ secrets.SPARKDIFF_TOKEN }}`, or in the job that runs your tests its progress token. |
| `name` | unless `announce` is given | The check's name, as SparkDiff shows it, at most 100 bytes. |
| `status` | unless `announce` is given | `running`, `success`, `failure`, `error`, `skipped` or `pending`. |
| `summary` | no | One line saying what ran and what it said. |
| `url` | no | A link to the run. Defaults to this workflow run's page. |
| `commit` | no | The commit the check ran on. Defaults to the commit this run is on. |
| `done` | no | With `total`, while the status is `running`: how many are done. |
| `total` | no | With `done`, while the status is `running`: how many there are. |
| `percent` | no | While the status is `running`, in place of `done` and `total`: 0 to 100. |
| `announce` | no | The checks that will report on this commit, one name per line, at most 50. Given alone, with the token. |
