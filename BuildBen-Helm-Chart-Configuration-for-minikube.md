> # Introduction
The document's purpose is to provide the step-by-step guide for BuildBen helm chart configuration to be deployed in [`minikube`](https://minikube.sigs.k8s.io/).

The assumption is that the customer will use its own [s3](https://aws.amazon.com/s3/) storage for jobs artifacts.

> # Helm Chart Configurations

**1.** Open `~/buildben/values.yaml` file for editing

**2.** In B`ackend configuration` section find `env` entry

**3**. Uncomment lines

`- name: BUILDBEN_SETUP_TYPE`

`value: "STANDALONE"`

`- name: BUILDBEN_DB`

`value: "host=bb-pg port=5432 user=buildben password=buildben dbname=buildben sslmode=disable application_name=buildben_backend connect_timeout=5"`

`- name: BUILDBEN_NOT_CREATE_BUCKETS`

`value: OK`






**2.** For `BUILDBEN_LICENSE_KEY` key provide the value received from BuildBen support

## Deploy BuildBen helm chart

**1.** From the same directory, run the following command to install BuildBen helm chart

`helm upgrade --install -n <k8s_namespace_name> buildben -f values.yaml .`

**2.** Validate the process completion by the following command

`kubectl -n <k8s_namespace_name> get pods`

The expected output example: all pods are in `RUNNING` status.

## Post deployment steps

**1.** Run the following command to get the BuildBen backend link

`kubectl get svc -n <k8s_namespace_name> | grep 'buildben-backend ' | awk '{printf "http://%s:8080",}'`

Copy the printed link to be used in section [Usage Steps](https://github.com/buildben/docs/wiki/Using-BuildBen-CI-Agent-in-CI-CD-Scripts#usage-steps), step #3.a of the [Using BuildBen Agent in CI/CD Scripts](https://github.com/buildben/docs/wiki/Using-BuildBen-CI-Agent-in-CI-CD-Scripts) document (`BUILDBEN_HOST_URL` environment variable value).


**2.** Run the following command to get the BuildBen MinIO cluster link

`kubectl get svc -n <k8s_namespace_name> | grep 'buildben-minio ' | awk '{printf "http://%s:9000",}'`

Copy the printed link to be used in section [Usage Steps](https://github.com/buildben/docs/wiki/Using-BuildBen-CI-Agent-in-CI-CD-Scripts#usage-steps), step #3.b of the [Using BuildBen Agent in CI/CD Scripts](https://github.com/buildben/docs/wiki/Using-BuildBen-CI-Agent-in-CI-CD-Scripts) document (`BUILDBEN_MINIO_URL` environment variable value).


**3.** Run the following command to get the link to BuildBen agent used in CI platforms

`kubectl get svc -n <k8s_namespace_name> | grep 'bb-init-agent ' | awk '{printf "http://%s:8081",}'`

Copy the printed link to be used in section [Usage Steps](https://github.com/buildben/docs/wiki/Using-BuildBen-CI-Agent-in-CI-CD-Scripts#usage-steps)", step #1 of the [Using BuildBen Agent in CI/CD Scripts](https://github.com/buildben/docs/wiki/Using-BuildBen-CI-Agent-in-CI-CD-Scripts) document (replace `<BUILDBEN_CI_AGENT_URL>` placeholder).