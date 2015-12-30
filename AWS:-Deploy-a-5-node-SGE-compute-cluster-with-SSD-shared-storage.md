#Deploy an Alces Clusterware research environment using AWS CloudFormation
The following steps will provide you with an Alces Clusterware SGE cluster complete with Gridware applications and all required AWS networking services. The cluster is comprised of a single user accessible login node and 5 compute nodes, with customisable instance types. The cluster also includes shared SSD storage using NFS to provide a larger pool of shared storage to instances. 

**Prerequisites**
* An AWS account/user with permissions to create additional IAM users
* AWS key pair
* Appropriate IAM permissions

The following CloudFormation stack file is used in both deployment methods, download the below stack file to your workstation: 

```
https://raw.githubusercontent.com/alces-software/clusterware-deployment-methods/master/aws-cloudformation/5-node-noroute53-ebs.json
```

##Deploying via AWS web interface
1. Navigate to the CloudFormation console
2. Click `Create Stack`
3. Select `Upload a template to Amazon S3` and choose the previously saved `.json` file
4. Click `Next`
5. Edit the below configurable variables:

**Setting** | **Description**
--- | ---
`Stack name` | Enter a stack name - this is a unique name to identity the resource creation within your AWS account
`AdminKey` | Select the AWS key appropriate to the administrator user - used for sudo access on the cluster
`ClusterName` | Select the name for your cluster
`ClusterUser` | Select a username for the cluster user - e.g. `fredflinstone`
`ClusterUserKey` | If providing the cluster to a user other than yourself - enter the public SSH key in full format, e.g. `ssh-rsa 1234 user@mail`
`ClusterUUID` | Enter a cluster unique ID - can be left as default setting
`ClusterwareDepots` | Select a Gridware depot to install
`ClusterwareToken` | Enter a Clusterware unique token - can be left as default setting
`ComputeType` | Select the instance type for the deployed compute nodes
`InstanceType` | Select the instance type for the Clusterware master node
`VolumeSize` | Enter the size of the shared storage pool to create in GB
`NetworkCIDR` | Enter the IP address range of your workstation IP to limit access to the environment - leave default if unknown

Click `Next` - this will take you to the confirmation screen, check the `IAM creation` box: 

[[images/AWS-IAM.png]]

Then click `Next` again to begin creating your stack. Once complete - the `Outputs` tab will display the cluster login nodes public IP address. 

##Deploying via AWS CLI tools
1. Obtain the AWS CLI tools: http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-set-up.html
2. Note the location of the previously saved `stack.json` file
3. From the command-line, run the following command - editing the settings - to begin deploying the stack

```bash
stackfile=/home/testuser/stack.json
aws cloudformation create-stack \
    --stack-name cluster1 \
    --on-failure ROLLBACK \
    --capabilities CAPABILITY_IAM \
    --template-body file:///$stackfile \
    --parameters \
      ParameterKey=ClusterName,ParameterValue="awscluster" \
      ParameterKey=ClusterUUID,ParameterValue="11111111-2222-3333-444444444444" \
      ParameterKey=ClusterwareToken,ParameterValue="1A0a1aaAA1aAAA/aaa1aAA==" \
      ParameterKey=ClusterUser,ParameterValue="alces" \
      ParameterKey=ClusterUserKey,ParameterValue="ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDZzUmsgywX4nsvpviq2aqnDX4kSgGF8nWjUMvD7KRV4uuOhtR56dgHwBSXne0PrR+KMmFt8ExH9valnZqYnL6sTG3vB8sFtdXrnXmx+1DjgqWc4Liq3RehJ589K1x8U6692Zoc9ecNZHd/I+r0SPUf2PGypFc4G28BPee/qdIuDDFSu4TWQv2E+f1mv14qRYQK9p7E+f+8UBJ2EBLmAwOeKV+uVGUtSZQvl8nTZDONzY88qHDHpjwu5zbk4l0pDXznNY3tO7A4TMnhoKr0I1Q0KX6I/S11Jq52pubfPlmq4Xdcefg0Ou0M7NXozhsgEhM5KYTs/qkNrMCXTPJLGSbL clouduser" \
      ParameterKey=InstanceType,ParameterValue="t2.small" \
      ParameterKey=AdminKey,ParameterValue="alces-aws" \
      ParameterKey=VolumeSize,ParameterValue="500" \
      ParameterKey=ComputeType,ParameterValue="t2.large" \
      ParameterKey=ClusterwareDepots,ParameterValue="chemistry" \
      ParameterKey=NetworkCIDR,ParameterValue="0.0.0.0/0"
```

##Shared SSD storage configuration
Filesystem creation time can be extremely variable - many factors may increase the time to create a filesystem including: 

* Instance type (CPU, memory available)
* Volume size
* IOPs available to volume

To reduce the overall initial setup time of the cluster, the storage configuration stage is performed once the cluster has been deployed. 

Once logged on to the `login` node of your cluster as the `administrator` user (default `alces`) - run the following configuration script: 

```bash
$ sh /home/alces/dataconfig.sh
```

The `dataconfig.sh` script will: 

* Format the SSD volume in `ext4` format
* Create a directory to mount the volume to: `data`
* Mount the formatted volume to the `data` directory
* Add an entry to `/etc/fstab` and `/etc/exports`
* Tell each of the configured compute nodes to mount the `/data` volume
