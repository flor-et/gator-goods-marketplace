# Credentials Folder

## The purpose of this folder is to store all credentials needed to log into your server and databases. This is important for many reasons. But the two most important reasons is
    1. Grading , servers and databases will be logged into to check code and functionality of application. Not changes will be unless directed and coordinated with the team.
    2. Help. If a class TA or class CTO needs to help a team with an issue, this folder will help facilitate this giving the TA or CTO all needed info AND instructions for logging into your team's server. 


# Below is a list of items required. Missing items will causes points to be deducted from multiple milestone submissions.

1. Server URL or IP: ec2-3-17-56-251.us-east-2.compute.amazonaws.com
2. SSH username: ubuntu
3. SSH password or key: see admin648.pem in credentials folder.
    <br> If a ssh key is used please upload the key to the credentials folder.
4. Database URL or IP and port used: IP = 172.31.16.170, port = 3306
    <br><strong> NOTE THIS DOES NOT MEAN YOUR DATABASE NEEDS A PUBLIC FACING PORT.</strong> But knowing the IP and port number will help with SSH tunneling into the database. The default port is more than sufficient for this class.
5. Database username: teamadmin
6. Database password: closet1wallflower2topography3!
7. Database name (basically the name that contains all your tables): teamdb
8. Instructions on how to use the above information.

## SSH connection instructions

To connect to the server via SSH, first ensure that you have an ED25519 key pair for your machine by checking in your ~/.ssh folder (where ~ is your user home directory) for `id_ed25519.pub` and `id_ed25519`. If they do not exist, generate them with the command `ssh-keygen ed25519`. Then, message system administrator Evan and he will add the key pair to the server allowed hosts directory. <br>If this step is not completed, you will be unable to connect.</br>

<i>Note: Prof. Souza's public keys are already added to the allowed_hosts directory on the server.</i>

In order to connect, use one of the following methods.

### Method 1

Add admin648.pem to your machine via the following commands:

```
cd <repo-directory>/credentials
ssh-add admin648.pem
```

This will add the SSH code to your system. Now, connect by simply running the command

```
ssh ubuntu@ec2-3-17-56-251.us-east-2.compute.amazonaws.com
```

### Method 2

Connect without adding the key to your system by running the command

```
ssh -i admin648.pem ubuntu@ec2-3-17-56-251.us-east-2.compute.amazonaws.com
```

## MySQL database connection instructions

In order to connect to the MySQL database from your machine, install MariaDB (e.g., for Ubuntu, `sudo apt install mariadb`). Then, connect to the database with the command:

```
mariadb -h ec2-3-17-56-251.us-east-2.compute.amazonaws.com -u teamadmin -pcloset1wallflower2topography3! --skip_ssl teamdb
```

# Most important things to Remember
## These values need to kept update to date throughout the semester. <br>
## <strong>Failure to do so will result it points be deducted from milestone submissions.</strong><br>
## You may store the most of the above in this README.md file. DO NOT Store the SSH key or any keys in this README.md file.




