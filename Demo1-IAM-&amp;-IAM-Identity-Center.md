## Active Directory Service:
- Originally my idea was to use AD, but upon setting up the Organization I didn't want to spend 40$ for the testing on Tanners card so I opted to find alternative free solutions.

## IAM 
- In IAM you can setup users/groups and attach certain policies to said users/groups:

![image](https://user-images.githubusercontent.com/62860262/196056560-fc6bfe93-7c1e-4584-baf9-3e0c56e8d2ed.png)
![image](https://user-images.githubusercontent.com/62860262/196056565-669c1ebb-cc0e-4285-97d0-016c250b0e0a.png)

- With these IAM accounts, I am struggling with giving IAM accounts to access their own environments and not see fellow peers environments.
- I had tried multiple ways, including creating tags of users and assigning the security policy to induvial tags but no matter what the users were able to see each others work. 
- After much research I have come to the conclusion that it is not possible to block the view of IAM users from each other. I can block them from interfering with starting and stopping an instance that is associated with the tag of the user but no matter what they can still see each others instance.

## IAM Identity Center:
After hitting a wall I tried to find a work around; which led me to IAM identity Center
- Here I have user Larry:

![image](https://user-images.githubusercontent.com/62860262/196056955-10c9e43f-58cb-41a2-9a8f-0611698530fa.png)

- Larry is in group CNCS_Student_II, meaning he would be in an advanced class.
- Said group has no permissions, so I created this poweruseraccess for this example:

![image](https://user-images.githubusercontent.com/62860262/196056990-a1ce352e-2ae9-4da1-a4a5-499e87a6e311.png)

- Then to assign this I have to go to AWS accounts select a name(would be class year or would it be the students fully recognized AWS Account):

![image](https://user-images.githubusercontent.com/62860262/196057036-22e97a7f-5419-4109-938d-14cd781de907.png)

- **As you can see it only has full on members of the organization.**
- So if we are having students be full on aws members they would be invited from the organization as shown here:

![image](https://user-images.githubusercontent.com/62860262/196057078-61599401-5b97-42af-b6a9-e2028cb7fc9a.png)

After they accept their accounts will show up in IAM identity center where I can set perms:

![image](https://user-images.githubusercontent.com/62860262/196057096-d5956561-420a-4cc0-bce7-fadd44256cce.png)

- I would then click on their name then go to assign users or groups:

![image](https://user-images.githubusercontent.com/62860262/196057129-447960cd-b7ff-4f4e-935b-7f9e971d3d58.png)

- So by doing this it would assign this group to me and then I would select the permission set “PowerUserAccess”:

![image](https://user-images.githubusercontent.com/62860262/196057147-3b8dcdd8-22ce-47e1-afe8-28c5d0d3cf9a.png)

- So now we can see my account has that “PowerUserAccess” setup for it:

![image](https://user-images.githubusercontent.com/62860262/196057164-eaaf786c-f7ec-40b1-9011-d126cdf9fcc2.png)

- But what of the users in that group I attached?
- Well I can see in permission sets that it is provisioned:

![image](https://user-images.githubusercontent.com/62860262/196057203-d401e761-aca7-46fe-bd21-98702560c179.png)

- I then look at accounts its connected to:

![image](https://user-images.githubusercontent.com/62860262/196057236-1aa150c8-997e-4231-8af1-59d84ae7d038.png)

- Then I click on my account:

![image](https://user-images.githubusercontent.com/62860262/196057256-cbace636-9f7f-49f6-9e60-940da07868cc.png)

- And see all the groups and permissions
- Upon going into CNCS_Student_II:

![image](https://user-images.githubusercontent.com/62860262/196057291-3e60bc8b-b209-46c0-8120-99a6d6389335.png)

- We see jeffery and larry
- And now if I copy the AWS access portal url from the dashboard and click on AWS Account:

![image](https://user-images.githubusercontent.com/62860262/196057343-e18a1a96-9a77-4082-8826-b0187d396417.png)

- We can see that his is linked to my account and giving the IAM users that PowerUserAccess but none of my other permissions. 
- Watch as I go into the IAM config as one of the users:

![image](https://user-images.githubusercontent.com/62860262/196057414-3fc53969-75a7-4b77-bb4a-d5c2218f7033.png)

- I received security errors which should happen because they aren't admins like my admin account. 

- But what if students were to just get their own AWS accounts and we linked them to the OUs on our network?

## Inviting students to AWS 
- With AWS accounts we'd have to raise the amount we have within the organization. But we could setup an OU group such as:
    - First_Year
    - Second_Year
    - Third_Year
    - Fourth_Year
- Then from here we can set permissions based upon the cyber year. Or we can create OUs for certain classes with predefined permissions for the OU and then the students are added straight to the correct OU will always have correct perms. 
    - I have yet to test if they would receive their own environment because when I went to sign in, it was giving me trouble and because I am not the root of the account I asked Tanner to delete them.  
- If students are to get their own AWS accounts it would be beneficial to use Identity Center Service
    - Because you would select add an aws account:
![image](https://user-images.githubusercontent.com/62860262/196057607-1c194ef4-7026-40fc-95e3-4b723a7c20c2.png)

    - You then insert the info or send an invite to a mailing list...ITMSS students
    - Then once the accounts are joined they would appear back in the IAM Identity Center:
![image](https://user-images.githubusercontent.com/62860262/196057657-1b7b98a6-7276-4eeb-8806-daac94c36d4c.png)
    - Then we would have to move it to the correct OU through the organization GUI:
![image](https://user-images.githubusercontent.com/62860262/196057678-84245fc7-3d56-4585-bd0d-1af24032a12b.png)
    - And now test1.test1 is now in the first year OU group which I can assign certain privileges to.
    - And we can see I moved our names under the cyber admin and created a sub ou for the student admin group.
    - And here is what the OU groups would look like:

![image](https://user-images.githubusercontent.com/62860262/196057712-2f9f5334-43c0-4db4-ba1e-84ad944b7844.png)

    - Here is when I learned you can't assign certain permissions to an OU but if you run a script you can point to all accounts within the OU. Something to look at for the next part is the service control policies as they can apply to OUs. 

### Final Thoughts:
- As of now I would say it would be more beneficial to have students create full AWS Accounts and then we can create the permissions for those accounts from there. I believe that creating IAM users for everyone within the school would be beneficial but not practical as you cannot separate the view of students from students. 
### My Next Steps:
- I will meet with the client and determine which way they want me to deep dive. I would like to play around with full on AWS accounts and make sure that they see themselves and nobody else as well. Then from here I can start rolling out the permissions. But I have the layout I think would work best and I have the permissions I want students to want. 

### References:
- https://aws.amazon.com/premiumsupport/knowledge-center/restrict-ec2-iam/
- https://stackoverflow.com/questions/53002205/hide-ec2-instances-from-other-iam-users
- https://www.youtube.com/watch?v=Ragz-TekLBM
- https://www.quora.com/Can-an-IAM-user-restrict-another-IAM-user-from-ec2-instance-usage
- https://d1.awsstatic.com/whitepapers/aws-setting-up-multiuser-environments-education.pdf
- https://cloudonaut.io/aws-sso-instead-of-iam-users/
- https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policy-structure.html#ec2-supported-iam-actions-resources
- https://aws.amazon.com/iam/faqs/
- https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html
- https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/access_controlling.html#access_controlling-resources
- https://docs.aws.amazon.com/IAM/latest/UserGuide/access_controlling.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/access_iam-tags.html
- https://docs.aws.amazon.com/ARG/latest/userguide/resource-groups.html



