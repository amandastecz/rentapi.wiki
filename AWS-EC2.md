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
