### GIT 
on AWS Linux2:
```
sudo yum update -y
```
```
sudo yum install git -y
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

Up to date Software packages in instance:
```
sudo yum update -y
```
Enable the Extra Packages for Enterprise Linux (EPEL) repository:
```
sudo yum install -y epel-release
```
Install Ansible:
```
sudo yum install -y ansible
```
Verify the installation:
```
ansible --version
```
Configure your Ansible settings:
```
sudo nano /etc/ansible/hosts
```
Insert below in hosts file:
[your-group]
your-ec2-instance-ip-address

### Jenkins
Up to date Software packages in instance:
```
sudo yum -y update
```
Add the Jenkins repo:
```
sudo wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/redhat-stable/jenkins.repo
```
Import a key file from Jenkins-CI to enable installation from the package:
```
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
```
Upgrade the system:
```
sudo yum upgrade -y
```
Install Java (Amazon Linux 2023):
```
sudo dnf install java-17-amazon-corretto -y
```
Install Jenkins:
```
sudo yum install jenkins -y
```
Enable the Jenkins service to start at boot:
```
sudo systemctl enable jenkins
```
Start Jenkins as a service:
```
sudo systemctl start jenkins
```
Check the status of the Jenkins service:
```
sudo systemctl status jenkins
```
Allow port 8080 in security group of instance to sign up Jenkins in Browser (Public IP-address:8080)