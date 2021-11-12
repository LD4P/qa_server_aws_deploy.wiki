[back to Overview](Home)

## Deploying with the Templates

The person running the templates must have permissions that allow them to provision the resources created by the templates.  Specifically, the user must be able to...

* create EC2 cluster through ECS ([EC2 console](https://console.aws.amazon.com/ec2))
* request an S3 bucket ([S3 console](https://s3.console.aws.amazon.com/s3))
* create EFS mounts ([EFS console](https://console.aws.amazon.com/efs#/file-systems))
* set up IAM access roles ([IAM dashboard](https://console.aws.amazon.com/iam/home?#/home))

Once your AWS administrator at your institution grants you access, they will provide you with credentials to add to `.aws/credentials`.  You will need to give the credential a profile name (e.g. lookup-cloudformation-user).  The entry will be in the form...

```
[lookup-cloudformation-user]
region=us-east-1
aws_access_key_id     = XXXXXXXXXXXXXXXXXXXX
aws_secret_access_key = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```


----

[Previous](Architecture) | [Next](Set prerequisites parameters)
