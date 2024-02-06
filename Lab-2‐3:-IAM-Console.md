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

To add a user, we'll go into the User Group `S3-Support`.

![image](https://github.com/seabar24/SYS-360/assets/71162295/c43f094c-b8de-4b47-871b-e191a36d4c9b)

From here, click on the `Add Users` within the `Users` tab. Select the user you want to add and then click `Add users`
> Ignore the `user-3` in the screenshot, I went back in and changed the `user-1` user.

![image](https://github.com/seabar24/SYS-360/assets/71162295/20eee815-7b4f-437b-b95a-edf99ddf3da2)

You should then be returned to the `S3-Support` User Group page and see under `Users` that `user-1` was added.

![image](https://github.com/seabar24/SYS-360/assets/71162295/dd443a98-65a4-4226-ac31-0394e8780021)

## Signing into a User

To sign into a user, go to the `IAM Dashboard`. Scroll down and you'll see the `AWS Account` and within that is the `Sign-in URL for IAM users in this account`.

![image](https://github.com/seabar24/SYS-360/assets/71162295/c8037aed-6f70-4a6a-83a9-7fa9e8e2d72e)

Copy and paste the URL associated with this into a private browser tab.

Here you'll see the different permissions given to each user based on their User group assignment.

### User-1

`User-1` is able to see `S3-Bucket`

![image](https://github.com/seabar24/SYS-360/assets/71162295/2f08c674-4e8f-4c3e-998b-521054d81558)

But `User-1` cannot see Instances within `EC2`

![image](https://github.com/seabar24/SYS-360/assets/71162295/bc474954-e021-4fae-99dc-118b13692cee)

### User-2

`User-2` is able to see `EC2-Instances`

![image](https://github.com/seabar24/SYS-360/assets/71162295/c708304a-3459-47ca-8a84-1ac6bc4d8ad8)

But `User-2` cannot stop an Instance from running

![image](https://github.com/seabar24/SYS-360/assets/71162295/6a78e8e4-930c-44b4-a005-65615a704b54)

And `User-2` cannot see `S3-Bucket` Buckets

![image](https://github.com/seabar24/SYS-360/assets/71162295/3fee2c10-7ec6-4550-a135-6cdfbb8bfb07)

### User-3

`User-3` is able to see `EC2` Instances running and be able to stop them

![image](https://github.com/seabar24/SYS-360/assets/71162295/e3de69c4-e36a-45bb-af5b-ab11862a77c5)

