[back to Overview](Home)

## Manual steps before running the next template

Between executing aws-cloudformation.yaml and aws-prerequisites.yaml, do the following manual steps
* place the app’s .env file in the root of S3 bucket
* load authority files onto the EFS drive by putting them in the `/authorities` directory in S3 and wait for datasync to copy them to EFS

**Coming Soon**

The prerequisites template will produce several outputs that you will need for the next steps. To get these, you can use the CloudFormation console to view your completed stack, and look under the Outputs tab. There you will find five pieces of information: the VolumeId, AuthorityAccessPointId, DatabaseAccessPointId, S3ToEfsTask, and S3BucketName; this last one will be the same value that you chose when running the prerequisites template, and it's the first one you need to use.

Using your AWS account's [S3 web console](https://s3.console.aws.amazon.com/s3/home), find your bucket in the list of buckets and click on it to open it. You should find a list of your bucket's contents, which may be empty if you have just created it. Now you will need to upload two things to this bucket: an environment file for the application to use, and one or more authority files for the application to query. 

You can download an example of the environment file from [https://github.com/LD4P/qa_server_container/blob/main/.env.example](https://github.com/LD4P/qa_server_container/blob/main/.env.example) and edit it locally to fill in the missing information. You will need to fill in the database credentials with a secure username and passwords, as well as the discogs-key and discogs-secret. After that, make sure you set AUTHORITIES_PATH=authorities which will tell the application where to look for its authority files. When you have filled out everything in the environment file, save it with a different name that ends with .env and upload the file to the root level of your S3 bucket. Click the **Upload** button, and then click the **Add files** button to select your local copy of the environment file. Then click the **Upload** button to upload the file to your bucket.

Next, you will need to create a folder in the root level of your S3 bucket named "authorities". Click the **Create folder** button and enter  **authorities** as the folder name, and then click the **Create folder** button to create the folder in the root level of your bucket. Next, create a folder named "linked_data" inside the authorities folder you just created. Now, you need to upload some authority files into the linked_data folder. A full list of authority files can be found here, ?????? download the linked_data folder to your local machine. Then upload the contents of your linked_data folder into S3, inside the linked_data folder you have just created. You don't need to upload every authority file in the linked_data folder, but the folder in S3 must have a minimum of one authority in order for the application to run correctly. To upload the authority files, click on the linked_data folder in the S3 bucket and then click the **Upload** button, and then click the **Add folder** button. Select your local copy of the linked_data folder and then click the **Upload** button. This will upload the contents of your linked_data folder into the S3 folder.

The final step is for the contents of the S3 bucket to get copied to the EFS drive. This task is handled by an AWS service called DataSync, which was configured for you when you ran the prerequisites template. The DataSync task will automatically upload the contents of the authorities folder into the EFS drive, where the application can read the authority files it contains, and it will keep uploading the contents of the S3 bucket once an hour. So, if you want to add more authority files to the application, DataSync will copy them over once per hour; conversely, if you want to remove authority files from the application, simply remove them from the S3 bucket and DataSync will remove them from the application the next time it runs.

If you don't want to wait an hour, you can manually run the DataSync task from the web console. To do that, open up your AWS account's [DataSync web console](https://console.aws.amazon.com/datasync/home) and you will see a list of Task IDs. One of those Task IDs should match the S3ToEfsTask output from the prerequisites template; click on it to open up the task. Next you should see an **Overview** pane showing the last time the task was run. Below that are several tabs; the **Location** tab should show a **Source location** pane specifying your S3 bucket, and a **Destination location** pane with the EFS drive. The "File share" listed for the EFS drive should match the VolumeId output from the prerequisites template. At the top of this page you should see a **Start** menu. Click on it and then select "Start with defaults" to run the task. This will immediately begin copying the contents of the S3 bucket to the EFS drive.



----

[Previous](Run-prerequisites-template) | [Next](Set-deploy-parameters)
