> # Introduction
The document's purpose is to provide the step-by-step guide for using standalone BuildBen worker agent to parallel jobs in BuildBen CI/CD Booster Platform.

The assumption is that BuildBen worker agent will be deployed on machines running OS Linux. 

> # Usage Steps
**1.** Download the latest BuildBen worker agent.

`curl https://buildben-trial.s3.eu-central-1.amazonaws.com/worker_agents/worker_agent_stable_latest -o buildben`

**2.** Modify the execution permission of the downloaded file

`chmod +x buildben`

**3.** Set the following environment variables

* BUILDBEN_HOST_URL

Required,  BuildBen backend link from [Post deployment](https://github.com/buildben/docs/wiki/BuildBen-Trial-Version-Helm-Chart-Deployment-Guide#post-deployment-steps) section, step #1 of the [BuildBen Trial Version Helm Chart Deployment Guide](https://github.com/buildben/docs/wiki/BuildBen-Trial-Version-Helm-Chart-Deployment-Guide) document.

* BUILDBEN_MINIO_URL

Required,  BuildBen MinIO link from [Post deployment](https://github.com/buildben/docs/wiki/BuildBen-Trial-Version-Helm-Chart-Deployment-Guide#post-deployment-steps) section, step #2 of the [BuildBen Trial Version Helm Chart Deployment Guide](https://github.com/buildben/docs/wiki/BuildBen-Trial-Version-Helm-Chart-Deployment-Guide) document.

* BUILDBEN_S3_REGION = `"eu-central-1"`

Required

* BUILDBEN_S3_BUCKET_NAME = `"buildben-repo"`

Required

* BUILDBEN_S3_ACCESS_KEY_ID = `"buildben"`

Required

* BUILDBEN_S3_SECRET_ACCESS_KEY = `"buildben"`

Required

**4.** Start `buildben` executable agent in a background.

`./buildben &`
