The first time you set up the container you're going to need to do the following

## AWS Config
### IAM Credentials
You will need to manually setup an AWS user for Terraform, with sufficient permissions to create the necessary infrastructure.  The simplest approach is to create a Terraform user who is a member of the **AdministratorAccess** Group, otherwise you'll need to add permissions for all services individually.

### Versioned S3 Bucket for tfstate
You will also need to manually create a S3 bucket to maintain the terraform state. It is best practice to ensure you enable versioning on the bucket so you can revert to previous versions in DR situations.

## Create docker.aws directory
You will need to create a ```docker.aws``` directory one level above where you cloned the repo.  This ensures credentials don't get committed to git, but the ```docker-compose.yml``` file knows where to expect them, eg:

```
docker.aws
----credentials
```

### Add credentials file
You should add a ```credentials``` file in the ```docker.aws``` directory with your creds in the following format:

```
[foss4g_ops]
aws_access_key_id = AKIdddd
aws_secret_access_key = rf444
region = us-east-1
```

The region will be where Terraform will create your infrastructure.  Note the ```ops/setenv.sh``` expects the creds to be tagged foss4g_ops.  If you change the tag, you will have to amend the shell file too.

### Add env_vars.ini
Finally we need to setup environment specific vars that you don't want to commit to source control.  This should be in the same dir as the credentials file

```
[foss4g_ops]
db_appsstaging_pass = YourPasswordHere
```