How to deploy a Galaxy research environment using OpenStack.

The following guide will:
* Deploy a single instance hosting the Galaxy research compute environment
* Display how to log in to the Galaxy web interface

#Prerequisites
* OpenStack user account with appropriate resource available
* Access to `primary` project and associated networks
* OpenStack key pair created
* Alces Galaxy image available in environment

#*Optional* Add Alces Galaxy image to environment
To add the latest Alces Galaxy image to your OpenStack environment, if not already available - navigate to the Horizon dashboard, then select the `Project -> Compute-> Images` tab and select the `Create Image` button to begin adding an Alces Galaxy image. 

Enter the following information, leave all other fields blank unless specified below: 

* **Name**: `Galaxy CentOS 7`
* **Description**: `Alces Galaxy for CentOS 7 v1.0.0`
* **Image Location**: `https://s3-eu-west-1.amazonaws.com/images.alces-software.com/imageware/openstack/galaxy/centos7-galaxy-1.0.0.qcow2`
* **Architecture**: `x86_64`
* **Minimum Disk (GB)**: `1`
* **Public**: `Yes`

Click `Create Image` to begin queuing image creation.  

#Deploying a Galaxy research environment
To begin - from the Horizon dashboard, navigate to the `Project -> Orchestration -> Stacks` tab, then select the `Launch Stack` button to begin launching the Galaxy research compute environment. 

1. **Step 1 - Select a template**
  * **Template source**: select choose from URL, enter the following URL: https://raw.githubusercontent.com/alces-software/clusterware-deployment-methods/1.0/openstack-heat/galaxy/single-node.yaml
  * Click `Next`
2. **Step 2 - Launch Stack** - leave settings default unless specified below
  * **Stack name**: Enter a name for the stack, this will define the cluster name
  * **Roleback On Failure**: Enabled
  * **Password for user**: Enter your OpenStack user password
  * **Administrator user key pair**: Select your OpenStack keypair to use, this is used for access to the Galaxy instance via SSH
  * **Galaxy Image**: Select the Alces Galaxy image to use from the available Glance images
  * **Galaxy instance type**: Select the flavour to deploy, this sets the number of CPUs, amount of memory and instance storage capacity
  * Click the `Launch` button

Once the stack has created, the `Outputs` tab will display the Galaxy instances public IP address. 

SSH to the Galaxy instance using the `alces` user, together with the OpenStack key selected on instance creation. The Galaxy configuration stage can take a few minutes to complete depending on the instance type chosen - view the progress with: 

```bash
tail -f /var/log/clusterware/instance.log
```

Once the configuration is complete - gain access information for the Galaxy environment: 

```bash
[alces@login1(galaxy) ~]$ alces about environment
      Clusterware release: 2016.01
         Public host name: galaxy-6291db4d.cloud.compute.estate
         Clusterware name: galaxy-6291db4d
  Galaxy - admin username: admin@galaxy-6291db4d.cloud.compute.estate
  Galaxy - admin password: KFMXu5z1Q4
    Galaxy - access point: https://galaxy-6291db4d.cloud.compute.estate:64443/
       Platform host name: galaxy-master.novalocal
        Public IP address: 10.77.0.156
```

#What's next? 
Read up on using your Galaxy environment

* * https://wiki.galaxyproject.org/