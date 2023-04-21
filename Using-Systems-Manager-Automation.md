# Steps to use a pre-created automation
1. Enter [Systems Manager Automation](https://us-east-2.console.aws.amazon.com/systems-manager/automation?region=us-east-2#)  
2. Execute Automation  
![image](https://user-images.githubusercontent.com/70591825/233737363-24c3e946-7f70-4991-9ffd-862c93eb9206.png)  
3. Select a Document  
![image](https://user-images.githubusercontent.com/70591825/233737406-b2824d83-737f-42d5-8ff0-0944ad4474ce.png)  
4. Select where you would want it to execute (We are going to do Simple Execution)    
![image](https://user-images.githubusercontent.com/70591825/233738357-80b0d611-b4c4-4c8f-8ff2-b7d46eab30ec.png)   
5. Enter the Parameters  
![image](https://user-images.githubusercontent.com/70591825/233740868-9e2113b7-df43-4f04-b382-7ac871527ef2.png)

# YAML File to automate the creation of EC2 instances with the Cyberlocal-EC2 Tag
```
---
schemaVersion: '0.3'
description: Automate creation of EC2 instance with tag "Cyberlocal-EC2"
assumeRole: '{{AutomationAssumeRole}}'
parameters:
  InstanceType:
    type: String
    default: t2.micro
  ImageId:
    type: String
    default: ami-0c94855ba95c71c99
  SubnetId:
    type: String
    default: subnet-069ab8108ad7de9ec
  SecurityGroupId:
    type: String
    default: sg-07938df6b1b695291
  KeyName:
    type: String
    default: Cyberlocal
  TagValue:
    type: String
    default: Cyberlocal-EC2
mainSteps:
- name: Create_instance
  action: aws:runInstances
  inputs:
    InstanceType: '{{ InstanceType }}'
    ImageId: '{{ ImageId }}'
    SubnetId: '{{ SubnetId }}'
    SecurityGroupIds:
      - '{{ SecurityGroupId }}'
    KeyName: '{{ KeyName }}'
    TagSpecifications:
      - ResourceType: instance
        Tags:
          - Key: Name
            Value: '{{ TagValue }}'
  outputs:
    - Name: InstanceId
      Selector: $..Instances[0].InstanceId
```
# YAML file to delete instances unless they have a specific tag
```
---
description: "Delete EC2 instances without 'cyberlocal-ec2' tag"
schemaVersion: "0.3"
assumeRole: "{{ AutomationAssumeRole }}"
parameters:
  InstanceTagName:
    type: "String"
    default: "cyberlocal-ec2"
  Region:
    type: "String"
    default: "us-east-1"
mainSteps:
- name: "Find Instances"
  action: "aws:executeAwsApi"
  inputs:
    Service: "EC2"
    Api: "DescribeInstances"
    Filters:
    - Name: "tag-key"
      Values:
      - "{{ InstanceTagName }}"
  outputs:
    - Name: "InstanceIds"
      Selector: "$.Reservations[*].Instances[*].InstanceId"
- name: "Filter Instances"
  action: "aws:invokeLambdaFunction"
  inputs:
    FunctionName: "arn:aws:lambda:{{ Region }}:{{ AWSAccountId }}:function:FilterEC2Instances"
    Payload:
      InstanceIds: "{{ InstanceIds }}"
  outputs:
    - Name: "FilteredInstanceIds"
      Selector: "$.InstanceIds"
- name: "Terminate Instances"
  action: "aws:executeAwsApi"
  inputs:
    Service: "EC2"
    Api: "TerminateInstances"
    InstanceIds: "{{ FilteredInstanceIds }}"
```
Finished Product  
![image](https://user-images.githubusercontent.com/70591825/233742867-3feb6d26-c9dc-4af4-bc74-f6f65c7d5291.png)  
# Log Systems Manager Automation
Go in to the preferences and select `Send output to CloudWatch`  
![image](https://user-images.githubusercontent.com/70591825/233744969-0399c1d2-f9d6-4717-8285-5695671b7db4.png)

# Troubleshooting
https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-troubleshooting.html


# Sources
[Sample Runbooks](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-authoring-runbooks-parent-child-example.html)  
[Setting Up Automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-setup.html#automation-setup-configure-role)

