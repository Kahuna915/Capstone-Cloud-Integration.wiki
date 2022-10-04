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
- All Accounts:
    - All accounts should have MFA
    - Passwords that expire at the end of each semester or year
- Admin II
    - Should be select few, Professors, Capstone Team and that is it. 
    - Complete access across the board to everything, wants capstone team graduates; accounts should be immediately deleted/disabled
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
### Link to Services Provided by AWS:
https://mindmajix.com/top-aws-services 

https://blog.rsisecurity.com/understanding-cloud-security-policy-nists-recommendations/ 

   



