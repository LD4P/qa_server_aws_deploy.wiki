[back to Overview](Home)

## Run aws-prerequisites.yaml template

Reference: [AWS cloudformation commands](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/)

### Create the resource stack

Reference: [AWS cloudformation - create-stack command](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/create-stack.html)

The command to create the stack that creates the prerequisite resources is...

```
aws cloudformation create-stack --stack-name lookup-prerequisites \
    --profile lookup-cloudformation-user \
    --template-body file://./aws-prerequisites.yaml \
    --parameters file://./prerequisites.env \
    --role-arn arn:aws:iam::<your_account_id>:role/lookup-cloudformation-role \
    --capabilities CAPABILITY_IAM
```
where,
* `--stack-name` - a unique name to hold the created resources.  You will get an error if a stack with the name already exists.
* `--profile` - is the name of the credentials in `.aws/credentials` as setup in [[Required Permissions]]
* `--template-body` - the path to `aws-prerequisites.yaml` template
* `--parameters` - the path to `prerequisites.env` created in the [[Set prerequisites parameters]]
* `--role-arn` - your AWS Administrator will provide you this value which identifies the role that is executing the command
* `--capabilities CAPABILITY_IAM` - indicates that you are aware that this template can affect permissions in your AWS account (e.g. create new AWS Identity and Access Management (IAM) users)

| |
| --- |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) If you used a name other than `.prerequisites.env`, pass that name as `--parameters`._ |

| |
| --- |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) If you are using multi-staged testing of deployments, you will want to name the stack accordingly (e.g. lookup-staging-prerequisites)._ |

### Check the status of the resource stack

Reference: [AWS cloudformation - describe-stacks command](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/describe-stacks.html)

To check the status of the resources created by this template, execute the following command.

```
aws cloudformation describe-stacks --stack-name lookup-prerequisites
```
where,
* `--stack-name` - is the name assigned with the `create-stack` command

If status reports as:
* `"StackStatus": "ROLLBACK_IN_PROGRESS"` - an error occurred
* `"StackStatus": "CREATE_IN_PROGRESS"` - the stack was successfully created
* `"StackStatus": "CREATE_COMPLETE"` - the stack was successfully created

You should also see a list of `"Outputs"` that include the resources created in the stack (e.g. S3 bucket, EFS mount)

You can get more information about errors and created resources in the [CloudFormation Web Console](https://console.aws.amazon.com/cloudformation/home)

### Delete the resource stack

Reference: [AWS cloudformation - delete-stack command](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/delete-stack.html)

During initial testing, you may have the need to recreate the resource stack.  Before running the `create-stack` command again, you will first need to delete the stack.

```
aws cloudformation delete-stack --stack-name lookup-prerequisites
```
where,
* `--stack-name` - is the name assigned with the `create-stack` command

| |
| --- |
| ![warning_24](https://cloud.githubusercontent.com/assets/6855473/13064699/3f12e116-d423-11e5-8fce-34d5f360ad41.png)  _WARNING: Running this command cannot be undone.  The resources will be destroyed._ |


## Validation and Outputs

You can confirm the status of the stack creation process and get information about the outputs of the prerequisites template in the [CloudFormation Console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks?filteringStatus=active&filteringText=&viewNested=true&hideStacks=false).

* find the stack with the name you used for `--stack-name` while executing the `create-stack` command
* the status should be `CREATE_COMPLETE` when the create process completes  (If the status is `CREATE_IN_PROGRESS`, the create process is still running.)
* click on the stack's name
* click on the Outputs tab

From Outputs tab, make note of the following as this information will be needed in later steps.

* AuthorityAccessPointId
* DatabaseAccessPointId
* S3BucketName (name you assigned in [[Set prerequisites parameters]])
* S3ToEfsTask
* VolumeId


----

[Previous](Set-prerequisites-parameters) | [Next](Upload-files-to-S3)
