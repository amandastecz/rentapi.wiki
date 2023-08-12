# Amazon Elastic Compute Cloud (Amazon EC2) 
EC2 is a core component of Amazon Web Services (AWS), which is a comprehensive cloud computing platform provided by Amazon. EC2 allows users to rent virtual servers, known as instances, in the cloud. These instances can be quickly provisioned and scaled up or down based on the user's requirements.  EC2's features contribute to improved performance, security, and agility, making it a crucial tool for modern cloud computing solutions.

## Step-by-step configuration

1. Login to your AWS account and choose a region
2. Search for `EC2` and click to create an instance
3. When creating the instance, select "ubuntu server 64bits" as the image
* Obs.: In the security group, the default port is 22 
4. Create a pair of keys SSH, save the generate `.pem` in your computer (you will use these keys to access the instance)
5. Create and execute the instance

### How to access the instance
1. Click on `Connect` within the instance
2. Click on `Client SSH` and follow the AWS instructions
3. After connecting, create a sudo user within the instance with `sudo adduser app-username` and a password.
4. Define the user as root `sudo usermod -aG sudo app-name-here`
5. Acess as the user with `sudo su - app-username`
6. The strategy adopted was to receive all the ssh keys from the user's who want access the instance, so, to setup it, you must to:
* In the instance, create a folder with `mkdir .shh` and give permission `chmod 700 .ssh` to read, write and open the dir
* Go into the .ssh folder `cd .ssh` and create a file `touch authorized_keys`
* Give permission to the file created `sudo chmod 600 authorized_keys`
* Insert into this file the ssh public key from where you want to get access
* In your local computer, generate the public ssh key (id_rsa.pub) typing `ssh-keygen`, copy the value with `cat id_rsa.pub`, and insert it into the instance's file with `cat >> autorized_keys <the_value>`
* To test if everything goes well, type on your local computer `ssh app-username@ip-public-address-of-your-ec2` (see the ip on AWS dashboard), you must access the instance through your local computer

## What install within the EC2 instance
1. [Nodejs](https://github.com/nodesource/distributions)
2. [Docker](https://docs.docker.com/engine/install/ubuntu/)
3. [Docker-compose](https://docs.docker.com/compose/install/)
4. Yarn: `npm install --global yarn`

## Cloning the repository into the EC2 instance
1. Create a ssh key in EC2
2. Add this public ssh key in Github SSH Keys
3. Now you are able to clone the repo in your EC2
4. Now you can install the dependencies `yarn` and build the application `yarn build`