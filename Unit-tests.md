Unit tests are located in the `src` directory side by side with the module that they test (the test for `some-module.js` should be named `some-module.test.js` and be located in the same directory as `some-module.js`).

To run tests, run `yarn test` from the root directory. This starts a process that watches for changes in files and re-runs tests after a file is changed. To run tests once, use `yarn test --watchAll=false`. To generate a coverage report, use `yarn test --coverage --watchAll=false`.

As part of the IRWG’s (Independent Release Working Group’s) effort to improve testing confidence, Terra UI is also shifting to greatly invest in unit tests, and reduce the reliance on end-to-end UI tests.

See:
  * [All Roads Lead to Unit Tests](https://broadworkbench.atlassian.net/wiki/spaces/DSPBLOG/blog/2022/08/02/2498691084/All+Roads+Lead+to+Unit+Tests)
  * [Testing Definitions](https://broadworkbench.atlassian.net/wiki/spaces/IRT/pages/2464251944/Definitions)

Unit tests are expected for new and modified code.

More info in:
  * [Unit Testing Guide - Typescript](https://docs.google.com/document/d/1bZ1uc6uSQ-CzydcVRDhcKpAqFIGh13yZNzu_lrSffqM/edit#)
  * [Unit Testing Guide - JavaScript](https://docs.google.com/document/d/1IUk0OfVs1C6FTrbHFEpim_u3UJWcdHONpX5f59tNp3Q/edit#)