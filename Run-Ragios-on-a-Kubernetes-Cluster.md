# Requirements
*  Git
*  A Kubernetes Cluster
*  Kubectl (Kubernetes client)

This will work with any Kubernetes Cluster, but I recommend the DigitalOcean's Kubernetes Service [https://www.digitalocean.com/products/kubernetes/](https://www.digitalocean.com/products/kubernetes/), because it is cheap, easy to use and great for side-projects. 

# Steps
* Create a Kubernetes cluster (If you are using DigitalOcean, simply create a kubernetes cluster and download the config file for the cluster)
* Skip this if you are already familiar with Kubernetes. Set the KUBECONFIG environment variable to point to the cluster config file you downloaded.
```
export KUBECONFIG=/dir/of/the/config/file.yaml
```
* Clone the Ragios Repo 
```
git clone git@github.com:obi-a/ragios.git
```
* Switch to the directory of the cloned repo
```
cd ragios
```
* Create a Ragios namespace on the Cluster
```
kubectl apply -f kubernetes-manifests/ragios-namespace.yaml
``` 
* Add a Ragios Web Dashboard username and password as a Kubernetes secret, insert your username and password in the command below and run it
```
kubectl create secret generic ragios-secret \
--from-literal=username='<INSERT USERNAME>' \
--from-literal=password='<INSERT PASSWORD>' \
--namespace='ragios'
```
Note the username and password you used here because you will use it later to login into the Ragios Web Dashboard later.
* Add a CouchDB username and password as a kubernetes secret, insert your username and password in the command below and run it
```
kubectl create secret generic couchdb-secret \
--from-literal=username='<INSERT USERNAME>' \
--from-literal=password='<INSERT USERNAME>' \
--namespace='ragios'
```
* Apply Ragios on the kubernetes cluster
```
kubectl apply -f kubernetes-manifests/
kubectl apply -k ./kubernetes-manifests/base
kubectl apply -k ./kubernetes-manifests/overlays
```
The above command will install Ragios and all its services on the Cluster. We are using [Kustomize](https://kustomize.io/) so you can make configuration adjustments to Ragios by adding additional overlays.

* Pull the Ragios web service
```
kubectl get svc web -n ragios
```
The result should look like this below:
```
NAME   TYPE           CLUSTER-IP      EXTERNAL-IP    PORT(S)        AGE
web    LoadBalancer   10.245.122.21   46.101.64.86   80:31599/TCP   25h
```
From the result, copy the EXTERNAL-IP address and paste it on your web browser, it will load the [Ragios Web Dashboard](https://github.com/obi-a/ragios/wiki/Web-Admin-Dashboard) running on the cluster. 
* Use the username and password you previously added as a Kubernetes secret to login into Ragios Web Dashboard and now you are all set. See [documentation](https://github.com/obi-a/ragios/wiki/Web-Admin-Dashboard) for using the Ragios Web Dashboard.

