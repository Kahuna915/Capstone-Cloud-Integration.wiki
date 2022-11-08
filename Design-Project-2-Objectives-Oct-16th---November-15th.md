# Deliverable Statement 2:
- For this checkpoint, our team set out to create a fully functional organization including security features, possibly automated account creation, billing, logging, networking, Federated Login. This test organization aims to create an environment in which the team can experiment with various AWS services. From creating IAM accounts to finding new features for billing, a test environment is a growth tool for the team. We believe we have furtherd our knowledge from demo1 and will begin to challenge ourselves even more!

## Project Information

* [Project Milestone](https://github.com/Kahuna915/Capstone-Design/milestone/4)
* [Project Kanban](https://github.com/users/Kahuna915/projects/1/views/1)

***

# Tasks/Goals for DP2:
- Provisioning a single resource to a singular student and not allowing students to see each other
    - During design 1 I tried to figure this out but didn't seem possible with EC2.
    - You can do it for certain applications like S3, creating a bucket folder and tag that to the user.
    - After discussing it with the client he thought it best to use IAM and so I began investigating again. This section I will break down what I tried and why it failed.
    - First I created a IAM user Charlie and attached a permission set I created: 

![image](https://user-images.githubusercontent.com/62860262/200667466-0b4e09dc-4d7c-409e-b381-d6eea2a42114.png)

![image](https://user-images.githubusercontent.com/62860262/200667807-81d4e728-fb43-4012-ba2f-fa5a1782c535.png)


    - This set should only give Charlie access to see everything, but only start and stop instances that are associated with user Charlie
    - I then created an Instance on my account to confirm Charlie could see it:

![image](https://user-images.githubusercontent.com/62860262/200668159-c82a16c6-23c8-41df-90ee-b6a984220c0f.png)

    - I then tried to terminate the instance as Charlie, which isn't allowed...

![image](https://user-images.githubusercontent.com/62860262/200668368-6df6a80f-3ad1-43fa-83eb-037eff1c2448.png)

    - With this logic I began trying to use charlie on the describe instances. Which in theory should only allow charlie to see things attached to himself.

![image](https://user-images.githubusercontent.com/62860262/200668620-7545225a-4d06-4a4e-9f71-d67560682d07.png)

   - Which seemed to worked but....

![image](https://user-images.githubusercontent.com/62860262/200668781-f6b0ea7a-1dca-4dfa-8f7a-fdb36a868f0a.png)

   - Now Charlie needs full EC2 access to his resource. But anytime you try this it fails because ec2 doesn't support specific resources. 

![image](https://user-images.githubusercontent.com/62860262/200669019-5c2582e2-df5a-4865-a252-3c608529575b.png)

   - **Now I will try using tags per specific resource**
   - When trying to give full ec2 access you'll get 50 warnings asking for you to specify a resource:

![image](https://user-images.githubusercontent.com/62860262/200669336-9f3b7768-28ee-433e-b422-4440bfb23e39.png)

    - There is also setting a specific request condition which I tried in the past with AWS username which failed:

![image](https://user-images.githubusercontent.com/62860262/200669486-558f6bd0-67d2-48b2-8939-78c645c6c512.png)

    - I went through and assigned the resources to Charlie's specific arn

![image](https://user-images.githubusercontent.com/62860262/200669603-d20aa96a-b93d-4c47-8f27-e6ad08a74ae6.png)

    - I then tested and keep in mind Charlie should now have full access to everything but seeing everybody's items. 

![image](https://user-images.githubusercontent.com/62860262/200669784-ad237199-174a-4cea-815e-9fdfb82ae9a8.png)

    - Which immediately failed 
    - This was an expansion onto Demo 1. The problem arose and according to multiple resources they say it is not possible to do what I am trying to do. The client has said to start looking into Organizational users. Which I will look at more closely. I have had two phone calls with AWS and they both said that IAM doesn't work that way so its not possible. They told me its role based so say I have Tanner Alex and Noah. Tanner and Alex are in a 8 am class but I am in a 2 pm class. At the start of that 8 am class the professor would attach a role to their IAM account giving them access to that resource for that class period. Tanner and Alex would be able to see each others work within that class. Then after the professor would remove the role and assign Noah that role. Which then allows Noah at 2pm to do the lab. Then the professor has to unassigned it. Obviously this would be allot of moving parts for the professor and would be unreasonably and efficient to use. 
After no success I pulled in my teammates and we were going to look at propagated billing and full service accounts/organizational users. We also will be getting access to paid resources which we believe could be a setting within a paid feature. 

- Federated Login/ SSO W/Cyber.Local
    

- Automated account creation using AWS CLI




- VPC provisioning - Actual Networking/ Creating networks for users
    - Site to site VPN/DNS/ETC 
        - Setting up Different regions
        - Fileshare?
	- Subnet planning
- Billing Quotas / Credits for students
- Admin logging
    - Cloudtrail for organizations
    - Audit manage
    - AWS Detective

## Working demo for November 15th:
- test organization configured with Admin accounts set up, some consolidated billing, networks defined, logging system in place, and federated login structure and student accounts created.