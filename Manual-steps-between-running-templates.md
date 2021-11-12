[back to Overview](Home)

## Manual steps before running the next template

Between executing aws-cloudformation.yaml and aws-prerequisites.yaml, do the following manual steps
* place the app’s .env file in the root of S3 bucket
* load authority files onto the EFS drive by putting them in the `/authorities` directory in S3 and wait for datasync to copy them to EFS

**Coming Soon**

The prerequisites template will produce several outputs that you will need for the next steps. To get these, you can use the CloudFormation console to view your completed stack, and look under the Outputs tab. There you will find five pieces of information: the VolumeId, AuthorityAccessPointId, DatabaseAccessPointId, S3ToEfsTask, and S3BucketName; this last one will be the same value that you chose when running the prerequisites template, and it's the first one you need to use.

Using your AWS account's [S3 web console](https://s3.console.aws.amazon.com/s3/home), find your bucket in the list of buckets and click on it to open it. You should find a list of your bucket's contents, which may be empty if you have just created it. Now you will need to upload two things to this bucket: an environment file for the application to use, and one or more authority files for the application to query. 

You can download an example of the environment file from [https://github.com/LD4P/qa_server_container/blob/main/.env.example](https://github.com/LD4P/qa_server_container/blob/main/.env.example) and edit it locally to fill in the missing information. You will need to fill in the database credentials with a secure username and passwords, as well as the discogs-key and discogs-secret. After that, make sure you set AUTHORITIES_PATH=authorities which will tell the application where to look for its authority files. When you have filled out everything in the environment file, save it with a different name that ends with .env and upload the file to the root level of your S3 bucket. Click the **Upload** button, and then click the **Add files** button to select and upload the environment file.

Next, you will need to create a folder in the root level of your S3 bucket named "authorities".  

----

[Previous](Run-prerequisites-template) | [Next](Set-deploy-parameters)
