Download Ragios with Git, if you haven't already
```
git clone https://github.com/obi-a/ragios.git
```

Launch a container from the CouchDB docker image
```
docker run -d --name couchdb -p 5984 klaemo/couchdb
```

From ragios root directory, build a Ragios Docker image
```
docker build -t ragios .
```

Launch a Ragios container from the Ragios image linked to the CouchDB container
```
docker run -t -i --name ragios --link couchdb:couchdb -p 5041:5041 ragios
```

Ragios will then be available on [http://localhost:5041](http://localhost:5041), you can open it on a browser or use pry with ragios-client rubygem to starting adding and managing monitors.