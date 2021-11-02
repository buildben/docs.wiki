> # Introduction
The document's purpose is to provide the step-by-step guide for BuildBen helm chart configuration to be deployed in [`minikube`](https://minikube.sigs.k8s.io/).

The assumption is that the customer will use its own [s3](https://aws.amazon.com/s3/) storage for jobs artifacts.

> # Helm Chart Configurations

**1.** Open `~/buildben/values.yaml` file for editing

**2.** For `BUILDBEN_LICENSE_KEY` key provide the value received from BuildBen support

**3.** In `Backend configuration` section find `env` entry

**3.1**. Uncomment lines for the following parameters:

* `BUILDBEN_SETUP_TYPE`

* `BUILDBEN_DB`

* `BUILDBEN_NOT_CREATE_BUCKETS`

**3.2**. Uncomment lines and provide values for the following parameters:

* `BUILDBEN_S3_REGION`

Your s3 bucket region location

* `BUILDBEN_S3_BUCKET_NAME`

Your s3 bucket name

* `BUILDBEN_S3_ACCESS_KEY_ID`

Your aws ACCESS_KEY_ID

* `BUILDBEN_S3_SECRET_ACCESS_KEY`

Your aws SECRET_ACCESS_KEY

* `BUILDBEN_MINIO_URL`

Your aws URL

**4.** In `Minio configuration` section find `minio` entry

**4.1**. For `enabled` parameter set value `false`