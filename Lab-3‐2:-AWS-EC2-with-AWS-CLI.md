## EC2 Describe-Instance Querying

`Windows Server 2022 AMI ID: ami-00d990e7e5ece7974`

`Ubuntu Server 22.04 LTS AMI ID: ami-0c7217cdde317cfec`

Useful source for querying in AWS CLI: 
https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html 

Command for only showing running instances:
```
aws ec2 describe-instances --query "Reservations[*].Instances[*].{Instance:InstanceId}" --filters "Name=instance-state-code,Values=16" --output text
```
Output:

![image](https://github.com/seabar24/SYS-360/assets/71162295/50bfaffe-0bad-473f-b147-8a790c227733)

Command for instance ids of public IP Addresses of running instances:
```
aws ec2 describe-instances --query "Reservations[*].Instances[*].{Instance:InstanceId, PublicIP:PublicIpAddress}" --filters "Name=instance-state-code,Values=16" --output text
```
Output:

![image](https://github.com/seabar24/SYS-360/assets/71162295/2108a7f5-f3da-412f-aaea-60210e6a86b6)

> This one is just for fun and found on accident
Command for only printing out Public IP Addresses of running instances:
```
aws ec2 describe-instances --query "Reservations[*].Instances[*].{Instance:InstanceId}" --query "Reservations[*].Instances[*].{PublicIP:PublicIpAddress}" --filters "Name=instance-state-code,Values=16" --output text
```
Command that only shows instance ids and public ip addresses of windows instances:
```
aws ec2 describe-instances --query "Reservations[*].Instances[*].{Instance:InstanceId, PublicIP:PublicIpAddress}" --filters "Name=instance-state-code,Values=16" "Name=platform,Values=windows" --output text
```
Output:

![image](https://github.com/seabar24/SYS-360/assets/71162295/7342d7b5-6bb8-468e-8970-47a1fa90aa72)


## RDP to Windows
Source used: https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/connecting_to_windows_instance.html 

Make sure when copying the password, it’s the same length as the actual password. Seems like it was copying the password multiple times.

![image](https://github.com/seabar24/SYS-360/assets/71162295/9d9ab65b-d9ec-4fc8-b34a-6a58f99cd24e)
