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
To begin - from the Horizon dashboard, navigate to the `Project -> Compute -> Instances` tab, then select the `Launch Instance` button to begin launching the Galaxy instance. 

1. **Details tab**
  * Leave settings default unless specified below
  * `Instance Name`: `login1-galaxy`, or user preference
  * `Flavor`: Select a flavour type for your Galaxy instance
  * `Instance Count`: 1
  * `Instance Boot Source`: `Boot from image->"Galaxy CentOS 7"`
2. **Access & Security tab**
  * `Key Pair`: Select your OpenStack keypair
  * `Security Groups`: Default
3. **Networking tab**
  * Selected networks: `internal`
4. **Post-Creation tab**
  * `Customization script source`: Direct input. Obtain user data example from `https://raw.githubusercontent.com/alces-software/imageware/1.0/support/userdata-examples/openstack/galaxy/login?token=AKD0RnOyZ5g1sENlKSla2DmobwXJm5oUks5Wpiw5wA%3D%3D`

Once finished, click the `Launch` button to deploy the Galaxy instance. Assign a floating-IP to the instance to enable SSH access. 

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