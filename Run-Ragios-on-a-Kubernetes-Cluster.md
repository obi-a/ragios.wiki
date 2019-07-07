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
* 
