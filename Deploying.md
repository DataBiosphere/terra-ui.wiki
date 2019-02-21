### Terra's deploys are handled by CircleCI.

#### Dev
Dev is deployed after every merge. Branches are deployed if they have an open PR.  
These deploy processes are documented [here](https://github.com/DataBiosphere/saturn-ui/blob/dev/.circleci/config.yml), including requirements of passing tests.

#### Prod
Prod is deployed every weekday morning, by finding the artifact in Circle from the most recent Dev deploy.  
This process is documented [here](https://github.com/DataBiosphere/saturn-ui-prod-deploy/blob/master/.circleci/config.yml).