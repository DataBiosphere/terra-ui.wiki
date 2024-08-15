Production deployments of `terra-ui` are handled by a separate repo `saturn-ui-prod-deploy` and happen through this [circle-ci](https://app.circleci.com/pipelines/github/DataBiosphere/saturn-ui-prod-deploy?branch=dev) job. 

If you need to quickly rollback terra-ui's version due to high-impact error (instead of rolling forward with a revert which can take an hour to be in prod) you can manually change the version in the GCP console, this process is outlined below:

[saturn-ui-prod-deploy rollback process](https://github.com/DataBiosphere/saturn-ui-prod-deploy/?tab=readme-ov-file#saturn-rollback-procedure)

You may also want to consider [forcing the update](https://github.com/DataBiosphere/terra-ui/wiki/Forcing-Updates) in this case