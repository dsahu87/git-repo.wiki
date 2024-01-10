Check the folder path for components of Kubernetes:
```
which kubectl
```
```
which eksctl
```
Create cluster with a specific name/region/node-type: (this cluster creation will take ~ 25 minutes)
```
eksctl create cluster --name mirror333-cluster --region ap-south-1 --node-type t2.micro
```
Check number of nodes/pods/all details of created cluster:
```
kubectl get nodes
```
```
kubectl get pods
```
```
kubectl get all
```
Delete the cluster with a specific name/region/node-type: (this cluster deletion will take ~ 25 minutes)
```
eksctl delete cluster --name mirror333-cluster --region ap-south-1
```
