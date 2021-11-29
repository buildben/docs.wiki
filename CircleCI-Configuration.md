To use the Buildben platform with CircleCI pipeline, need:

**1.** Connect CircleCI to the user which has access to the GitHub project repository

**2.** Create ".circleci/config.yml" folder at the base repository to insert the following

**3.** Indicate the CircleCI platform version at the top of the file

  Example:

  ```version: 2.1```

**4.** Supply the following environment variables at the upper level (parameters - see syntax example at **11**)

* BUILDBEN_HOST_URL

  Required,  Buildben backend link, copied in step #8 of the Buildben Trial Version EKS Cluster Installation section

  Example:
  ```http://axxxxx531ff9a194eggfg4566-4556677.eu-central-1.elb.amazonaws.com:8080```

* BUILDBEN_S3_REGION

  Required, ```eu-central-1```. Value to be changed in case the different region is used.

* BUILDBEN_S3_BUCKET_NAME

  Required, ```buildben-repo```. Please do not change the name.

* BUILDBEN_S3_ACCESS_KEY_ID

  Required, ```buildben```. Please do not change the name

* BUILDBEN_S3_SECRET_ACCESS_KEY

  Required, ```buildben```. Please do not change the name

* BUILDBEN_MINIO_URL

  Required,  Buildben MinIO link, copied in step #9 of the Buildben Trial Version EKS Cluster Installation section

  Example:
  ```http://44hfmdm123412csdfsdfsds-0090901.eu-central-1.elb.amazonaws.com:9000```

* BUILDBEN_SKIP_UNITS

  Optional, can be populated with a comma-separated list of test classes to be skipped during execution. Please contact Buildben support for each technology requirement.

* SOURCES_DIR

  Optional, source code directory absolute location in case Buildben agent was not downloaded and put inside the project source code directory itself.

**5.** Choose an execution environment in which the job will run

  Example:

  ```docker:```

**6.** Choose the **first** image which will be the primary container (where all execution occures)

  Example:

  ```- image: cimg/openjdk:8.0.232```

[These primary images can be chosen from here](https://circleci.com/developer/images)

After choosing the primary image, the image-tag can be changed with tags from the next opened window.

There's an option to add more images under the primary image as "service images" for services within the primary container

  Example:

  ```- image: circleci/postgres:9.6.5-alpine-ram```

**7.** Checkout the code from the repository

  Example:

  ```- checkout```

**8.** Download Buildben agent and apply the execute permissions to it

```curl https://buildben-repo.s3.eu-central-1.amazonaws.com/agent -o buildben```

```chmod +x buildben```

**9.** Prefix the regular commands used for tests/compilation execution with buildben executable agent name.

```./**buildben** mvn surefire:test --settings=settings.xml```

**10.** After committing the changes to the **config.yml** file, a build is being triggered in the CircleCI website

**11.** [CircleCI pipeline example](https://github.com/buildben/docs/blob/main/CircleCi_Config.yml)
