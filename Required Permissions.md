[back to Overview](Home)

## Required Permissions

| |
| - |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) _There are several steps that require a user with broad permissions.  This user will be referred to throughout the documentation as the AWS Administrator.  This person is commonly part of central IT at an institution.  Provide the admin with the list of required permissions._ |

The person running the templates must have permissions that allow them to provision the resources created by the templates.  Specifically, the user must be able to:

* create EC2 cluster through ECS
* request an S3 bucket
* create EFS mounts
* set up IAM access roles

Once your AWS Administrator at your institution grants you access, they will provide you with credentials to add to `.aws/credentials`.  You will need to give the credential a profile name (e.g. lookup-cloudformation-user).  The entry will be in the form:

```
[lookup-cloudformation-user]
region=us-east-1
aws_access_key_id     = XXXXXXXXXXXXXXXXXXXX
aws_secret_access_key = XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

----

[Previous](Architecture) | [Next](Consoles-and-Command-Line-Interface)
