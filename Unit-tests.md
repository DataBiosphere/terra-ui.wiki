Unit tests are located in the `src` directory (look for `*.test.js` files).

To run tests, run `yarn test` from the root directory. This starts a process that watches for changes in files and re-runs tests after a file is changed. To run tests once, use `yarn test --watchAll=false`. To generate a coverage report, use `yarn test --coverage --watchAll=false`.