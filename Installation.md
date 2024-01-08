### GIT 
on AWS Linux2:
```
sudo yum update
```
```
sudo yum install git
```
Check the installed git version:
```
git --version
```
### Docker 
Amazon Linux instance:
```
sudo yum install -y docker
```
### Kubernetes: Amazon EKS
kubectl installation:

eksctl installation:
```
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
```
Move the installed eksctl file from tmp folder to bin folder:
```
cd /tmp
sudo mv /tmp/eksctl /bin   
```
Check the installed eksctl version:
```
eksctl version
```
