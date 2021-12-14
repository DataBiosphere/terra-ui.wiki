**Note:** This page is linked to from the [Application Vulnerability Management - Process Improvement Proposal](https://docs.google.com/document/d/15wu7AZimo66Av70tB-E0CtHLlsBs2d31zEwoPPuaww8/edit?ts=601d8eaa#heading=h.rvrv1xx2mbyy).

# Team Rotation
We rotate the responsibility for handling maintenance for the Terra UI codebase amongst teams. 

## Responsibilities
* Handling security updates
* General maintenance requests that are not tied to a specific project
* Triaging integration test failures
  * The maintaining team is responsible for looking at test failures and assigning them appropriately.
  * If the failure is flaky due to shared resources (including the testing infrastructure) the maintaining team would take ownership of the fix.

## Schedule
* Q1: Batch - Workflows
* Q2: App Services
* Q3: Cloud Integrations
* Q4: Interactive Analysis

# Service Account Key Rotation
Every three months, the service account key used by CircleCI to deploy Terra UI to `prod` needs to be rotated for security purposes, by the maintaining team. The steps below describe the process:
* Having logged in with your `@firecloud.org` account, go to Google Cloud Console's [CircleCI Service Account Keys page](https://console.cloud.google.com/iam-admin/serviceaccounts/details/114370214435665611415/keys?project=bvdp-saturn-prod) of the `IAM & Admin` section for project `BVDP Saturn Prod`.
* Click on the `ADD KEY` button.
* Select `Create new key`.
* Make sure `JSON` is selected as key type, and click on `CREATE`.
* Make sure the `.json` file was downloaded onto your computer.
* Create a new browser tab, and go to CircleCI's [Environment Variables page](https://app.circleci.com/settings/project/github/DataBiosphere/saturn-ui-prod-deploy/environment-variables?return-to=https%3A%2F%2Fapp.circleci.com%2Fpipelines%2Fgithub%2FDataBiosphere%2Fsaturn-ui-prod-deploy%2F579%2Fworkflows%2Fbb673b74-e9c6-4b7d-a659-c3c03ff35537%2Fjobs%2F2134).
