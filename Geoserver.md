## Building Geoserver 2.15

* Pull the geoserver image from thinkwhere docker hub https://hub.docker.com/r/thinkwhere/geoserver
* `docker pull thinkwhere/geoserver:2.15`
* Run locally to check it works `docker run --name=geoserver -p 8080:8080 -d -t thinkwhere/geoserver:2.15`
* Connect http://localhost:8080/geoserver/web
    * Allow 20 seconds for container to start up


## Manually pushing the Geoserver Image to AWS ECR

* Run the `apps/geoserver/global` terraform script.  This will create a new ECR Repo to host the container
* The output of the container will include the URL eg `YOUR-ACCOUNT-ID.dkr.ecr.us-east-1.amazonaws.com/geoserver`
* You now need to tag the local Geoserver container using a special format so it can be uploaded to AWS:
* ```docker tag thinkwhere/geoserver:2.15 YOUR-ACCOUNT-ID.dkr.ecr.us-east-1.amazonaws.com/geoserver:2.15```
* From the terraform container we need to get a login so we can push the container to AWS:
* `aws ecr get-login --no-include-email`
* Copy and paste the output and run it on the command line we can login to AWS ECR
* Finally we can push the image to AWS
* `docker push YOUR-ACCOUNT-ID.dkr.ecr.us-east-1.amazonaws.com/geoserver:2.15`