The horizon app represents a typical GIS workload.  Here we show how you can set up a Postgres Database, Geoserver and deploy the app itself.

## DevOps
### Setting up the Global Environment
## Setting up the global environment
### 1. Creating a global VPC
We can create our VPC by running the following:
```
cd /ops/terraform/global/vpc
tfinit
terraform apply
```

### 2. Creating IAM Credentials
Our app is going to need permissions to setup and use our serverless infrastructure on Amazon Fargate, here we just create the necessary roles and policies
```
cd /ops/terraform/global/iam
tfinit
terraform apply
```