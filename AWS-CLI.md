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