# K8s Lab sandbox
Get a k8s cluster lab running in a few minutes.

You will need:
* Ubuntu 18.04 machine with at least 4 cores and 16 G of RAM
* 100 GB of additional storage
* Ubuntu 16.04 cloud image 

![k8s-lab-diagram](https://raw.githubusercontent.com/sturrent/kvm-build-with-cloud-image/master/misc/k8s-lab.png)


## Ubuntu 18.04 main machine setup
This part is aimed at getting your main machine ready to be a "mini cloud provider" and create VMs on demand.

```
{
## install required packages
sudo apt update; sudo apt install qemu qemu-kvm libvirt-bin  bridge-utils  virt-manager -y

## partition, format and mount additional storage
# create gpt table and primary partition
sudo parted --script /dev/sdc \
    mklabel gpt \
    mkpart primary ext4 1MiB 100%
# format primary partition with ext4	
sudo mkfs.ext4 /dev/sdc1

# persistently mount the new partition in /virt
sudo mkdir /virt
echo "/dev/sdc1 /virt ext4 defaults 0 2" | sudo tee -a /etc/fstab
sudo mount -a

# download and set the build-vm script and ubuntu 16.04 cloud image
sudo wget https://raw.githubusercontent.com/sturrent/kvm-build-with-cloud-image/master/build-vm.sh -O /virt/build-vm.sh
sudo chmod u+x /virt/build-vm.sh

# download ubuntu 16.04 cloud image
sudo mkdir /virt/images
sudo wget https://cloud-images.ubuntu.com/xenial/current/xenial-server-cloudimg-amd64-disk1.img -O /virt/images/xenial-server-cloudimg-amd64-disk1.img

# resize the cloud image to 40G
sudo qemu-img resize /virt/images/xenial-server-cloudimg-amd64-disk1.img 40G

# create an ssh key if you don't have one already
ssh-keygen -N "" -f ~/.ssh/id_rsa
}
```


## Ubuntu 18.04 Docker CE setup
Here you set up your main machine to have Docker CE and kubectl installed.

```
{
# install dependencies
sudo apt update
sudo apt install apt-transport-https ca-certificates curl gnupg-agent software-properties-common -y

# get the Docker gpg key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# add the Docker repository
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) \
stable"

# get the Kubernetes gpg key
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

# add the Kubernetes repository
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

# update and install packages
sudo apt update
sudo apt install docker-ce=5:18.09.9~3-0~ubuntu-bionic docker-ce-cli=5:18.09.9~3-0~ubuntu-bionic containerd.io kubectl=1.15.5-00 -y

# hold them at the current version
sudo apt-mark hold docker-ce kubectl docker-ce-cli
}
```
After this part you can do the docker labs from [here](https://github.com/sturrent/kvm-build-with-cloud-image/wiki/Docker-labs).

## Deploy k8s lab VMs (one master and two worker nodes)
Over here we will get the k8s cluster VMs up and running on the main machine.
```
# deploy masternode1
sudo bash /virt/build-vm.sh -n masternode1 -c 2 -m 2048 -s /home/azureuser/.ssh/id_rsa.pub

# deploy workernode1
sudo bash /virt/build-vm.sh -n workernode1 -c 2 -m 2048 -s /home/azureuser/.ssh/id_rsa.pub

# deploy workernode2
sudo bash /virt/build-vm.sh -n workernode2 -c 2 -m 2048 -s /home/azureuser/.ssh/id_rsa.pub
```

### From masternode1
Connect to the masternode1 VM and run the following commands to set up k8s control plane.
```
# ssh to masternode1
ssh ubuntu@masternode1

# execute the following commands from masternode1
{
# get the Docker gpg key
sudo apt install curl 
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# add the Docker repository
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# get the Kubernetes gpg key
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

# add the Kubernetes repository
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

# update your packages
sudo apt update

# install Docker, kubelet, kubeadm, and kubectl
sudo apt install -y docker-ce=5:18.09.9~3-0~ubuntu-xenial kubelet=1.15.5-00 kubeadm=1.15.5-00 kubectl=1.15.5-00

# hold the packages at the current version
sudo apt-mark hold docker-ce kubelet kubeadm kubectl kubelet
}

## Initialize the control plane and prepare for flannel cni ##
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

# take note of the node join command at the end of the init process
# example: kubeadm join 192.168.122.106:6443 --token z7x84j.jekk6j62bffg6pk1 \
#    --discovery-token-ca-cert-hash sha256:f56705643e033e5ed3ebfae3a4707c2435de4973dc36b5fe39f603d98ef59ed3

# set up kubectl config
{
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
}

# confirm kubectl is working as expected
kubectl get no -o wide

# set up flannel CNI
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

```


### From worker nodes
Connect to each worker node and run the following commands to complete the k8s cluster setup.
```
# ssh to workernode
ssh ubuntu@workernode1

## install docker ce, kubelet and kubeadm
{
# get the Docker gpg key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# add the Docker repository
sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu   $(lsb_release -cs) stable"

# get the Kubernetes gpg key
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

# add the Kubernetes repository
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

# update your packages
sudo apt update

# install Docker, kubelet, kubeadm, and kubectl
sudo apt install -y docker-ce=5:18.09.9~3-0~ubuntu-xenial kubeadm=1.15.5-00 kubelet=1.15.5-00

# hold them at the current version
sudo apt-mark hold docker-ce kubelet kubeadm kubectl
}

## join the node to the cluster using the join command from the master node setup section
# example: sudo kubeadm join 192.168.122.106:6443 --token z7x84j.jekk6j62bffg6pk1 \
#    --discovery-token-ca-cert-hash sha256:f56705643e033e5ed3ebfae3a4707c2435de4973dc36b5fe39f603d98ef59ed3

```
Repeat this process for each worker node.


## Final kubectl setup in main machine
From the main machine run the following commands to get kubectl hook with your new k8s cluster.
```
# get kubectl config in place
mkdir -p $HOME/.kube
scp ubuntu@masternode1:~/.kube/config $HOME/.kube/config

# set up kubectl completion
source <(kubectl completion bash)
echo "source <(kubectl completion bash)" >> $HOME/.bashrc
```


You should be all set. Now you can start playing around with your k8s cluster.
Here is a great place to start running some examples on your k8s cluster http://kubernetesbyexample.com/
