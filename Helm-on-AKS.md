# Deploying applications with Helm

In this exercise we are going to setup helm and use it to create a Wordpress deployment.

## Part 1 helm v2
We are going to install helm 2 and setup it up with the aks-kubenet cluster.
From your WSL instance:
```
# create a directory to store helm related files
mkdir ~/helm_v2
cd ~/helm_v2

# download helm 2 latest binary
curl -o helm-v2.16.1-linux-amd64.tar.gz https://get.helm.sh/helm-v2.16.1-linux-amd64.tar.gz

# extract and setup
tar -xf helm-v2.16.1-linux-amd64.tar.gz
sudo cp linux-amd64/helm /usr/local/bin/helm

# check the client version
helm version

# get cluster credentials
az aks get-credentials -g aks-lab-kubenet -n aks-kubenet

# setup k8s rbac to allow tiller
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: tiller
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: tiller
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: tiller
    namespace: kube-system
EOF

# initialize tiller in the cluster 
helm init --history-max 200 --service-account tiller --node-selectors "beta.kubernetes.io/os=linux"

# describe helm deployment
kubectl -n kube-system describe deploy tiller-deploy

# check version again
helm version

# update and check helm repo
helm repo update
helm search

# deploy a wordpress release with helm 2
helm install stable/wordpress --name wordpress1 --namespace ws1

```

## Part 2 helm v3
Use helm v3 from cloud shell to deploy Wordpress on the aks-azure-cni cluster.

```
# get cluster credentials
az aks get-credentials -g aks-lab-azure-cni -n aks-azure-cni

# check the client version
helm version

# set and check stable repo
helm repo add stable https://kubernetes-charts.storage.googleapis.com/
helm search repo stable

# create ws1 name space and set it as the context namespace
kubectl create ns ws1
kubectl config set-context --current --namespace=ws1

# deploy a wordpress release with helm 3
helm install wordpress1 stable/wordpress

```