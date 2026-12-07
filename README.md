# jsm-deployment-tracking-demo

Demo billing API showing **GitHub Actions → Jira Service Management change tracking**.

Every deploy to the GitHub environment `production` automatically creates a **Change** work item
in the JSM service space connected to the service referenced in `.jira/config.yml`
(via the GitHub for Atlassian app). No webhooks or automation rules are needed.

Pipeline: `build` (npm test) → `deploy-staging` → `deploy-production`.


Deployment chain test 1 (2026-12-04T20:03 UTC).


Deployment chain test 2 (2026-12-04T20:04 UTC).


Deployment chain test 3 (2026-12-07T05:45 UTC).
