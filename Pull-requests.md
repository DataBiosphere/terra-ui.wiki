## Required reviews

Pull requests must be approved by at least two people. At least one of those reviews must be from a member of the [Terra UI Code Owners group](https://github.com/orgs/DataBiosphere/teams/terra-ui-code-owners) (a reviewer from this group will be automatically assigned when a PR is opened).

## Tests

Integration tests against the dev environment will automatically be run when a PR is opened. Currently, branch protection rules do not require tests to pass in order for a PR to be merged. However, the general expectation is that tests should pass before merging. In the case of flaky test failures that are apparently unrelated to the PR, re-running the tests a few times is preferred over merging with failing tests. If there is a test or tests that are known to be frequently or consistently failing it's fine to merge with those tests failing.