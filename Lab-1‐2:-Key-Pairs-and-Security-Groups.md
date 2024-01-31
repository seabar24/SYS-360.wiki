## Key Pairs
To create a Key Pair for your Instance, go over to `Services`>`EC2`>`Key Pairs`.

![image](https://github.com/seabar24/SYS-360/assets/71162295/1f1a1704-0322-4eb0-8ad0-b864e7c661d1)

From there, select `Create Key Pair` to create your key pair. 

- Select .pem for OpenSSH connection to Instance
- Select .ppk for PuTTY connection to Instance

![image](https://github.com/seabar24/SYS-360/assets/71162295/a405691b-326a-474b-bbd3-29b03c2fbe3c)

From there, your private key will be downloaded. **THIS IS IMPORTANT TO KNOW WHERE IT'S STORED FOR SSH CONNECTION.**
## Security Groups
To create a new security group, go over to `Services`>`EC2`>`Security Groups`.

![image](https://github.com/seabar24/SYS-360/assets/71162295/93ea7309-35d8-4e00-a8c9-2f54af16e2ac)

From here, you select `Create Security Group`, for the purposes of this lab, select the same Inbound Rules as below:

![image](https://github.com/seabar24/SYS-360/assets/71162295/b3c68da0-1860-484c-a693-fb042c94e06e)

** INBOUND RULES **
- **HTTP - Source: Anywhere**
- **HTTPS - Source: Anywhere**
- **SSH - Source: My IP**