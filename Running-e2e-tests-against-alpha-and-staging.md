Manually running tests against alpha and staging is mostly useful for smoke testing after an update to one or more backend services in those environments. For changes to Terra UI, e2e tests are automatically run against staging on every commit to the `dev` branch.

Login to CircleCI.

Navigate to https://app.circleci.com/pipelines/github/DataBiosphere/terra-ui?branch=dev and click the "Trigger Pipeline" button.

![Screen Shot 2022-09-15 at 1 55 25 PM](https://user-images.githubusercontent.com/1156625/190476104-b1eb7ed9-0b92-47ac-ab67-51e5b3a6df4c.png)

Click "Add Parameters" in the popup and add a parameter named "workflow_to_run". The value should be either "integration-tests-alpha" or "integration-tests-staging", depending on which environment you want to run tests against.

![Screen Shot 2022-09-15 at 10 36 15 AM](https://user-images.githubusercontent.com/1156625/190476279-2d30f5cc-367a-496c-baef-bd9ce3fdf668.png)
