## AWS IAM
AWS Identity and Access Management (IAM) is essentially AWS's version of a System Administrator with IAM Users, Roles, and Permissions. 

To get started with IAM, go to the `AWS Management Console` > `Services` and type `IAM`.

![image](https://github.com/seabar24/SYS-360/assets/71162295/f9c68d9c-d881-42f9-a1d5-af0ff03676af)

This will take you to the `IAM Dashboard`, where you can manage your IAM Users and Groups.

![image](https://github.com/seabar24/SYS-360/assets/71162295/179f0ee4-b228-4fa8-8a13-b548b357fabc)

## Users and Groups

On the left panel, select `Users` and you will see your list of users within your IAM Console. Select the user `user-1`.

![image](https://github.com/seabar24/SYS-360/assets/71162295/ab35f906-d4e2-4edc-8bf4-896ebdea0040)

Here you can see the user's permissions, groups, and security underneath the Summary. 

Go back to the dashboard and select `User groups` on the left panel. This will take you to the `User groups` within IAM where users can be put into groups to have specific permissions associated with the group they are assigned.

![image](https://github.com/seabar24/SYS-360/assets/71162295/60d7cba9-a0cf-4e5a-a6f6-f5ee8744c971)

From here, select the group `EC2-Admins` and you will see no users added to it (yet). 

![image](https://github.com/seabar24/SYS-360/assets/71162295/0711b237-f62f-4824-9d2e-4f26db3b478f)

Next, switch over to `permissions` and you will see the policy given to this User group. Clicking on the policy will show you what is the actual code given for the policy to show `allow`.

```
{
	"Version": "2012-10-17",
	"Statement": [
    	{
        	"Effect": "Allow",
        	"Action": "ec2:Describe*",
        	"Resource": "*"
    	},
    	{
        	"Effect": "Allow",
        	"Action": "elasticloadbalancing:Describe*",
        	"Resource": "*"
    	},
    	{
        	"Effect": "Allow",
        	"Action": [
            	"cloudwatch:ListMetrics",
            	"cloudwatch:GetMetricStatistics",
            	"cloudwatch:Describe*"
        	],
        	"Resource": "*"
    	},
    	{
        	"Effect": "Allow",
        	"Action": "autoscaling:Describe*",
        	"Resource": "*"
    	}
	]
}
```

## How to Add Users to a Group

## Signing into a User

