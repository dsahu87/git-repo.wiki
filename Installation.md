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
```
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.28.3/2023-11-14/bin/linux/amd64/kubectl
```
Apply execute permissions to the binary:
```
chmod +x ./kubectl
```
Copy the binary to a folder in your PATH:
```
mkdir -p $HOME/bin && cp ./kubectl $HOME/bin/kubectl && export PATH=$HOME/bin:$PATH
```


Check the installed kubectl version:
```
kubectl version --client
```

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
### Ansible

### Jenkins
