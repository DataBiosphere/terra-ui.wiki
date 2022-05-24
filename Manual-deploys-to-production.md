1. Try going to [the circle page for the deploy repo](https://app.circleci.com/pipelines/github/DataBiosphere/saturn-ui-prod-deploy?branch=dev), clicking the latest deploy job, and hitting "Rerun workflow" in the top right.
2. If that doesn't work (Circle is down, etc), follow the deploy steps from the config files linked above:
    ```bash
    $ yarn install
    $ yarn build
    $ gcloud app deploy --project=bvdp-saturn-prod --promote --quiet
    ```
3. If you don't have permission for either of these steps, find someone who does.
    * Seek out someone from [@DataBiosphere/broadadmin](https://github.com/orgs/DataBiosphere/teams/broadadmin) or [@DataBiosphere/terra-devs](https://github.com/orgs/DataBiosphere/teams/terra-devs)