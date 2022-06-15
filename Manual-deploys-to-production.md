1. Try going to [the CircleCI page for the saturn-ui-prod-deploy repo](https://app.circleci.com/pipelines/github/DataBiosphere/saturn-ui-prod-deploy?branch=dev), clicking the latest deploy job, and hitting "Rerun workflow" in the top right. Note that the commit to dev needs to have the `integration-tests-alpha` and `integration-tests-staging` jobs pass in [this](https://app.circleci.com/pipelines/github/DataBiosphere/terra-ui) circle-ci page for the prod-deploy job to promote it.
45091
2. If that doesn't work (CircleCI is down, etc), follow the deploy steps from the config files linked above:
    ```bash
    $ yarn install
    $ yarn build
    $ gcloud app deploy --project=bvdp-saturn-prod --promote --quiet
    ```
3. If you don't have permission for either of these steps, find someone who does. Seek out someone from [@DataBiosphere/SaturnDeployers](https://github.com/orgs/DataBiosphere/teams/saturndeployers) or [@DataBiosphere/broadadmin](https://github.com/orgs/DataBiosphere/teams/broadadmin).