To use the Buildben platform from within the Jenkins pipeline, need:

**1.** Supply the following environment variables at the upper level

* BUILDBEN_HOST_URL

Required,  Buildben backend link, copied in step #8 of the Buildben Trial Version EKS Cluster Installation section

Example:
```http://axxxxx531ff9a194eggfg4566-4556677.eu-central-1.elb.amazonaws.com:8080```

1. * 1. BUILDBEN_S3_REGION
1. * 1. Required, "eu-central-1". Value to be changed in case the different region is used.

1. * 1. BUILDBEN_S3_BUCKET_NAME
1. * 1. Required, "buildben-repo". Please do not change the name.

1. * 1. BUILDBEN_S3_ACCESS_KEY_ID
1. * 1. Required, "buildben". Please do not change the name

1. * 1. BUILDBEN_S3_SECRET_ACCESS_KEY
1. * 1. Required, "buildben". Please do not change the name

1. * 1. BUILDBEN_MINIO_URL
1. * 1. Required,  Buildben MinIO link, copied in step #9 of the Buildben Trial Version EKS Cluster Installation section
1. * 1. Example:
1. * 1. http://44hfmdm123412csdfsdfsds-0090901.eu-central-1.elb.amazonaws.com:9000

1. * 1. BUILDBEN_SKIP_UNITS
1. * 1. Optional can be populated with a comma-separated list of test classes to be skipped during execution. Please contact Buildben support for each technology requirement.

1. * 1. SOURCES_DIR
1. * 1. Optional, source code directory absolute location in case Buildben Jenkins agent was not downloaded and put inside the project source code directory itself.

**2.** Download Buildben Jenkins agent and apply the execute permissions to it

```curl https://buildben-repo.s3.eu-central-1.amazonaws.com/agent -o buildben```

```chmod +x buildben```

**3.** Prefix the regular commands used for tests/compilation execution with buildben executable agent name.

```./buildben mvn surefire:test --settings=settings.xml```