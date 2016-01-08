#Deploy an Alces Clusterware research environment using AWS CloudFormation
The following steps will provide you with an Alces Clusterware SGE cluster complete with Gridware applications and all required AWS networking services. The cluster is comprised of a single user accessible login node and SGE compute nodes, with customisable instance types.

**Prerequisites**
* An AWS account/user with permissions to create additional IAM users
* EU-IRELAND region selected
* AWS key pair previously uploaded
* Appropriate IAM permissions (primary user preferable)

##Deploying via AWS web interface
1. Navigate to the CloudFormation console
2. Click `Create Stack`
3. Download the following CloudFormation template: `https://raw.githubusercontent.com/alces-software/clusterware-deployment-methods/master/aws-cloudformation/X-node-noroute53-spot.json` - then click `Upload Template` and use the `X-node-noroute53-spot.json` template. 
4. Click `Next`
5. Enter a `stack name`, for example `ResearchCluster1`
6. Select your desired AWS key pair from the list of available keys. This is used to access the cluster administrator account (`alces`)
7. Enter your chosen `cluster name`, for example `research-cluster`
8. Enter your desired `cluster username`, for example `barney`. This is the cluster user account, used to run jobs etc.
9. Enter your SSH public key contents (typically located at `~/.ssh/id_rsa.pub`) for use with the `cluster user` account.
10. *Optional* Enter a new ClusterWare unique identifier if desired *(`uuidgen -v4` on a UNIX machine)*
11. Select the ClusterWare GridWare depot to install, depots install a pack of applications e.g. `benchmark` installs popular benchmarking utilities
12. *Optional* Enter a unique ClusterWare token or leave default
13. Select the number of compute nodes you wish to deploy
14. Select the flavour of the nodes within the ClusterWare environment 
15. Enter a `NetworkCIDR` if you would like to restrict access to your environment for increased security
16. Select the maximum bid per hour for each instance within the ClusterWare environment. View the [Spot Pricing Calculator](https://eu-west-1.console.aws.amazon.com/ec2spot/home?region=eu-west-1#) for more information on spot prices. We recommend leaving the bid at the default `0.15USD`
17. Click `Next` to go to the `Tags` page.
18. On the `Tags` page - click `Next` again to begin creating your stack. Once complete - the `Outputs` tab will display the cluster login nodes public IP address. 

##Access your environment
1. Navigate to the CloudFormation console
2. Select the created CloudFormation stack
3. Select the `Output` tag to locate the master node public IP address
4. SSH to the public IP address as either the `cluster username` and `cluster user key` provided, or for administrator access use the `alces` user and your AWS key. E.g. `ssh alces-cluster@50.0.0.50`

##Destroying your environment
1. Navigate to the CloudFormation console
2. Select the created CloudFormation stack
3. Choose `Delete Stack`
4. All previously created resources are destroyed and cleaned up