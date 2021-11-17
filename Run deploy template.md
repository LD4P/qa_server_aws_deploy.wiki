[back to Overview](Home)

## Run aws-deploy.yaml template

Reference: [AWS cloudformation commands](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/)

```
aws cloudformation create-stack --stack-name lookup-server \
    --profile lookup-cloudformation-user \
    --template-body file://./aws-deploy.yaml \
    --parameters file://./deploy-parameters.env \ 
    --role-arn arn:aws:iam::<your_account_id>:role/qa-role \
    --capabilities CAPABILITY_NAMED_IAM
```
where,
* `--stack-name` - a unique name to hold the created resources.  You will get an error if a stack with the name already exists.
* `--profile` - is the name of the credentials in `.aws/credentials` as setup in [[Required Permissions]].  Use the same profile as used for the `aws-resources.yaml` template.
* `--template-body` - the path to `aws-deploy.yaml` template
* `--parameters` - the path to `deploy-parameters.env` created in the [[Set deploy parameters]]
* `--role-arn` - your AWS Administrator will provide you this value which identifies the role that is executing the command.  Use the same role as used for the `aws-resources.yaml` template
* `--capabilities CAPABILITY_NAMED_IAM` - indicates that you are aware that this template can affect permissions in your AWS account (e.g. create new AWS Identity and Access Management (IAM) users)

| |
| --- |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) If you used a name other than `.parameters.env`, pass that name as `--parameters`._ |

| |
| --- |
| ![info_24](https://cloud.githubusercontent.com/assets/6855473/13064436/c4b6f706-d420-11e5-99d6-b8a3768a19c9.png) If you are using multi-staged testing of deployments, you will want to name the stack accordingly (e.g. lookup-staging-server)._ |


### Check the status of the resource stack

The steps for checking the status of the stack creation process are the same as used for the first template.  See [Check the status of the resource stack](Run-resource-allocation-template#Check-the-status-of-the-resource-stack) for more information.


### Delete the resource stack

The steps for deleting the stack are the same as used for the first template.  See [Delete the resource stack](Run-resource-allocation-template#Delete-the-resource-stack) for more information.

| |
| --- |
| ![warning_24](https://cloud.githubusercontent.com/assets/6855473/13064699/3f12e116-d423-11e5-8fce-34d5f360ad41.png)  _WARNING: Running this command cannot be undone.  The resources will be destroyed._ |


## Validation and Outputs

You can confirm the status of the stack creation process and get information about the outputs of the resource allocation template in the [CloudFormation Console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks?filteringStatus=active&filteringText=&viewNested=true&hideStacks=false).

* find the stack with the name you used for `--stack-name` while executing the `create-stack` command
* the status should be `CREATE_COMPLETE` when the create process completes  (If the status is `CREATE_IN_PROGRESS`, the create process is still running.)
* click on the stack's name
* click on the Outputs tab



TODO: What will the user see on the Outputs tab for this script???



----

[Previous](Set-deploy-parameters) | [Next](Setup DNS record and SSL cert)
