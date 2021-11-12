[back to Overview](Home)

## Set values in `prerequisites.env`

This section describes how to set parameters in `prerequisites.env`.  The env file is read by `aws-prerequisites.yaml` to complete the setup process for prerequisite resources.

Copy `prerequisites.env.example` and name it with a `.env` extension (e.g. `prerequisites.env`).  Edit this file and update parameter values as instructed in the following steps.

| | |
| --- | --- |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png)  | _NOTE: You can have multiple versions of `.prerequisites.env` to support multi-staged testing of deployments (e.g. `.prerequisites-staging.env`, `.prerequisites-production.env`).  The name of the file is passed to the template as part of the command to execute the `aws-prerequisites.yaml` template._ |

### AWS VPC ID

Reference: [Amazon Virtural Private Cloud - User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/working-with-vpcs.html)

You will need a VPC and 2 subnets created in advance. Once you have the IDs, you will set them as the `"ParameterValue"` for the following keys.  

* `"ParameterKey": AWSVpcId` - set to the id to the VPC ID (usually provided by your admin) (e.g. "vpc-4d4bec2b")
* `"ParameterKey": SubnetIds` - set to a comma separated list of the 2 subnet IDs (usually provided by your admin) (e.g. "subnet-d7ad4ca1,subnet-83a890da")

| |
| - |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) _Typically, your administrator or central IT service will create these for you.  You can request the VPC ID and Subnet IDs to use. See the reference document for more information if your institution does not provide these services._ |

### S3 Bucket

Reference: [Amazon Simple Storage Service - User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html): [Working with buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/creating-buckets-s3.html)

The templates will create the S3 bucket.  All you need to do is select the name you want to use for the bucket and set it as the `"ParameterValue"` for the following key.

* `"ParameterKey": S3BucketName` - set to the name you want assigned to the S3 bucket (e.g. "lookup-bucket")

| |
| --- |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png)  _NOTE: If you are using multi-staged testing of deployments, you will want have a bucket for each deployment (e.g. "lookup-staging-bucket", "lookup-production-bucket").  Set the appropriate value in the env file supporting each deployment._ |

### EFS Mount

Reference: * [Amazon Elastic File System - User Guide](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html): [Working with Amazon EFS Access Points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html)

The templates will create the EFS drive and two access points for the database and authority files.  All you need to do is to select the names you want to use for these and set them as the `"ParameterValue"` for the following keys.

* `"ParameterKey": EFSName` - set to the name you want assigned to the EFS drive (e.g. "lookup-filesystem")
* `"ParameterKey": EFSDatabaseAccessPoint` - set to the name you want assigned to the EFS access point for the database (e.g. "lookup-database-ap")
* `"ParameterKey": EFSAuthoritiesAccessPoint` - set to the name you want assigned to the EFS access point for the authority configuration files (e.g. "lookup-authorities-ap")

| |
| --- |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png)  _NOTE: If you are using multi-staged testing of deployments, you will want have an EFS mount for each deployment (e.g. "lookup-staging-filesystem", "lookup-production-filesystem", "lookup-staging-database-ap", "lookup-production-database-ap", "lookup-staging-authorities-ap", "lookup-production-authorities-ap").  Set the appropriate value in the env file supporting each deployment._ |


----

[Previous](Deploying-with-Templates) | [Next](Run-prerequisites-template)
