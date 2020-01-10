# AKS deployments

## Deploy AKS using the portal

Create a new AKS service using the port. You have to use the following specs:
- Resource group name = aks-lab-kubenet
- Cluster name = aks-kubenet
- Region = westeurope
- use default values for all other sections


## Deploy AKS from cloud shell
From the portal, open the cloud shell tool and execute the following commands in bash.
```
{
az group create -n aks-lab-azure-cni --location centralus

az aks create \
    --resource-group aks-lab-azure-cni \
    --name aks-azure-cni \
    --location centralus \
	--node-count 3 \
	--node-osdisk-size 60 \
	--kubernetes-version 1.14.8 \
	--vm-set-type VirtualMachineScaleSets \
	--load-balancer-sku standard \
	--max-pods 30 \
	--network-plugin azure \
	--service-cidr 10.1.0.0/16 \
	--dns-service-ip 10.1.0.20 \
	--docker-bridge-address 172.254.0.1/16
}
```

## Connect to the cluster nodes with ssh
Follow the instructions from this [document](https://docs.microsoft.com/en-us/azure/aks/ssh) in order to ssh to one of the aks-kubenet cluster nodes.

Quick summary for updating ssh keys and setting the ssh pod:
```
# get cluster credentials
az aks get-credentials -g aks-lab-kubenet -n aks-kubenet

# deploy ssh pod
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: aks-ssh
spec:
  containers:
  - name: aks-ssh
    image: sturrent/debian-ssh
    command: ["/bin/bash"]
    args: ["-c", "while true; do sleep 1000; done"]
EOF

# copy private ssh key from your shell to the aks-ssh pod
kubectl cp ~/.ssh/id_rsa aks-ssh:/private-key

# get the private IPs of the worker nodes
kubectl get no -o wide

# set the public ssh key on the VMSS instances
{
RESOURCEGROUP="aks-lab-kubenet"
CLUSTER_NAME="aks-kubenet"
CLUSTER_RESOURCE_GROUP=$(az aks show -g $RESOURCEGROUP -n $CLUSTER_NAME --query nodeResourceGroup -o tsv)
SCALE_SET_NAME=$(az vmss list --resource-group $CLUSTER_RESOURCE_GROUP --query [0].name -o tsv)

az vmss extension set  \
    --resource-group $CLUSTER_RESOURCE_GROUP \
    --vmss-name $SCALE_SET_NAME \
    --name VMAccessForLinux \
    --publisher Microsoft.OSTCExtensions \
    --version 1.4 \
    --protected-settings "{\"username\":\"azureuser\", \"ssh_key\":\"$(cat ~/.ssh/id_rsa.pub)\"}"

az vmss update-instances --instance-ids '*' \
    --resource-group $CLUSTER_RESOURCE_GROUP \
    --name $SCALE_SET_NAME
}

# connect to one of the nodes
kubectl exec aks-ssh -it -- ssh -i private-key azureuser@10.240.0.4

# check node network interfaces and routes
sudo -i
ip a s
ip r s
exit
exit
```

### Repeat the same process for aks-azure-cni cluster
Use the same commands from previews section but update them accrodingly to match the aks-azure-cni cluster.

# Scaling and upgrading an AKS cluster

## Scaling actions
Use azure cli to scale the aks-kubenet cluster from 3 to 5 nodes.
```
# scale the cluster to 5 nodes
az aks scale -g aks-lab-kubenet -n aks-kubenet -c 5

# check the node status with kubectl
kubectl get no -o wide
```

## Upgrade
Upgrade the aks-azure-cni cluster to the latest non-preview version available.
```
# list the available AKS version in the region
az aks get-versions --location centralus

# upgrade the cluster
az aks upgrade -g aks-lab-kubenet -n aks-kubenet -k 1.15.7
```

The upgrade process will take approximately 10 minutes per node.
