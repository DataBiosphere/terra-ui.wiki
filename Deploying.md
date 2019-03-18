### Terra's deploys are handled by CircleCI.

#### Dev
Dev is deployed after every merge. Branches are deployed if they have an open PR.  
These deploy processes are documented [here](https://github.com/DataBiosphere/saturn-ui/blob/dev/.circleci/config.yml), including requirements of passing tests.

#### Prod
Prod is deployed every weekday morning, by finding the artifact in Circle from the most recent Dev deploy.  
This process is documented [here](https://github.com/DataBiosphere/saturn-ui-prod-deploy/blob/master/.circleci/config.yml).

### Manual deploys (prod)
1. Try going to [the circle page for the deploy repo](https://circleci.com/gh/DataBiosphere/saturn-ui-prod-deploy/tree/master), clicking the latest deploy job, and hitting "Rerun workflow" in the top right.
2. If that doesn't work (Circle is down, etc), follow the deploy steps from the config files linked above:
    ```bash
    $ npm install
    $ npm run build
    $ gcloud app deploy --project=bvdp-saturn-prod --promote --quiet
    ```
3. If you don't have permission for either of these steps, find someone who does.
    * Seek out someone from [@DataBiosphere/broadadmin](https://github.com/orgs/DataBiosphere/teams/broadadmin) or [@DataBiosphere/terra-devs](https://github.com/orgs/DataBiosphere/teams/terra-devs)