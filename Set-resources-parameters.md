[back to Overview](Home)

## Set values in `resources-parameters.env`

This section describes how to set parameters in `resources-parameters.env`.  The env file is read by `aws-resources.yaml` to complete the setup process for allocating resources.

Copy `resources-parameters.env.example` and name it with a `.env` extension (e.g. `resources-parameters.env`).  Edit this file and update parameter values as instructed in the following steps.


### AWS VPC ID and Subnet Ids

Reference: [Amazon Virtural Private Cloud - User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/working-with-vpcs.html)

You will need a VPC and 2 subnets created in advance. Once you have the IDs, you will set them as the `"ParameterValue"` for the following keys.  

* `"ParameterKey": AWSVpcId` - set to the id to the VPC ID (usually provided by your AWS Administrator) (e.g. "vpc-4d4bec2b")
* `"ParameterKey": SubnetIds` - set to a comma separated list of the 2 subnet IDs (usually provided by your AWS Administrator) (e.g. "subnet-d7ad4ca1,subnet-83a890da"). Make sure that the 2 subnets are in different Availability Zones.

| |
| - |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) _Typically, your AWS Administrator will provide these to you.  See the reference document for more information if your institution does not provide these services._ |


### S3 Bucket

Reference: [Amazon Simple Storage Service - User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html): [Working with buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/creating-buckets-s3.html)

The templates will create the S3 bucket.  All you need to do is select the name you want to use for the bucket and set it as the `"ParameterValue"` for the following key.

* `"ParameterKey": S3BucketName` - set to the name you want assigned to the S3 bucket (e.g. "lookup-bucket")


### EFS Mount

Reference: * [Amazon Elastic File System - User Guide](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html): [Working with Amazon EFS Access Points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html)

The templates will create the EFS drive and two access points for the database and authority files.  All you need to do is to select the names you want to use for these and set them as the `"ParameterValue"` for the following keys.

* `"ParameterKey": EFSName` - set to the name you want assigned to the EFS drive (e.g. "lookup-filesystem")
* `"ParameterKey": EFSDatabaseAccessPoint` - set to the name you want assigned to the EFS access point for the database (e.g. "lookup-database-ap")
* `"ParameterKey": EFSAuthoritiesAccessPoint` - set to the name you want assigned to the EFS access point for the authority configuration files (e.g. "lookup-authorities-ap")


----

[Previous](Deploying-with-Templates) | [Next](Run-resource-allocation-template)
