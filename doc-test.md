# Cluster Admin Guide

## Table of Contents

## Requirements
The user must be in a Group that allows EMR cluster creation
EMR Software Configurations must exist

## Creating a Software Configuration for Clusters

If the EMR config box is checked, MLiy will not use any of the parameters in the Instance Configurations area, and the Software Configuration becomes EMR exclusive. Software Configurations can be used for creating either Instances or Clusters, but not both.


### EMR Security Groups
The master, slave, and additional security groups can also be set here.

<img src="./img/emr_configs.png" width="800" border="10" />

### Cloudformation Parameters

A set of Cluster Cloudformation parameters are taken from the Django Admin page through Group Config, Software Config, and Params. The fields in these provide parameters that can be used in Cloudformation. There is also an option to provide custom parameters through Software Config and Params.

#### Provided Parameters
MLiy provides a set of parameters that gets passed into the Cloudformation template. These are derived from the Software Config and Group Config in the Django Admin console, as well as from user input in the MLiy web application. The Cloudformation template must have the same Parameter Key to use these parameters.

Note that these are optional. The Cloudformation template does not have to have all of these parameters. MLiy will not include the parameter if it is not in the Cloudformation template.

###### Parameters set from **Group Config**:

|Parameter Key|Description|ExampleParameter Input|
|---|---|---|
|paramEnvironment|Software Development Environment|DEV|
|paramTimeZone|Same as the time zone set in the MLiy webapp|US/Eastern (same timezone as MLiy Web)|
|paramAGS|Tag for the application|MLIY|
|paramSubnetID|Subnet of the cluster, based on the subnet of the MLiy webapp.|subnet-12345678|
|paramEc2KeyName|Key Pair used to access the master node.|MY_KEYPAIR_ON_EC2|

###### Parameters set from **Software Config**:

|Parameter Key|Description|ExampleParameter Input|
|---|---|---|
|paramInstanceType|Instance type to run the clusters on. For multiple types, use custom Cloudformation templates.|r3.4xlarge|
|paramEMRManagedMasterSecurityGroup|Main security group for the master node.|sg-00000000|
|paramEMRManagedSlaveSecurityGroup|Main security group for the slave nodes.|sg-00000000|
|paramAdditionalMasterSecurityGroups|Additional master security groups. These follow the format of ```List<AWS::EC2::SecurityGroup::Id>```. |sg-00000000,sg-11111111,sg-22222222|
|paramAdditionalSlaveSecurityGroups|Additional slave security groups. These follow the format of ```List<AWS::EC2::SecurityGroup::Id>```. |sg-00000000,sg-11111111,sg-22222222|

###### Parameters set by user input:

|Parameter Key|Description|ExampleParameter Input|
|---|---|---|
|paramMarketType|Market type of the cluster, SPOT or ON_DEMAND.|SPOT|
|paramCoreInstanceCount|Number of core nodes on the cluster.|2|
|paramTaskInstanceCount|Number of task nodes on the cluster|0|
|paramBidPrice|Bid price for SPOT clusters.|2|

#### Custom Parameters
MLiy provides a way to specify custom parameters for Cluster Cloudformation templates. The application parses the Cloudformation template for Parameters. It then passes in the corresponding values specified in the Software Config's Params.

1. Get the parameter's name from the Cloudformation template

<img src="./img/spark_template_parameters.png" width="800" border="10" />

2. Create a new Param(s)in the Django admin console with the same name as the one in the Cloudformation template and save. Provide the value(s) as needed.
<img src="./img/new_emr_param.png" width="800" border="10" />

3. Select the Param(s) in the Software Config and save.
<img src="./img/emr_param_software_config.png" width="800" border="10" />

