# Rule 1: Test coverage

Is the changed code covered by tests, and what did the author do? PR CI has no coverage report, so judge by reading.

For each production change (new or changed methods, branches, error paths, proto or config changes):

- Does a test added or changed in this PR exercise it? Cite the test (file and method).
- If only an existing test is said to cover it, read that test. Does it really reach the new code?
- Do the tests assert behaviour (not just "no exception") and cover the failure or edge case, not only the happy path?
- Bug fix: would the test have failed before the fix?
- Right level: a unit test where possible, a `MiniOzoneCluster` test only when a cluster is needed.
- Flakiness risks: `Thread.sleep`, hard-coded ports or paths, no cleanup.

Non-Java changes: shell scripts need `bats` tests, Python scripts need `pyunit` tests, and CLI or end-to-end behaviour needs a Robot smoketest under `hadoop-ozone/dist/src/main/smoketest`.

No tests needed for pure refactors, logging, comments, docs, or build-only changes. Say so instead of asking for tests.

Report: what the author did, what is missing, and which test to add.
