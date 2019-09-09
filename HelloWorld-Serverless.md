# HelloWorld Serverless
The helloWorld app demonstates how we can upload a docker container to AWS and run it on a cron-like schedule

## Setting up the global environment
### 1. Creating a global VPC
We can create our VPC by running the following:
```
cd /ops/terraform/global/vpc
tfinit
terraform apply
```


## Manually pushing the app to AWS ECR

* Run the `apps/fargate_hello` terraform script.  This will create a new ECR Repo to host the container
* The output of the container will include the URL of the ECR repo eg `YOUR-ACCOUNT-ID.dkr.ecr.us-east-1.amazonaws.com/fargate-hello`
* You now need to tag the local fargate-hello container using a special format so it can be uploaded to AWS:
* ```docker tag fargate_hello:latest YOUR-ACCOUNT-ID.dkr.ecr.us-east-1.amazonaws.com/fargate-hello:latest```
* From the terraform container we need to get a login so we can push the container to AWS:
* `aws ecr get-login --no-include-email`
* Copy and paste the output and run it on the command line we can login to AWS ECR
* Finally we can push the image to AWS
* `docker push YOUR-ACCOUNT-ID.dkr.ecr.us-east-1.amazonaws.com/fargate-hello:latest`