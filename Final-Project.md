# Final Project Part 1
Overview for Final project

![image](https://github.com/seabar24/SYS-360/assets/71162295/fa08bd32-0df1-47a3-a61f-d50883273697)

Web Server: http://52.204.104.204/

## VPC
> Configuration for VPC for Part 1

![image](https://github.com/seabar24/SYS-360/assets/71162295/8c0f1092-0a69-46b5-b1a1-ab41792e8f7a)

![image](https://github.com/seabar24/SYS-360/assets/71162295/6f246e0b-069b-46fd-b6ed-af9d5af73cb0)

### Resource Map

![image](https://github.com/seabar24/SYS-360/assets/71162295/711f9b92-555b-4a07-a006-0b7c82a5884b)

## Subnets

### Public Subnet

![image](https://github.com/seabar24/SYS-360/assets/71162295/20e53085-289f-47e7-9665-7d222e940f53)

### Private Subnet

![image](https://github.com/seabar24/SYS-360/assets/71162295/d1a9a1be-5fc8-4fea-8c71-ec5821aa7fd6)

## Routing Tables

### Public Routing Table

![image](https://github.com/seabar24/SYS-360/assets/71162295/1d7badc8-be89-44bc-809d-47d73cd0c8df)

### Private Routing Table

![image](https://github.com/seabar24/SYS-360/assets/71162295/49f0f3c6-a1bd-4b48-ace4-517aa61d217d)

## Internet Gateway

![image](https://github.com/seabar24/SYS-360/assets/71162295/1c4b01db-6f9b-4b6a-bd23-447a308efd89)

## NAT Gateway

![image](https://github.com/seabar24/SYS-360/assets/71162295/acb0e2d5-662b-41a6-a6a5-b75efe9481fd)

## Elastic IP Addresses

![image](https://github.com/seabar24/SYS-360/assets/71162295/d38098ef-4f6f-4925-9d2b-66b1bc1fb792)

## Instances

### EC2 Web

- Name: EC2 Web
- AMI: Amazon Linux 2 AMI
- Instance Type: t2.micro

Network Configs:

![image](https://github.com/seabar24/SYS-360/assets/71162295/9328ea89-87a3-434f-82e6-0bdbc424721e)

### EC2 Management

- Name: EC2 Management
- AMI: Amazon Linux 2 AMI
- Instance Type: t2.micro

Network Configs:

![image](https://github.com/seabar24/SYS-360/assets/71162295/d525d228-945d-4475-8ad9-90635fc8e67e)

### EC2-MySQL

- Name: EC2-MySQL
- AMI: Amazon Linux 2 AMI
- Instance Type: t2.micro

Network Configs:

![image](https://github.com/seabar24/SYS-360/assets/71162295/70543b95-2d68-4d0c-93d3-e8f67985e5d5)

## Screenshots

Jump box to database server - successful ssh

![image](https://github.com/seabar24/SYS-360/assets/71162295/480efb66-bf26-4c67-957a-585eab5c68d4)

Web server to Database server - unsuccessful ssh

![image](https://github.com/seabar24/SYS-360/assets/71162295/2d79a9df-5544-4d05-9c78-4013529098c7)

## Security Groups
### EC2 Web

![image](https://github.com/seabar24/SYS-360/assets/71162295/b4272e94-7555-4893-8719-5306c3a44b4d)

![image](https://github.com/seabar24/SYS-360/assets/71162295/15e46ab6-25ff-43bb-bff1-21a8b77eb26d)

### EC2 Management

![image](https://github.com/seabar24/SYS-360/assets/71162295/cb4c14ed-666d-4a81-8403-2ae258562912)

![image](https://github.com/seabar24/SYS-360/assets/71162295/6eef5c0e-f0c2-4d34-a142-7953cd45ae50)

### EC2-MySQL

![image](https://github.com/seabar24/SYS-360/assets/71162295/a24c6e42-816e-45d0-b8c6-fa8643e82092)

![image](https://github.com/seabar24/SYS-360/assets/71162295/5d8b1caa-edfe-48c9-8b0e-9c8e3d7947e7)

## Network ACL

### Public Subnet

![image](https://github.com/seabar24/SYS-360/assets/71162295/a6a6623e-c2c2-47ba-b2dc-4a46be7e47dc)

![image](https://github.com/seabar24/SYS-360/assets/71162295/9a633bb6-dad2-4fbd-b1ae-98882699b1e8)

### Private Subnet

![image](https://github.com/seabar24/SYS-360/assets/71162295/0586f8d3-252c-4ac0-ba17-c55649bc2042)

![image](https://github.com/seabar24/SYS-360/assets/71162295/43b1a31f-824f-412a-a19c-66f09b601317)

# Final Project Part 2

## CloudWatch Metrics

### EC2 Web

![image](https://github.com/seabar24/SYS-360/assets/71162295/a0b6c908-23d1-4d3c-9d8b-8baacb3ce350)

### EC2 Management

![image](https://github.com/seabar24/SYS-360/assets/71162295/a7666f94-6edf-44db-9cae-b6bd4d085b32)

### EC2-MySQL

![image](https://github.com/seabar24/SYS-360/assets/71162295/7b4b9761-1a1c-4408-8193-44b87432915b)

## CloudWatch Alarms

### ICMP>=10

This is an alarm set for EC2 Web, that if the threshold of packets sent to it is over 10, and alarm will go off.

![image](https://github.com/seabar24/SYS-360/assets/71162295/cc88fa7a-1680-440b-8584-47ef97157a5e)

### EC2-MySQL Failing

This alarm will check for any system failings on the EC2-MySQL instance. This can be important especially since this is the Database for our Web Server and is vital for the backend.

![image](https://github.com/seabar24/SYS-360/assets/71162295/ff940e3d-b823-421a-be79-09cc8d414946)

### 75 CPU Utilization

This alarm will trigger when the CPU Utilization of EC2 Web is over 75%. In theory, you could use this to then automatically load balance the web server via a load balancer/auto scaler.

![image](https://github.com/seabar24/SYS-360/assets/71162295/c815573a-5124-4c39-bfa3-551743d45450)

## CloudTrail

![image](https://github.com/seabar24/SYS-360/assets/71162295/7acbc79b-f926-42dd-a3f0-1dee8c85124b)

### S3 Bucket Logging

This logging event says that an AwsApiCall was from my account or the `voclab` account. And is essentially saying that I accessed the S3 Dashboard based on the event name of `GetStorageLensDashboardDataInternal`.

![image](https://github.com/seabar24/SYS-360/assets/71162295/868f749c-54fe-4d9a-901f-0f1c32d85290)

Similarly this one is a similar access log that says I tried to access a specific page on the AWS Console:

![image](https://github.com/seabar24/SYS-360/assets/71162295/c4458509-f8c8-424c-a21c-d96aea0bb8af)
