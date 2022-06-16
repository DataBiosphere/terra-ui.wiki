1. Try going to [the CircleCI page for the saturn-ui-prod-deploy repo](https://app.circleci.com/pipelines/github/DataBiosphere/saturn-ui-prod-deploy?branch=dev), clicking the latest deploy job, and hitting "Rerun workflow" in the top right. Note that the commit to dev needs to have the `integration-tests-alpha` and `integration-tests-staging` jobs pass in [this](https://app.circleci.com/pipelines/github/DataBiosphere/terra-ui) circle-ci page for the prod-deploy job to promote it.

<img width="1419" alt="image" src="https://user-images.githubusercontent.com/6465084/173918647-7124b8ca-81bb-4cf9-b1d1-663008f5676c.png">

### WARNING!!!
The instructions below are untested. After a failed deploy, I added the `cp config/prod.json build/config.json` command based on inspection of the CircleCI config. If you need to use these instructions, be very careful to test, and be ready to rollback if it doesn't work. -Brian Reilly

2. If that doesn't work (CircleCI is down, etc), follow the deploy steps from the config files linked above:
    ```bash
    $ yarn install
    $ yarn build
    $ cp config/prod.json build/config.json
    $ gcloud app deploy --project=bvdp-saturn-prod --promote --quiet
    ```
3. If you don't have permission for either of these steps, find someone who does. Seek out someone from [@DataBiosphere/SaturnDeployers](https://github.com/orgs/DataBiosphere/teams/saturndeployers) or [@DataBiosphere/broadadmin](https://github.com/orgs/DataBiosphere/teams/broadadmin).