Bulk import IAM users into iam identity center:
- Keep in mind you need to have SAML IdP
- But in our case we will be using an on premise AD...
- Which we cant set up because its too expensive 36.00 a month for slow speeds or 108.00 for speed. 
- First you would setup an AD Connector:

![image](https://user-images.githubusercontent.com/62860262/200922329-3181e70d-edf2-4379-92d4-7b67bd393f74.png)

- Then you would follow these steps with the VPC and subnets that tanner created. 
- Then head over to IAM identity center and click change identity source and then click active directory and choose it then it should pull the accounts.

![image](https://user-images.githubusercontent.com/62860262/200923250-7b2ade03-62a9-469f-86db-927d9f7da508.png)

**In our case, we would need to automate the creation of accounts for the On Premise AD which is already created**

- So what I began working on is working on a script that would mass important into an Identity Center Directory
- I set up AWS CLI in Visual Studio Code:

![image](https://user-images.githubusercontent.com/62860262/200939673-affca52e-b639-4af3-9a3b-286a0f4ea757.png)

- This requires a secret key and access key for the IAM account.
### My script for creation of IAM users test:

- I use Cloud formation to create a stack and run the script I created:

![image](https://user-images.githubusercontent.com/62860262/200948695-a77ce71c-231f-4d86-999a-9668c6689a20.png)

- It is in progress...

![image](https://user-images.githubusercontent.com/62860262/200948876-442bc2e7-8530-4a8b-b149-810987f72d42.png)

- It failed, defined the policy incorrectly...let me try again.

![image](https://user-images.githubusercontent.com/62860262/200949466-1dd994c3-cda0-448a-9aed-25fbc2a28873.png)

And on attempt 3 we have success:

![image](https://user-images.githubusercontent.com/62860262/200951147-daecb893-1e0d-4585-9aae-5c7cc3255111.png)

![image](https://user-images.githubusercontent.com/62860262/200951209-4547d4a6-1cea-483f-bacd-5aed34f69673.png)

- And we see here the policy that was created:

![image](https://user-images.githubusercontent.com/62860262/200951350-5705652a-a558-433d-af36-69e66b90c274.png)

- Here is my script:
* [Creating Users Script through Cloud Formation](https://github.com/Kahuna915/Capstone-Design/blob/main/Creating%20users.yml)


## Resources used:
### AWS AD on prem to cloud:
https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_ad_connector.html
https://docs.aws.amazon.com/singlesignon/latest/userguide/connectonpremad.html
https://docs.aws.amazon.com/singlesignon/latest/userguide/manage-your-identity-source-ad.html
### Setting Up Auto accounts for IAM users:
https://aws.amazon.com/blogs/security/how-to-bulk-import-users-and-groups-from-csv-into-aws-sso/
### AWS control tower account import:
https://aws.amazon.com/blogs/architecture/field-notes-enroll-existing-aws-accounts-into-aws-control-tower/ 
### AWS to VSCode & beginning of YAML
https://www.sqlshack.com/getting-started-with-aws-toolkit-for-visual-studio-code/
https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-iam-user.html
https://www.techtarget.com/searchaws/video/Automate-user-and-group-creation-with-this-AWS-IAM-tutorial
