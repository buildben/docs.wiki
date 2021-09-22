# Introduction
The document's purpose is to provide the step-by-step guide for Buildben Trial Version EKS Cluster installation in the AWS environment using an `ec2` instance with `Amazon Linux 2` operating system.

**Buildben Trial Version is limited to a maximum of 3 parallel execution processes.**

Buildben Trial Version EKS cluster consists of backend service, PostgreSQL database, MinIO cluster, and 3 worker agents.

# Prerequisites

The executor should have the full admin permissions for the AWS account resources and log in and execute sudo commands on the dedicated `ec2` instance.
Access key to be generated for the executor admin user to be used in `aws-cli` configuration on the `ec2` instance and Jenkins pipeline script.

The following software is to be installed on the `ec2` instance:
* `eksctl`
* `kubectl`
* `helm`

`aws-cli` on `ec2` insurance to be configured with executor admin user credentials.
Appendix A describes in detail the required steps/commands/settings for each requirement.