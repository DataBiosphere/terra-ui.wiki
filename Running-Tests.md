Terra UI tests are broken up into two categories: unit tests and integration / end to end tests.

## Unit tests

Unit tests are located in the `src` directory (look for `*.test.js` files).

To run tests, run `yarn test` from the root directory. This starts a process that watches for changes in files and re-runs tests after a file is changed. To run tests once, use `yarn test --watchAll=false`. To generate a coverage report, use `yarn test --coverage --watchAll=false`.


## Integration / end to end tests

Integration and end to end tests are located in the `integration-tests` directory. These tests use [Puppeteer](https://pptr.dev/) to interact with Terra UI in a browser.

To run tests locally, start Terra UI with `yarn start` and then run `cd integration-tests && yarn test-local`.

To run a specific test, pass the test name as an argument (for example: `yarn test-local workspace-dashboard`).