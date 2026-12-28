# Rule 2: New tests run in CI, in reasonable time

Check that every test added or changed in the PR actually ran in CI, and that CI time is fine.

## Find the CI run

- PRs against `master` (and the feature branches listed in `post-commit.yml`) are built in the contributor's **fork**. The workflow is `build-branch` (`.github/workflows/post-commit.yml`), which calls `full-ci` (`ci.yml`). The PR shows it as the check **`build-branch (fork)`**. Get the PR's check runs, then list that workflow's runs and jobs in the PR's **head repository**.
- PRs against other branches run `build-branch` on the PR itself in apache/ozone.
- Confirm the run is for the PR's **current head commit**. If not, it is stale: say so and do not judge from it.
- No run, still running, cancelled, or the check says "No fork run for this commit" or "Workflows are disabled on the fork": report it and mark the rest Not verified. A missing run is only fine for docs-only PRs.

## Did each new test run?

The file name must match `Test*.java` (surefire include). `FooTest` never runs. Then find the job by where the test lives (job names are `<name> (<split>)`):

| Test lives in | Job that runs it |
|---|---|
| `hadoop-ozone/integration-test` (module `ozone-integration-test`) | `integration (<profile>)`: `client`, `container`, `om`, `snapshot`, `filesystem`, `hdds` or `ozone`, chosen by package from the `test-<profile>` profiles in `pom.xml` |
| Any other module with `src/test/java` (for example `ozone-manager`, `hdds-server-scm`, `ozone-integration-test-recon`, `-s3`, `-tools`, `-freon`) | `junit (<module>)` |
| A test tagged `@Flaky`, in any module | `integration (flaky)` only. Failing tests are re-run up to 5 times, so it can pass on a re-run |
| Robot smoketests (`hadoop-ozone/dist/src/main/smoketest`), docker-compose | `acceptance (<suite>)` |
| Kubernetes definitions | `kubernetes (<suite>)` |
| Shell or Python scripts | the `bats` or `pyunit` job |
| PR changes only test files | a job named plain `integration` (no split, `specific-tests` in `ci.yml`) runs just the changed classes |

A test is **not run** in CI if it is:
- tagged `@Slow` or `@Unhealthy` (or a benchmark): these are excluded from every split (`unstable-test-groups` in `pom.xml`)
- `@Disabled`
- in a package that no `test-<profile>` include in `pom.xml` matches

The tag annotations are in `org.apache.ozone.test.tag`.

Prove it from the job (it exists and was not skipped). Then check its **Test Summary**: it gives totals and lists only failed, flaky and skipped tests, so a new test under SKIPPED did not run, and a passing test is not named, so confirm it in the job log. Say which evidence you used.

## Time

- Compare each job's duration with its `timeout-minutes` in `ci.yml`. At the last check: `integration` 90, `junit` 60, `acceptance` 60, `kubernetes` 10. Flag anything at 80% or more of its timeout.
- Compare with a recent successful run of the same job in the `build-default-branch` workflow (`schedule-main-build.yml`), which runs `full-ci` on `master` about every 4 hours. Flag a jump of more than about 20%.
- Per-test limits: JUnit's default timeout is 5 minutes per test, and a surefire fork is killed after 20 minutes.
- Look at the new tests for a `MiniOzoneCluster` started per test method, long sleeps, and large timeouts.
- For a new integration test, suggest running the `flaky-test-check` workflow (`intermittent-test-check.yml`) on the fork.

CI changes often. If unsure, read `.github/workflows/ci.yml` and `post-commit.yml` at the PR's base branch.
