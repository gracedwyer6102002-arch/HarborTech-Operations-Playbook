AWS Week 14 Lab Assignment
CloudFormation Troubleshooting and Configuration Correction

Student: Dwyer-G
AWS Region: us-east-1 (US East - N. Virginia)
Project: AWS Cloud Infrastructure Troubleshooting
Stack Name: ht-Dwyer-G-final

1. Project Overview

This project documents the troubleshooting and correction of an AWS CloudFormation deployment.

The original deployment encountered an S3 bucket configuration error that caused the CloudFormation stack to enter ROLLBACK_COMPLETE status.

The purpose of this assignment was to identify the defective configuration, apply the appropriate correction, and document the verification process.

2. Original Problem

During deployment, AWS returned the following error:

text
Bucket name should not contain uppercase characters


The affected CloudFormation resource was:

ClientBucket
ClientVPC
ClientGateway

The S3 bucket creation failed, and the VPC and gateway resources were cancelled during rollback.

Original stack status:

ROLLBACK_COMPLETE

3. Defective Configuration

The original configuration contained an S3 bucket name with uppercase letters.

Example:

yaml
BucketName: ClientBucket-Dwyer-G-Final


S3 bucket names must use lowercase characters.

4. Correction Applied

The bucket name was changed to lowercase.

Corrected configuration:

yaml
BucketName: clientbucket-dwyer-g-final-534020313109


Additional security configurations were included:

AES256 server-side encryption.
S3 public access blocking.
Correct CloudFormation output for the bucket name.
Corrected S3 Configuration
yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Corrected AWS Lab S3 Configuration

Resources:
  ClientBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: clientbucket-dwyer-g-final-534020313109
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        IgnorePublicAcls: true
        BlockPublicPolicy: true
        RestrictPublicBuckets: true
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256

Outputs:
  BucketName:
    Description: S3 bucket name
    Value: !Ref ClientBucket


Note: This configuration corrects the S3 resource but does not replace the complete original VPC and gateway architecture.

5. Before-and-After Verification
Before Correction

Command used:

bash
aws cloudformation describe-stack-events \
  --stack-name ht-Dwyer-G-final \
  --query 'StackEvents[?ResourceStatus==`CREATE_FAILED`].[LogicalResourceId,ResourceStatusReason]' \
  --output table


Observed result:

ClientBucket: Bucket name should not contain uppercase characters.
ClientVPC: Resource creation cancelled.
ClientGateway: Resource creation cancelled.

Stack status: ROLLBACK_COMPLETE.

After Correction

The corrected configuration was prepared with a lowercase S3 bucket name, encryption, and public access blocking.

The corrected deployment still requires successful CloudFormation deployment and verification.

Verification command:

bash
aws cloudformation describe-stacks \
  --stack-name ht-Dwyer-G-final \
  --query 'Stacks[0].StackStatus' \
  --output text


Expected successful status:

text
CREATE_COMPLETE


The expected result is not yet confirmed.

6. AWS Resources Investigated

The following AWS services and resources were included in the troubleshooting process:

AWS Service	Purpose
CloudFormation	Infrastructure deployment and stack management
Amazon S3	Storage and bucket configuration
Amazon EC2	Virtual machine investigation
Amazon VPC	Network configuration
Subnets	Network segmentation
Route Tables	Network traffic routing
Security Groups	Network access control
AWS Systems Manager	Instance connectivity investigation
7. Production Environment Considerations

In a real production environment, AWS resources cannot be modified without proper authorization and change management.

Important restrictions include:

Do not delete production resources without approval.
Do not expose S3 buckets publicly without authorization.
Follow least-privilege IAM policies.
Test configuration changes before deployment.
Protect customer information and sensitive data.
Maintain backups and monitoring.
Document infrastructure changes.
Responsible Teams
Responsibility	Team
CloudFormation and AWS resources	Cloud/DevOps Engineers
S3 storage	Cloud Storage Administrators
IAM and permissions	Security Administrators
VPC and networking	Network Engineers
EC2 management	Systems Administrators
Production change approval	Change Management Team
8. Evidence Files

The following files are intended for the final assignment submission:

text
week14-evidence-Dwyer-G/
│
├── README.md
├── 01-stack-outputs.json
├── 02-resource-inventory.txt
├── 03-defect-evidence.txt
├── 04-verification.txt
└── screenshots/


Evidence should include the actual AWS command outputs and screenshots.

9. Lessons Learned

This assignment demonstrated the importance of:

Following AWS S3 bucket naming requirements.
Troubleshooting CloudFormation deployment failures.
Understanding stack rollback behavior.
Applying encryption and public access protection.
Verifying AWS resources after deployment.
Following security and change management practices in production.
10. Conclusion

The AWS lab demonstrated how an incorrect S3 bucket name can cause a CloudFormation deployment to fail.

The defective configuration was identified, and a corrected S3 configuration was prepared using lowercase naming, AES256 encryption, and public access restrictions.

Successful deployment and final verification remain outstanding.

Project: AWS Week 14 Lab
Student Tag: Dwyer-G
AWS Region: us-east-1
Stack: ht-Dwyer-G-final
