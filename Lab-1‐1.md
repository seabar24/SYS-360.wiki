## How to Access Sandbox

First, you have to go to the AWS Canvas page via this link: https://awsacademy.instructure.com/

Once logged in, go over to Courses and select `AWS Academy Cloud Foundations`. Go into modules and select the `Sandbox Environment` module to go into the AWS Sandbox.

![image](https://github.com/seabar24/SYS-360/assets/71162295/aafd2a4c-7f14-4a0e-a967-0c31cb92d148)

## Creating an EC2 Instance

First, you enter the AWS Console via starting in the `AWS Academy Learner Lab` and clicking the `AWS` button w/ the green circle at the top of the lab.

![image](https://github.com/seabar24/SYS-360/assets/71162295/1a4d248d-cdcb-40cb-9e35-cec4a4b3e63d)

![image](https://github.com/seabar24/SYS-360/assets/71162295/761d2c48-ecee-456b-8ccf-2a5e9be35479)

From here, go to the top left and select `Services` > `All Services` > `EC2`.

![image](https://github.com/seabar24/SYS-360/assets/71162295/778f9bec-a9f2-4902-a5ca-56abd911e6dc)

Then, select the `Launch Instance` to configure and launch an EC2 Instance.

![image](https://github.com/seabar24/SYS-360/assets/71162295/88f468fe-b028-4a86-8786-2fd6c7481c82)

![image](https://github.com/seabar24/SYS-360/assets/71162295/65baa69c-3b65-4fef-9a83-79d99d72e48c)

**Settings: Amazon Linux, t2.micro free tier, Default key pair (vockey), and ...
Create new Security group that allows Inbound SSH for anywhere**

Then Review and launch the Instance. From there, click `View Instances` to see the instance being setup and then running.

![image](https://github.com/seabar24/SYS-360/assets/71162295/704cd532-15e1-40a4-8563-0d2e0fa2a48a)

## Commands
Command:

`aws sts get-caller-identity`

Output:

![image](https://github.com/seabar24/SYS-360/assets/71162295/d9e04616-b833-49a1-abc4-53e55a64d3db)

### Powershell Access

`ssh -i <path_to_private_key> ec2-user@<ipaddress_of_instance>`

![image](https://github.com/seabar24/SYS-360/assets/71162295/426bc13c-530f-4a04-8672-050fa20f77e8)

## Terms for Reading
> A list of terms from the reading including different Cloud Roles, Characteristics, Delivery Methods, and Deployment Methods

[Chapter 4 of Cloud Computing: Concepts, Technology and Architecture Notes](https://docs.google.com/document/d/1XUxcLZdop0W4AKf_Tbkvjp2BgixR4LcBs41yBFgXgpE/edit?usp=sharing)
