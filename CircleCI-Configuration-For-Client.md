To use the Buildben platform with CircleCI pipeline, need:

**1.** Supply the following environment variables at the upper level (parameters - see example at **6**)

* BUILDBEN_HOST_URL

    Required, Buildben backend link

    Example:
    ```http://axxxxx531ff9a194eggfg4566-4556677.eu-central-1.elb.amazonaws.com:8080```

* BUILDBEN_S3_REGION

    Required, Value can change according to selected region.

    Example:
    ```eu-central-1```

* BUILDBEN_S3_BUCKET_NAME

    Required, Please do not change the name.

    Example:
    ```buildben-repo```

* BUILDBEN_S3_ACCESS_KEY_ID

    Required, Please do not change the name.

    Example:
    ```buildben```

* BUILDBEN_S3_SECRET_ACCESS_KEY

    Required, Please do not change the name.

    Example:
    ```buildben```

* BUILDBEN_MINIO_URL

    Required, Buildben MinIO link.

    Example:
    ```http://44hfmdm123412csdfsdfsds-0090901.eu-central-1.elb.amazonaws.com:9000```

* SOURCES_DIR

    Optional, source code directory absolute location. (specify if downloaded Buildben agent was not placed inside the project source code directory itself)

* BUILDBEN_SKIP_UNITS

    Optional, can be populated with a comma-separated list of test classes to be skipped during execution. 

  **Feel free to contact Buildben support for each technology requirement.**

**2.** Choose an execution environment in which the job will run

Example:

```docker:```

**3.** Choose the **primary** image container.

Example: for the example maven project at **6**

```- image: cimg/openjdk:8.0.232```

[These primary images can be chosen from here](https://circleci.com/developer/images)

**4.** Download Buildben agent and apply the execute permissions to it

```curl https://buildben-repo.s3.eu-central-1.amazonaws.com/agent -o buildben```

```chmod +x buildben```

**5.** Prefix the regular commands used for tests/compilation execution with buildben executable agent name.

  Example:
  ```./**buildben** mvn surefire:test --settings=settings.xml```

**6.** [CircleCI pipeline example](https://github.com/buildben/docs/blob/main/CircleCi_Config.yml)
