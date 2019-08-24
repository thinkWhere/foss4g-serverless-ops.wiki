## Building Geoserver 2.15

* Clone https://github.com/thinkWhere/GeoServer-Docker
* Build 2.15 branch `docker build -t geoserver:2.15 .`
* Run locally `docker run --name=geoserver -p 8080:8080 -d -t geoserver:2.15`
* Connect http://localhost:8080/geoserver/web

## Manually pushing the Geoserver Image to AWS ECR

* Run the `apps/geoserver/global` terraform script.  This will create a new ECR Repo to host the container
* The output of the container will include the URL eg `YOUR-ACCOUNT-ID.dkr.ecr.us-east-1.amazonaws.com/geoserver`
* You now need to tag the local Geoserver container using a special format so it can be uploaded to AWS:
* ```docker tag geoserver:2.15 222866594907.dkr.ecr.us-east-1.amazonaws.com/geoserver:2.15```
* From the terraform container we need to get a login so we can push the container to AWS:
* `aws ecr get-login --no-include-email`
* Copy and paste the output and run it on the command line we can login to AWS ECR
* Finally we can push the image to AWS
* `docker push 222866594907.dkr.ecr.us-east-1.amazonaws.com/geoserver:2.15`