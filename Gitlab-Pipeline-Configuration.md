To use the Buildben platform with Gitlab CI pipeline, need:

**1.** Create ".gitlab-ci.yml" file at the base Gitlab repository to insert the following

* Choose an image container, it can be any linux based image

  Example:
  ```
    image:
      name: ubuntu:latest
  ```

* Supply the following environment variables at the upper level (variables - see syntax example at **4**)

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

* Choose the wanted gitlab-runners (see **2** for creation explenation) for your project (**shared runners**, **specific runners**) by specifying the corresponding tags which will be assigned to the runners at creation time. **Note** that in the following example the tags are under "default", meaning that **all** jobs will wait for runners that have corresponding tags to run these jobs unless those tags were explicitly changed at the job level.

    Example:
     ```
      default:
        tags:
          - ci
     ```

  * To change the tag for a specific job just include the "tags:" with the wanted tag inside the wanted job.

* Download Buildben agent and apply the execute permissions to it

  ```curl BUILDBEN_AGENT_URL -o buildben```

  ```chmod +x buildben```

* Prefix the regular commands used for tests/compilation execution with buildben executable agent name.

  <code>./<b>buildben</b> mvn surefire:test --settings=settings.xml<code>

**2.** To create self specific runners:

  * [Install and start/stop the runners](https://docs.gitlab.com/runner/install/osx.html), additional installation data and requirements are at: Gitlab project > Settings > CI/CD > Runners.

  * Verify the runners:
    ```gitlab-runner verify```

**3.** After making changes to the **.gitlab-ci.yml** file, a build is being triggered in the Gitlab > CI/CD > Pipelines

**4.** [Gitlab pipeline example](https://github.com/buildben/docs/blob/main/.gitlab-ci.yml)