[back to Overview](Home)

## Manual steps before running the next template

Between executing aws-cloudformation.yaml and aws-prerequisites.yaml, do the following manual steps
* place the app’s .env file in the root of S3 bucket
* load authority files onto the EFS drive by putting them in the `/authorities` directory in S3 and wait for datasync to copy them to EFS

**Coming Soon**


----

[Previous](Run-prerequisites-template) | [Next](Set-deploy-parameters)
