Download Ragios with Git, if you haven't already
```
git clone https://github.com/obi-a/ragios.git
```

Download CouchDB docker image
```
docker pull fedora/couchdb
```

Launch a container from the CouchDB image
```
docker run -d --name couchdb -p 5984 fedora/couchdb
```

From ragios root directory, build a Ragios Docker image
```
docker build -t ragios .
```

Launch a Ragios container from the Ragios image linked to the CouchDB container, using the host computer's timezone for the container's time zone
```
docker run -v /etc/localtime:/etc/localtime:ro -t -i --name ragios --link couchdb:couchdb -p 5041:5041 ragios
```