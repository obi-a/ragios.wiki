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
* Apply Ragios on the kubernetes cluster
```
kubectl apply -f kubernetes-manifests/ragios-namespace.yaml
kubectl apply -f kubernetes-manifests/
kubectl apply -k ./kubernetes-manifests/base
kubectl apply -k ./kubernetes-manifests/overlays
```
The above command will install Ragios and all its services on the Cluster. We are using [Kustomize](https://kustomize.io/) so you can make configuration adjustments by adding additional overlays.

* Ensure that the pods are running 
```
kubectl get pods -n ragios
```
the result should look like this below:
```
NAME                              READY   STATUS      RESTARTS   AGE
couchdb-0                         1/1     Running     0          5m
database-setup-ppw5j              0/1     Completed   0          5m
events-8fbf9c5c8-c66xm            1/1     Running     2          5m
notifications-c846b7889-s757z     1/1     Running     0          5m
recurring-jobs-79959878d4-rw88w   1/1     Running     2          5m
web-67cf9d8854-chmcm              1/1     Running     0          5m
workers-9b845d8ff-t99mf           1/1     Running     0          5m
```