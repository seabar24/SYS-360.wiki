## Installing a Web Server on an Instance

First, create a new Instance called `Web Server`.

Settings:

- OS: Ubuntu
- AMI: Ubuntu Server 22.04 LTS (HVM) (Free Tier Eligible)

![image](https://github.com/seabar24/SYS-360/assets/71162295/ea55b811-340f-4312-8cae-0735ea070a6c)

Then, connect to your Instance via SSH KeyPair. 

![image](https://github.com/seabar24/SYS-360/assets/71162295/d3685030-3df2-4ea0-89dc-9e18b012b6a7)

From here, install/configure the web server of your choice. For the purposes of this lab, I went with `apache2`.

For Apache2 install, run the command: `sudo apt install apache2`.

From there, traverse to `/var/www/html` and edit the `index.html` file to make your web page.

After that, do a `sudo systemctl reload apache2` and go into a web browser to get to your new web page.

![image](https://github.com/seabar24/SYS-360/assets/71162295/560a8f6c-0b70-4183-90fe-0475900d6112)


## Troubleshooting
**IF YOU RUN INTO TROUBLE WITH SIGNING IN WITH SSH, MAKE SURE YOU HAVE THE CORRECT USER FOR YOUR AMI. [This article helps with troubleshooting](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html#TroubleshootingInstancesServerError)**

Also, a screenshot of default users for each AMI:

![image](https://github.com/seabar24/SYS-360/assets/71162295/3e773ccc-da3a-49b4-99ad-803f8a5723c9)

Script for doing Passwordless SSH for a new user: [Passwordless SSH](https://raw.githubusercontent.com/seabar24/Tech-Journal/main/passwordless-ssh.sh)

A useful guide if you are running into trouble with signing in to your new user using your Key Pair in SSH. 

["Please login as the user “ubuntu” rather than the user “root”"](https://askubuntu.com/questions/1156830/please-login-as-the-user-ubuntu-rather-than-the-user-root)
