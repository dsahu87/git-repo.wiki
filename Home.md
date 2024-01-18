### DevOps Guidelines:

* Cloudshell is a free instance terminal service, use it from app-aws console to get proper experience. Its a good practice to use GIT from Cloudshell. Start a Devops first if possible in cloudshell as free of cost !!!

* Install only eksctl and move it on /bin folder >> Test kubernetes cluster
* Clone GIT code in cloudshell >> use nano text editor ( vi/vim ESC key not working ) to create Dockerfile , Deployment.yml and Service.yml files
* Build Docker image,Push to Dockerhub, Run Docker image locally (if docker image already present in Dockerhub, then pull the image in local and run)
* Deploy the code as service on kubernetes cluster >> Make sure to allow inbound rules for all worker nodes tcp 30226 to Access service from Browser !! 
* After successful Testing in cloudshell, repeat the above case in AWS Linux instance (since awscli is already installed)
