Connect a Instance from Cloudshell/AWS-Linux instance:
```
aws ec2-instance-connect ssh --instance-id
```
Check kubectl location folder:
```
which kubectl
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
