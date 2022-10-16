# Admin Accounts/Roles:
- Within the AWS IAM management console, select users in the navigation pane
- Create the User and generate them an access key (note they will not be admin at this point)
- Select the user and select groups add them to the admin group
- You can have aws autogenerate the password every 90 days or create one for yourself
- We can also link Admin accounts within on prem AD to the cloud...
    - In the cloud sign in with admin perms to the cloud management
    - Then open windows server manager and navigate to tools > active directory users and computers
    - Navigate to AWS delegated groups | Right-click Aws delegated fine grained password policy administrators and select properties
    - From here switch to members tab and choose add
    - Choose locations | then select example.local (the domain) 
    - In the enter object names select on-premises fine grained password policy admins.
    - Click ok to add 
    - Now any member within fine grained password policy admins group will have permissions to manage password polices within the AWS AD 
![image](https://user-images.githubusercontent.com/62860262/193148407-699b6374-2b6c-4e94-abd2-7bc5a36f1c39.png)

     - Would this be something the client would be interested in? Or would the client want the more traditional way of having our on prem and cloud have different permissions or the same just recreated?
 
### Create AWS groups from the CLI:
- aws iam create-group --group-name name_of_group
- Add a policy to a group
    - aws iam attach-group-policy --group-name Admins --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

## Account Roles and policies:

| AWS Service List  |  Brief Description | 
| ------------- | ------------- |
| [Amazon EC2](https://aws.amazon.com/ec2/)  | A secure, reliable, performing computing infrastructure meeting business demands.  |
| [Amazon S3](https://aws.amazon.com/s3/)  | Object Storage AWS service, highly scalable. Helps users access any quantity of data from anywhere. |
| [AWS Aurora](https://aws.amazon.com/rds/aurora/) | A MySQL and PostgreSQL compatible relational database with high performance. Five times faster than standard MySQL databases. |
| [Amazon DynamoDB](https://aws.amazon.com/dynamodb/) | Fully managed and server less NoSQL database AWS service.  |
| [Amazon RDS](https://aws.amazon.com/rds/)  | Managed Relational Database AWS Service for MYSQL, PostgreSQL, Oracle, SQL Server, and MariaDB.   |
| [Amazon Lambda](https://aws.amazon.com/lambda/)  | Server less and event-driven computing AWS service. Runs codes automatically.  |
| [Amazon VPC](https://aws.amazon.com/lambda/)  | Controls the virtual networking environment, such as resource placement, connectivity and security.   |
| [Amazon CloudFront](https://aws.amazon.com/cloudfront/)  | Delivers data with high speed and low latency.   |
| [AWS Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/)  | Supports running and managing web applications.  |
| [Amazon EC2 Auto-Scaling](https://aws.amazon.com/autoscaling/)  | AWS Service that scales computing capacity to meet the demands accurately. It adds or removes EC2 instances automatically.  |
| [Amazon ElastiCache](https://aws.amazon.com/elasticache/) | Fully-managed, flexible, in-memory caching AWS service. Helps to increase performance of applications and databases  |
| [Amazon S3 Glacier](https://aws.amazon.com/s3/storage-classes/glacier/) | Archive storage in the cloud at very low cost. There is instant retrieval, flexible retrieval and deep archive.   |
| [Amazon Lightsail](https://aws.amazon.com/lightsail/)  | Website and applications building AWS Service.   |
| [Amazon Sagemaker](https://aws.amazon.com/sagemaker/)  | AWS service that allows building, training and deploying machine learning models at a large capacity.  |
| [Amazon SNS](https://aws.amazon.com/sns/)  | Simple Notification Service; is a messaging service between application to application (A2P) and Appllication to Person (A2Person).  |
| [Amazon EBS](https://aws.amazon.com/ebs/) | Elastic Block Store; a block storage service. Supports scaling high-performance workloads such as SAP, Oracle and Microsoft products. |
| [Amazon Kinesis](https://aws.amazon.com/kinesis/) | Analyses the video and data streams; it collects processes, and analyzes all types of streaming data. |
| [Amazon Elastic File System (EFS)](https://aws.amazon.com/efs/) | Fully managed file system for Amazon EC2.   |
| [AWS IAM](https://aws.amazon.com/iam/)  | Identity and Access Management service offered to securely access the applications and resources.   |
| [Amazon SQS](https://aws.amazon.com/sqs/)  | Messaging queuing service. There's two types of message queuing services: SQS standard and SQS FIFO. |
| [Amazon RedShift](https://aws.amazon.com/redshift/) | Warehousing service, allows analysis of all data in databases, lakes, warehouses and third- party data. |
| [Amazon Cloudwatch](https://aws.amazon.com/cloudwatch/) | Monitors cloud resources and applications keenly. Can get a complete view of the health of AWS resources, applications and services running on AWS and on premises.  |
| [Amazon Chime](https://aws.amazon.com/chime/)  | Communication service. Offers audio calling, video calling and screen sharing capabilities.   |
| [Amazon Cognito](https://aws.amazon.com/cognito/) | Identity management AWS service. Allows easier sign in and access to web and mobile apps.  |
| [Amazon Inspector](https://aws.amazon.com/inspector/)  | Automated vulnerability management service. Allows scanning for software vulnerability's and unwanted network exposure.  |
| [Amazon AWS Firewall Manager](https://aws.amazon.com/firewall-manager/) | Central management service of firewall rules across all firewall applications and accounts.  |
| [Amazon Appflow](https://aws.amazon.com/appflow/)  | No-code service that allows the integration of Software as a Service applications and AWS services. It automates dataflows integrating third-party application and AWS services without using codes. |
| [Amazon Route 53](https://aws.amazon.com/route53/) | Cloud DNS service. Allows end users to connect with Amazon EC2, Elastic load balancers, S3 Buckets and outside AWS.  |
| [AWS Cloud Formation](https://aws.amazon.com/cloudformation/) | Creates and manages resources with templates. A single platform which handles all AWS accounts across the globe. Automtes resource management with AWS service integration and offers turnkey application distribution and governance controls.  |
| [AWS Key Management Service (KMS)](https://aws.amazon.com/kms/) | Manages the creation and control of encryption keys.   |





- All Accounts:
    - All accounts should have MFA
    - Passwords that expire at the end of each semester or year
- Admin II
    - Should be select few, Professors, Capstone Team and that is it. 
    - Complete access across the board to everything, once capstone team graduates; accounts should be immediately deleted/disabled
    - Should be focused on billing 
    - Admins should have MFA or Two factor security keys

- Admin I
    - A group of students deemed by the teachers proficient
    - Either paid/unpaid (maybe Leahy)
    - Have access to password resetting, account creation, certain groups instances (to troubleshoot VMs)
    - Should be able to monitor AD and other infrastructures health
    - Cater to the teachers needs, fix/improve upon what is already built
- CNCS Student II
    - Group of students for more advanced classes
    - More resources, faster computing
    - More secure and separated environment
    - Basic privilege's should be able to create an EC2 instance 
     - Amazon S3, AWS IAM, AWS Aurora, Amazon DynamoDB?, Amazon RDS? Amazon VPC? Amazon CloudFront?, Amazon S3 Glacier, Amazon LightSail?, Amazon EFS? Amazon Cloudwatch?, Amazon Cognito, AWS Firewall manager?, Amazon Appflow, Amazon Route 53, KMS, AWS Cloud Formation
    - Should not be able to touch infrastructure or see lower level classes work
    - Should automatically shut down in 4 hours
- CNCS Student I
    - Able to launch an EC2 instance
    - Average resources 
    - Should automatically shut down an instance after 2 hours 
    - Amazon S3, AWS IAM, AWS Aurora, Amazon DynamoDB?, Amazon RDS?, AWS Elastic Beanstalk?, Amazon S3 Glacier, Amazon SNS?, Amazon EFS?, Amazon Chime? Amazon Cognito, KMS, 
- Forensic Students
    - Very basic rights
    - AWS Aurora, Amazon DynamoDB?, Amazon RDS? 
### Other thoughts
- Use firewall software to restrict access to the infrastructure, only open ports if they have reasons to be open, and make closed ports as part as the default security policy
- Possibly keep access to only those within that US-region1 or limit to specific IP addresses
- Should create a video for students to know how to properly access their cloud environment and other videos for admins to know security policies and how infrastructure is placed. 
- Should have a risk assessment taken yearly if not every half a year to make sure vulnerabilities are being fixed as they are found. 

## Documentation
* [[Demo1 IAM | IAM Identity Center]]

### Refrences:
https://mindmajix.com/top-aws-services 

https://blog.rsisecurity.com/understanding-cloud-security-policy-nists-recommendations/ 

   



