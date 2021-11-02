> # Introduction
The document's purpose is to provide the step-by-step guide for using BuildBen Agent in CI/CD scripts.

For special requirements for Jenkins pipeline scripting, please refer to [Jenkins pipeline configuration](https://github.com/buildben/docs/wiki/Jenkins-pipeline-configuration) document. 

The assumption is that BuildBen was deployed in the customer's K8S cluster in the dedicated namespace as described in the [Buildben Trial Version Helm Chart Deployment Guide](https://github.com/buildben/docs/wiki/BuildBen-Trial-Version-Helm-Chart-Deployment-Guide) document; and the information described in the [Post deployment](https://github.com/buildben/docs/wiki/BuildBen-Trial-Version-Helm-Chart-Deployment-Guide#post-deployment-steps) steps section of this document is available.

> # Usage Steps
**1.** Download the latest BuildBen CI agent. Use the link to BuildBen CI agent link from [Post deployment](https://github.com/buildben/docs/wiki/BuildBen-Trial-Version-Helm-Chart-Deployment-Guide#post-deployment-steps) section, step #3 of the [Buildben Trial Version Helm Chart Deployment Guide](https://github.com/buildben/docs/wiki/BuildBen-Trial-Version-Helm-Chart-Deployment-Guide) document.

`curl <BUILDBEN_CI_AGENT_URL>/ci_agent_stable_latest -o buildben`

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

* JOB_NAME

Required. CI/CD job/project name
 
* BRANCH_NAME

Required. Used in the job SCM branch name.

* BUILDBEN_SKIP_UNITS

Optional can be populated with a comma-separated list of test classes to be skipped during execution. Please contact BuildBen support for each technology requirement.

* SOURCES_DIR

Optional, source code directory absolute location in case BuildBen CI agent was not downloaded and put inside the project source code directory itself.

**4.** Prefix the regular commands used for tests/compilation execution with `buildben` executable agent name.

`./buildben mvn surefire:test --settings=settings.xml`

`./buildben npx playwright test`

etc.
