Connect a Instance from Cloudshell/AWS-Linux instance:
```
aws ec2-instance-connect ssh --instance-id
```
List Instance status: running/stopped/terminated:
```
aws ec2 describe-instances --filters Name=instance-state-name,Values=running
```
List all active security groups:
```
aws ec2 describe-security-groups
```
List instances and their IDs
```
aws ec2 describe-instances --query 'Reservations[*].Instances[*].[InstanceId]'
```
Find out security groups associated with a specific instance (replace INSTANCE_ID)
```
aws ec2 describe-instances --instance-ids INSTANCE_ID --query 'Reservations[*].Instances[*].SecurityGroups[*].[GroupName]'
```
Launch a instance: (Replace xxxxx with proper id/number)
```
aws ec2 run-instances --image-id ami-xxxxxxxx --count 1 --instance-type t2.micro --key-name xxxxxx --security-group-ids sg-xxxxxxx --subnet-id subnet-xxxxxx
```
Start/Stop/Terminate an instance:(use start-instances/stop-instances/terminate-instance)
```
aws ec2 start-instances --instance-ids i-xxxxxxx
```
Tag your instance:
```
ec2 create-tags --resources i-5203422c --tags Key=xxxxxx,Value=xxxxxxx
```
To list all EBS snapshots in your AWS account:
```
aws ec2 describe-snapshots
```
To list all EBS volumes in your AWS account:
```
aws ec2 describe-volumes
```
File transfer from Cloudshell to EC2 instance:
1. Give permission of key file to log into the instance (keep this file in cloudshell before it)
```
chmod 400 ds_osaka_imported.pem
```
2. Mention folder name e.g. folder-name; Mention Public-IP of ec2-instance & the path (e.g. /home/ec2-user) where to copy folder
```
scp -i ds_osaka_imported.pem -r folder-name ec2-user@public-IP:/home/ec2-user
```