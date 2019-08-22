Steps:

* Clone https://github.com/thinkWhere/GeoServer-Docker
* Build 2.15 branch `docker build -t geoserver:2.15 .`
* Run locally `docker run --name=geoserver -p 8080:8080 -d -t geoserver:2.15`
* Connect http://localhost:8080/geoserver/web