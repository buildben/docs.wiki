# Access Key generation

**1.** Open IAM Service and click on the Users link on the left menu.

![Access Key generation](https://buildben-docs-sources.s3.eu-central-1.amazonaws.com/akey1.png)

**2.** Select admin user and open the Security Credentials tab.

![Access Key generation](https://buildben-docs-sources.s3.eu-central-1.amazonaws.com/akey2.png)

**3.** Click on the Create access key button.

**4.** In the open popup window
* Click on Download .csv file button to store the creds file locally.
* Click on Show link near the Secret access key.

![Access Key generation](https://buildben-docs-sources.s3.eu-central-1.amazonaws.com/akey3.png)

* Copy Access key ID and Secret access key for the future use.

![Access Key generation](https://buildben-docs-sources.s3.eu-central-1.amazonaws.com/akey3.png)


# aws cli configuration

Login to ec2 instance with executor admin user and run the following command:

```aws configure```

Enter the following values once prompted

```AWS Access Key ID [****************RS2F]:``` Access key ID copied in the step #4 of the Access Key generation section

```AWS Secret Access Key [****************bhMU]:```  Secret key copied in the step #4 of the Access Key generation section

```Default region name [eu-central-1]:``` press enter to use default region

```Default output format [None]: json```

# eksctl installation commands

Login to ec2 instance with executor admin user and download and extract the latest release of eksctl with the following command

```curl --silent --location```
