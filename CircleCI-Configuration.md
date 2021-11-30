To use the Buildben platform with CircleCI pipeline, need:

**1.** Create ".circleci/config.yml" folder at the base repository to insert the following

    **2.** Indicate the CircleCI platform version at the top of the file

      Example:
      ```version: 2.1```

  **3.** Supply the following environment variables at the upper level (parameters - see syntax example at **12**)

  * BUILDBEN_AGENT_URL

    Required, Buildben agent link.

    Example:

    ```https://init-agent.<namespace-name>.<cluster-name>.buildben.io/executable```

  * BUILDBEN_HOST_URL

    Required,  Buildben backend link.

    Example:

    ```https://backend.<namespace-name>.<cluster-name>.buildben.io```

  * BUILDBEN_MINIO_URL

    Required,  Buildben MinIO link.

    Example:

    ```https://minio.<namespace-name>.<cluster-name>.buildben.io```

  * BUILDBEN_S3_REGION

    Required, Change according to selected region.

    Example:

    ```eu-central-1```

  * BUILDBEN_S3_BUCKET_NAME

    Required, Please do not change the name.

    ```buildben-repo```

  * BUILDBEN_S3_ACCESS_KEY_ID

    Required, Please do not change the name

    ```buildben```

  * BUILDBEN_S3_SECRET_ACCESS_KEY

    Required, Please do not change the name

    ```buildben```

  * SOURCES_DIR

    Optional, source code directory absolute location. (provide in case Buildben agent was not downloaded and put inside the project source code directory itself.

  * BUILDBEN_SKIP_UNITS

    Optional, can be populated with a comma-separated list of test classes to be skipped during execution.

    **Feel free to contact Buildben support for each technology requirement.**

  **4.** Choose an execution environment in which the job will run

     Example: ```docker:```

  **5.** Choose the **primary** image container, it can be any linux based image

     Example: ```- image: cimg/base:2021.11```

     [Convenience Images can be chosen from here](https://circleci.com/developer/images)

  **6.** Checkout the code from the repository

     Example: ```- checkout```

  **7.** Download Buildben agent and apply the execute permissions to it

    ```curl BUILDBEN_AGENT_URL -o buildben```

    ```chmod +x buildben```

  **8.** Prefix the regular commands used for tests/compilation execution with buildben executable agent name.

    ```./buildben mvn surefire:test --settings=settings.xml```

**9.** Connect CircleCI to the user which has access to the GitHub project repository

**10.** Configure your project with the config.yml file (from step 2) in CircleCI`s website by clicking "Set Up Project" in "Projects".

**11.** After making changes to the **config.yml** file, a build is being triggered in the CircleCI website

**12.** [CircleCI pipeline example](https://github.com/buildben/docs/blob/main/CircleCi_Config.yml)