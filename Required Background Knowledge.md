[back to Overview](Home)

## Required Background Knowledge

There is an expectation that you have general knowledge of AWS services and an AWS account.  Some of the services you will need to be familiar with and, for some, set up in advance are:

* [CloudFormation](https://aws.amazon.com/cloudformation/) - CloudFormation processes templates and provisions the ECS, S3, and EFS resources based on the configurations in the templates.
* [VPC](https://aws.amazon.com/vpc/?vpc-blogs.sort-by=item.additionalFields.createdDate&vpc-blogs.sort-order=desc) (Virtual Private Cloud) - Within the VPC, you define a public subnet that provides outside access to the application. You will also define a private subnet(s) that provides access to ECS, S3, and EFS components.  The setup process will include configurations for things like firewall settings within a security group and ports. _(It is common for a VPC to be shared among applications at an institution.)_
* [ECR](https://aws.amazon.com/ecr/) (Elastic Container Registry) - The qa_authority_lookup container is stored in the AWS container registry.  It is also available through Docker Hub.  _**TODO: Add image to docker hub.  Add links to the container images.**_
* [ECS](https://aws.amazon.com/ecs) (Elastic Container Service) - The application running as a Docker container is deployed through ECS on an [EC2](https://aws.amazon.com/ec2) cluster within your VPC. _(The templates will provision and set this up.)_
* [S3 file storage](https://aws.amazon.com/s3/) (Simple Storage Service) - Environment variable configurations are stored in S3. _(The templates will provision and set this up.)_
* [EFS](https://aws.amazon.com/efs/) (Elastic File System) - The database and authority configurations are each stored in EFS which allows them to have mountable drives for access through Docker volumes. _(The templates will provision and set these up.)_


----

[Previous](Home) | [Next](Architecture)
