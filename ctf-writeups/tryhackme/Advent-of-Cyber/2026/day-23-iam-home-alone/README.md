# Day 23 — IAM Home Alone

## Overview

In this TryHackMe Advent of Cyber challenge, I investigated an AWS environment using the AWS Management Console. The exercise focused on Identity and Access Management (IAM), role permissions and trust relationships, Amazon S3, and AWS Lambda.

## Investigation

### 1. IAM enumeration and policy review

I reviewed the available IAM users and their attached permissions, then inspected the account's roles and customer-managed policies. The evidence includes the `TempUserPolicy` and `PowerPlantAuditAccess` policy views. This helped establish which actions and resources were permitted by the policies rather than assuming access from a role or user name alone.

### 2. Role assumption and trust relationships

I examined the relevant role's trust relationship and used the Switch Role workflow to access the role. The trust policy shown in the evidence specifies the principal and the `sts:AssumeRole` action. This demonstrates why both sides matter, a principal needs permission to request role assumption, and the target role must trust that principal.

### 3. Amazon S3 inspection

After obtaining the relevant role context, I located the Wareville power-plant audit bucket and inspected its objects. The screenshots document the bucket and its object listing. I kept the write-up focused on the visible evidence and have not reproduced any sensitive values.

### 4. AWS Lambda investigation

I located the `PowerPlantUnlock` Lambda function and reviewed its code and test-event workflow. The handler checks a supplied password against an expected value held in an environment variable. The first test returned `ACCESS DENIED`, indicating that the supplied value did not satisfy the check. After using the correct challenge input, the function returned `ACCESS GRANTED` and reported that the listed power-plant components were unlocked.

The test-event password and the completion flag have been redacted from the public screenshots.

## Security observations

- IAM permissions should follow least privilege and be limited to the actions and resources a principal needs.
- Role assumption depends on both the caller's permissions and the target role's trust policy.
- S3 bucket and object access should be explicitly restricted and regularly reviewed.
- Secrets should not be embedded in source code or exposed in screenshots, logs, or test-event definitions. Where possible, use an appropriate secrets-management mechanism and tightly scoped access.
- Lambda functions should validate inputs securely and avoid exposing sensitive configuration or outputs.

## Evidence

The screenshots below document the IAM review, role trust and switching workflow, S3 bucket inspection, and Lambda investigation. Sensitive challenge values have been obscured.

### Evidence 01

![Day 23 evidence 01](screenshots/01-evidence.jpg)

### Evidence 02

![Day 23 evidence 02](screenshots/02-evidence.jpg)

### Evidence 03

![Day 23 evidence 03](screenshots/03-evidence.jpg)

### Evidence 04

![Day 23 evidence 04](screenshots/04-evidence.jpg)

### Evidence 05

![Day 23 evidence 05](screenshots/05-evidence.jpg)

### Evidence 06

![Day 23 evidence 06](screenshots/06-evidence.jpg)

### Evidence 07

![Day 23 evidence 07](screenshots/07-evidence.jpg)

### Evidence 08

![Day 23 evidence 08](screenshots/08-evidence.jpg)

### Evidence 09

![Day 23 evidence 09](screenshots/09-evidence.jpg)

### Evidence 10

![Day 23 evidence 10](screenshots/10-evidence.jpg)

### Evidence 11

![Day 23 evidence 11](screenshots/11-evidence.jpg)

### Evidence 12

![Day 23 evidence 12](screenshots/12-evidence.jpg)

### Evidence 13

![Day 23 evidence 13](screenshots/13-evidence.jpg)

### Evidence 14

![Day 23 evidence 14](screenshots/14-evidence.jpg)

