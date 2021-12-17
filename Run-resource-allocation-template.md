[back to Overview](Home)

## Run aws-resources.yaml template

Reference: [AWS cloudformation commands](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/)

| |
| --- |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) _All commands are written to be run in the `deploy-templates` directory.  You can run them from another location, but will need to update the file paths accordingly._ |

### Create the resource stack

Reference: [AWS cloudformation - create-stack command](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/create-stack.html)

| |
| --- |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) _The command is shown with example values for parameters.  See the descriptions below the command for information on how to determine the correct values to use._ |

The command to create the stack that allocates resources is...

```
aws cloudformation create-stack --stack-name lookup-resources \
    --profile lookup-cloudformation-user \
    --template-body file://./aws-resources.yaml \
    --parameters file://./resources-parameters.env \
    --role-arn arn:aws:iam::<your_account_id>:role/lookup-cloudformation-role \
    --capabilities CAPABILITY_IAM
```
where,
* `--stack-name` - a unique name to hold the created resources.  You will get an error if a stack with the name already exists.
* `--profile` - is the name of the credentials in `.aws/credentials` as setup in [[Required Permissions]]
* `--template-body` - the path to `aws-resources.yaml` template
* `--parameters` - the path to `resources-parameters.env` created in the [[Set resources parameters]]
* `--role-arn` - your AWS Administrator will provide you this value which identifies the role that is executing the command
* `--capabilities CAPABILITY_IAM` - indicates that you are aware that this template can affect permissions in your AWS account (e.g. create new AWS Identity and Access Management (IAM) users)

| |
| --- |
| ![warning_24](https://cloud.githubusercontent.com/assets/6855473/13064699/3f12e116-d423-11e5-8fce-34d5f360ad41.png)  _WARNING: The command will likely fail if you try to execute it across multiple lines.  It is separated into multiple lines for readability.  Substitute your values into the single line command below._ |

For your convenience, the following command is single line with default values (you will still need to substitute your value for `--role-arn`):
```
aws cloudformation create-stack --stack-name lookup-resources --profile lookup-cloudformation-user --template-body file://./aws-resources.yaml --parameters file://./resources-parameters.env --role-arn arn:aws:iam::<your_account_id>:role/lookup-cloudformation-role --capabilities CAPABILITY_IAM
```


### Check the status of the resource stack

Reference: [AWS cloudformation - describe-stacks command](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/describe-stacks.html)

To check the status of the resources created by this template, execute the following command.

```
aws cloudformation describe-stacks --stack-name lookup-resources --profile lookup-cloudformation-user
```
where,
* `--stack-name` - is the name assigned with the `create-stack` command
* `--profile` - is the name of the credentials in `.aws/credentials` as setup in [[Required Permissions]]

If status reports as:
* `"StackStatus": "ROLLBACK_IN_PROGRESS"` or `"ROLLBACK_COMPLETE"` - an error occurred
* `"StackStatus": "CREATE_IN_PROGRESS"` - the stack was successfully created
* `"StackStatus": "CREATE_COMPLETE"` - the stack was successfully created

You should also see a list of `"Outputs"` that include the resources created in the stack (e.g. S3 bucket, EFS mount)

You can get more information about errors and created resources in the [CloudFormation Web Console](https://console.aws.amazon.com/cloudformation/home).  See [Validation and Outputs](#Validation-and-Outputs) section for more information.

| |
| --- |
| ![warning_24](https://cloud.githubusercontent.com/assets/6855473/13064699/3f12e116-d423-11e5-8fce-34d5f360ad41.png)  _WARNING: If an error occurred, you will need to delete the stack and fix the error before trying to create it again._ |


### Delete the resource stack

Reference: [AWS cloudformation - delete-stack command](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/delete-stack.html)

During initial testing, you may have the need to recreate the resource stack.  Before running the `create-stack` command again, you will first need to delete the stack.

| |
| --- |
| ![warning_24](https://cloud.githubusercontent.com/assets/6855473/13064699/3f12e116-d423-11e5-8fce-34d5f360ad41.png)  _WARNING: Before attempting to delete the stack, the S3 bucket must be empty or the delete will fail.  You will not see this on the command line.  You will need to view the status in the CloudFormation console._ |

Empty the S3 bucket:
```
aws s3 rm s3://lookup-bucket/ --recursive
```
where,
* `lookup-bucket` - is the name assigned in section [S3 Bucket](Set-resources-parameters#S3-Bucket) in [[Set resources parameters]]

Confirm the bucket is empty:
```
aws s3 ls s3://lookup-bucket/
```

Delete the stack:
```
aws cloudformation delete-stack --stack-name lookup-resources --profile lookup-cloudformation-user
```
where,
* `--stack-name` - is the name assigned with the `create-stack` command
* `--profile` - is the name of the credentials in `.aws/credentials` as setup in [[Required Permissions]]

| |
| --- |
| ![warning_24](https://cloud.githubusercontent.com/assets/6855473/13064699/3f12e116-d423-11e5-8fce-34d5f360ad41.png)  _WARNING: Running this command cannot be undone.  The resources will be destroyed._ |

You can check the status of the delete process and get more information about errors in the [CloudFormation Web Console](https://console.aws.amazon.com/cloudformation/home).  See [Validation and Outputs](#Validation-and-Outputs) section for more information.


## Validation and Outputs

### Check the status

You can confirm the status of the stack creation process and get information about the outputs of the resource allocation template in the [CloudFormation Console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks?filteringStatus=active&filteringText=&viewNested=true&hideStacks=false).

* find the stack with the name you used for `--stack-name` while executing the `create-stack` command
* the status should be `CREATE_COMPLETE` when the create process completes  (If the status is `CREATE_IN_PROGRESS`, the create process is still running.)
* click on the stack's name
* click on the Outputs tab

If something went wrong, the stack will `ROLLBACK`.  You can get more information in the Events and Resources tabs.

### View the outputs

If the status for the stack is `CREATE_COMPLETE`, you are ready to continue with the deploy.  From Outputs tab, make note of the following as this information will be needed in later steps.

* AuthorityAccessPointId
* DatabaseAccessPointId
* S3BucketName (name you assigned in [[Set resources parameters]])
* S3ToEfsTask
* VolumeId


----

[Previous](Set-resources-parameters) | [Next](Upload-files-to-S3)
