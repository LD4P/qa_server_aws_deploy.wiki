[back to Overview](Home)

## Manual steps before running the next template

Between executing aws-cloudformation.yaml and aws-prerequisites.yaml, do the following manual steps
* place the app’s .env file in the root of S3 bucket
* load authority files onto the EFS drive by putting them in the `/authorities` directory in S3 and wait for datasync to copy them to EFS

**Coming Soon**

The prerequisites template will produce several outputs that you will need for the next steps. To get these, you can use the CloudFormation console to view your completed stack, and look under the Outputs tab. There you will find five pieces of information: the VolumeId, AuthorityAccessPointId, DatabaseAccessPointId, S3ToEfsTask, and S3BucketName; this last one will be the same value that you chose when running the prerequisites template, and it's the first one you need to use.

Using your AWS account's [S3 web console](https://s3.console.aws.amazon.com/s3/home), 

----

[Previous](Run-prerequisites-template) | [Next](Set-deploy-parameters)
