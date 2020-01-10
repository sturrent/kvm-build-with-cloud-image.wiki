# Kubectl
Let's overview kubectl command line using the sandbox lab.
Connect to the main machine and run the following commands: 

### kubectl config and contexts
```
# check current kubectl config setup
kubect config view

# review the certificate (check out the validity section)
grep -m1 'client-certificate-data' ~/.kube/config | awk '{print $2}' | base64 -d | openssl x509 -text

# set a context with a different namesapce
kubectl config get-contexts
kubectl config set-context --current --namespace=kube-system
kubectl config get-contexts

# go back to default context
kubectl config set-context --current --namespace=kube-system

# list the available short names for the k8s objects
kubectl api-resources
```

### namespace and pods
```
# list, describe, create and view a namespaces
kubectl get namespace
kubectl describe namespace default
kubectl get namespace kube-system -o yaml

# create a pod
kubectl run test-pod1 --image=centos --restart=Never -- sleep 500
kubectl get po -o wide
kubectl describe po test-pod1

# connect to the pod
kubectl exec test-pod1 -it -- bash
uname -a
cat /etc/centos-release
exit

# copy a file to the pod
echo "test file 1" > testfile1.txt
kubectl cp testfile1.txt test-pod1:/root/testfile1.txt
kubectl exec test-pod1 -it -- cat /root/testfile1.txt

# delete the pod
kubectl delete po test-pod1

# create a new namespace
kubectl create ns new-ns1

# create a pod in the new namespace using a yaml
cat <<EOF | kubectl -n new-ns1 apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: webpod1
spec:
  containers:
  - name: webpod1
    image: nginx
    ports:
    - containerPort: 80
EOF

# list the new pod and test the port 80 on 
kubectl -n new-ns1 get po -o wide

# test the port 80 on that pod
curl -m 5 10.244.2.5:80

# oops, pod IP is not reachable from our main machine
# let's try it from the masternode1 vm
ssh ubuntu@masternode1
curl -m 5 10.244.2.5:80

# exit the session from masternode1
exit

# using kubectl proxy in order to reach the pod IP from the main machine (you will need 2 ssh sessions open on the main machine)
# from session 1
kubectl -n new-ns1 port-forward pod/webpod1 8080:80

# from session 2 (you should see the nginx default page)
curl localhost:8080

# to stop the port forward use control + c on session 1
```

### Deamon sets and labels
```
# list all the deamonsets in the cluster
kubectl get ds -A

# view the kube-proxy deamonset yaml
kubectl -n kube-system get ds kube-proxy -o yaml

# list kube-proxy pods using label
kubectl get po -l k8s-app=kube-proxy -A -o wide

# list labels from new-ns1
kubectl get po --show-labels -n new-ns1

# label the webpod1 with test=blue
kubectl -n new-ns1 label po webpod1 test=bleu

# check webpod1 labels
kubectl -n new-ns1 describe po webpod1 | grep ^Labels:

# oops, we have a typo that has to be fixed
# update the label
kubectl -n new-ns1 label po webpod1 test=blue --overwrite

# check the label again
kubectl get po -l test=blue --show-labels -A

# remove the test=blue label
kubectl -n new-ns1 label po webpod1 test-
kubectl get po -l test=blue --show-labels -A
```

## Deployments and replicasets
```
# list all current deployments
kubectl get deploy -A

# describe the coredns deployment
kubectl describe -n kube-system deploy coredns

# list pods from coredns deployment
kubectl get po -l k8s-app=kube-dns -A

# list replicasets in the cluster
kubectl get rs -A

# delete pods from coredns replicaset
kubectl -n kube-system delete po -l k8s-app=kube-dns

# check coredns pods again
kubectl get po -l k8s-app=kube-dns -A

# they are back :-)
```

### Sample web deployment, scale and rollout
```
# create an nginx deployment with version with image 1.7.9
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deploy1
  labels:
    app: nginx-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx1
  template:
    metadata:
      labels:
        app: nginx1
    spec:
      containers:
      - name: nginx
        image: nginx:1.7.9
        ports:
        - containerPort: 80
EOF

# list the deployment and the pods
kubectl get deploy --show-labels
kubectl get po --show-labels

# scale the deployment to cero pods
kubectl scale --replicas=0 deploy web-deploy1

# describe the deployment
kubectl describe deploy web-deploy1

# scale it to 5 using kubectl edit 
kubectl edit deploy web-deploy1
#(it will open vi on a yaml, just update the line with "replicas: 0" to "replicas: 5")

# Update the image in the deployment to nginx:1.9.1 using a rolling update
kubectl set image deployment web-deploy1 nginx=ngixn:1.9.1

# check the web-deploy1 pods
kubectl get po -l app=nginx1

# double oops, something is wrong!
# describe one of the not ready pods to see what is going on
kubectl describe po $(kubectl get po --field-selector=status.phase!=Running | tail -1 | cut -d " " -f1)

# grrrrr!!! we have a typo in the image name. we have to go back!!!
kubectl rollout history deployment/web-deploy1
kubectl rollout undo deployment/web-deploy1 --to-revision=1

# are we good now?
kubectl get po -l app=nginx1

# we still have to update the image version
kubectl set image deployment web-deploy1 nginx=nginx:1.9.1
kubectl get po -l app=nginx1

# all good now
```

### Services, endpoints, clusterip and nodeports
In some scenarios when we update a deployment the pods will get recreated with a new dynamic IP.
How can we have a known IP to reach our application? Enter the service.
```
# list services in the cluster
kubectl get svc -A

# hmm, where is the 10.96.0.X IP range coming from?
# let's check the commands the api server pod its using
kubectl describe po kube-apiserver-masternode1 -n kube-system

# here you go "--service-cluster-ip-range=10.96.0.0/12"

# describe the kube-dns service
kubectl describe svc kube-dns -n kube-system

# check coredns pods IPs
kubectl get po -l k8s-app=kube-dns -A -o wide

# endpoints match the coredns pods IPs

# create a service for the web-deploy1 deployment
kubectl expose deployment web-deploy1 --name web-deploy1-svc --type=NodePort --target-port=80

# can we see the yaml for what we just did? sure
kubectl expose deployment web-deploy1 --name web-deploy1-svc --type=NodePort --target-port=80 --dry-run -o yaml

# list services again
kubectl get svc -A

# try curl to one of the nodes using the high number port that is showing next to 80
# to get the part I'm talking about
NODEPORT=$(kubectl get svc web-deploy1-svc | grep 80: | awk '{print $5}' | cut -d":" -f2 | sed 's|/TCP||')

# curl the nodeport
curl workernode2:${NODEPORT}

# now we can reach our app from outside the cluster using the nodeport
```
