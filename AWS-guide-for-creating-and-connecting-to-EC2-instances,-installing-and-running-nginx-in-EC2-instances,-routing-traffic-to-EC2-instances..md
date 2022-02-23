> # Creating EC2 instances.

**1.** Log in to AWS Management Console and open the Amazon EC2 console at https://console.aws.amazon.com/ec2

**2.** Click the Launch Instances button to choose and create your EC2 instance.

**3.** Choose an AMI (Amazon Machine Image).

**4.** Choose an instance Type.

**5.** In the next three steps, configure the instance to suit your requirements (Configure Instance, Add storage, Add tags).

**6.** Configure the security group with the network traffic protocols, add more or leave it by default with SSH only.

**7.** Review all changes and launch your instance, upon launch you should use an existing key-pair or create a new one to login later to the instance.

> # Connecting to an EC2 instance.

There are 2 options to connect to your instance:

**1.** Click the connect button from the EC2 console.

**2.** SSH to your instance:
* `ssh user_nam@Public IPv4 DNS`

  Example: `ssh ubuntu@ec2-x-xx-xx-xx.eu-central-1.compute.amazonaws.com`
* If this is the first time you access your instance, you need to provide your downloaded key-pair file that you downloaded when created the instance, afterwards you can save your personal ssh public key in the .ssh file in the instance to connect faster next time.

  Secure the public key file before connecting: `chmod 400 downloaded_key_file.pem`

  Example: `ssh -i downloaded_key_file.pem ubuntu@ec2-x-xx-xx-xx.eu-central-1.compute.amazonaws.com`

> # Installing and running nginx in an EC2 instance.

**1.** Connect to the instance.

**2.** Update the instance: `sudo apt-get update`
 
**3.** Install nginx: `sudo apt-get install nginx -y`

**4.** NGINX run options:

  * `service nginx start`

  * `service nginx stop`

  * `service nginx restart`

  * `service nginx force-reload`

  * `service nginx status`

  * `service nginx configtest`

  * `service nginx rotate`

  * `service nginx upgrade`

> # Routing traffic to an Amazon EC2 instance

**1.** Get the value of your instance IPv4 Public IP.

**2.** Go to the Route 53 console at https://console.aws.amazon.com/route53/.

**3.** Choose Hosted zones.

**4.** Choose the hosted zone that matches the name of the domain that you want to route traffic for.

**5.** Choose Create record.

**6.** Specify the following values:

  * **Routing policy** - choose upon need.

  * **Record name** - domain name to use to route traffic to the EC2 instance.

  * **Value/Route traffic to** - IP address or another value depending on the record type (Value from step 1).  

  * **Record type** - choose A – IPv4 address.

  * **TTL(seconds)** - choose upon need.

**7.** Choose Create records (can take 60 seconds), then the the traffic can be routed to your EC2 instance using the record name.

More info is here: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-ec2-instance.html 