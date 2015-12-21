#Deploy an Alces ClusterWare research environment using AWS CloudFormation
The following steps will provide you with an Alces ClusterWare Base networking environment which will then allow deployment of multiple cluster environments. This example also deploys an SGE cluster complete with a chosen GridWare depot from public AMI's available in the EU-IRELAND region.

**Prerequisites**
* An AWS account/user with permissions to create additional IAM users
* EU-IRELAND Region selected
* AWS key pair already uploaded
* Appropriate IAM permissions (primary user preferable)

##Deploying the ClusterWare base platform
1. Navigate to the CloudFormation console
2. Click `Create Stack`
3. In the `Specify an Amazon S3 template URL` box, enter: `https://s3-eu-west-1.amazonaws.com/clusterware/cloudformation/1.0/clusterware-base.json`
4. Click `Next`
5. Enter a `stack name`, for example `ClusterwareBase`
6. Enter a `NetworkCIDR` if you'd like to restrict access to your environment for increased security.
7. Click `Next` to be taken to the tags screen, do nothing on this page.
8. Click `Next` - this will take you to the confirmation screen, check the `IAM creation` box: 

[[images/AWS-IAM.png]]

9. Click `Create` to begin creating your stack.

Once the stack creation has completed (i.e. the page shows a status of "CREATE_COMPLETE"), proceed to creating a master node.

##Deploying a ClusterWare Master Node
1. Navigate to the CloudFormation console
2. Click `Create Stack`
3. In the `Specify an Amazon S3 template URL` box, enter: `https://s3-eu-west-1.amazonaws.com/clusterware/cloudformation/1.0/clusterware-master.json`
4. Click `Next`
5. Enter a `stack name`, for example `ClusterwareMaster`
6. Choose a `Admin Key` this will be used to enable superuser access to your master instance
7. Choose `ClusterwareStackName` this is the name of the CloudFormation stack you gave to your base environment in the previous step.
8. Enter any other variables as required, note the ClusterUUID needs to be unique for this master within your ClusterWare base environment stack.
9. Click `Next` to be taken to the tags screen, do nothing on this page.
10. Click `Next` - this will take you to the confirmation screen, check the `IAM creation` box: 

[[images/AWS-IAM.png]]

11. Click `Create` to begin creating your stack.

Once the stack creation has completed (i.e. the page shows a status of "CREATE_COMPLETE"), proceed to creating the compute nodes.

##Deploying a ClusterWare Compute nodes
1. Navigate to the CloudFormation console
2. Click `Create Stack`
3. In the `Specify an Amazon S3 template URL` box, enter: `https://s3-eu-west-1.amazonaws.com/clusterware/cloudformation/1.0/clusterware-5nodes.json`
4. Click `Next`
5. Enter a `stack name`, for example `ClusterwareNodes`
6. Choose a `Admin Key` this will be used to enable superuser access to your master instance
7. Choose `ClusterwareStackName` this is the name of the CloudFormation stack you gave to your base environment in the previous step.
8. Choose `ClusterwareMasterStackName
` this is the name of the CloudFormation stack you gave to your master instance in the previous step.
9. Enter any other variables as required.
10. Click `Next` to be taken to the tags screen, do nothing on this page.
11. Click `Next` - this will take you to the confirmation screen, check the `IAM creation` box: 

[[images/AWS-IAM.png]]

12. Click `Create` to begin creating your stack. Once complete login to you environment.

##Access your environment
1. Navigate to the CloudFormation console
2. Select your master node stack
3. Select the output tag to locate the master node public IP address
4. SSH to the public IP address as either the user/key specified in the cloudformation template or for admin access use the 'centos' user and your AWS key.

##Destroying your environment
1. Navigate to the CloudFormation console
2. Select your Compute node stacks first and choose to `Delete Stack`
3. Once all your compute stacks are destroyed, choose to delete the Master Stacks
4. When Master Stacks are destroyed, you can delete your base ClusterWare Stack.