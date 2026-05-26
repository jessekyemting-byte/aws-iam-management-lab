# AWS IAM Management Lab

## Overview

This lab documents the complete setup and configuration of AWS Identity and Access Management (IAM), covering users, groups, policies, and Multi-Factor Authentication (MFA). The objective is to practice implementing the **principle of least privilege** in a real AWS environment.

---

## Lab Objectives

- Create and configure IAM Users
- Create IAM Groups with appropriate permission boundaries
- Attach AWS managed policies to groups
- Assign users to groups
- Enable MFA for a user account
- Test and validate permissions for each user

---

## Repository Structure
---

## Resources Created

| Resource         | Name            | Details                                      |
|-----------------|-----------------|----------------------------------------------|
| IAM User 1      | `dev-user`      | Assigned to Developers group                 |
| IAM User 2      | `admin-user`    | Assigned to Administrators group             |
| IAM Group 1     | `Developers`    | Attached policy: `ReadOnlyAccess`            |
| IAM Group 2     | `Administrators`| Attached policy: `AdministratorAccess`       |
| MFA             | `dev-user`      | Virtual MFA device (Google Authenticator)    |

---

## Step-by-Step Configuration

### Phase 1 — Sign In and Open IAM Console

**Step 1 — Log in to AWS Management Console**
1. Go to `https://console.aws.amazon.com`
2. Choose Root user if this is a fresh account
3. Enter your credentials and sign in

**Step 2 — Navigate to IAM**
1. In the top search bar type IAM
2. Click IAM under Services
3. You will land on the IAM Dashboard

---

### Phase 2 — Create IAM Users

**Step 3 — Open the Users section**
1. In the left navigation pane click Users
2. Click the Create user button at the top right

**Step 4 — Create dev-user**
1. User name: enter `dev-user`
2. Check "Provide user access to the AWS Management Console"
3. Select "I want to create an IAM user"
4. Choose Custom password and enter a strong password
5. Click Next
6. Skip permissions for now and click Next again
7. Click Create user
8. Download or copy the credentials — shown only once

**Step 5 — Create admin-user**
1. Click Create user again
2. User name: enter `admin-user`
3. Check "Provide user access to the AWS Management Console"
4. Select "I want to create an IAM user"
5. Set a custom password
6. Click Next, skip permissions, click Next again
7. Click Create user
8. Save the credentials immediately

**Step 6 — Verify both users were created**
1. Return to IAM → Users
2. Confirm both `dev-user` and `admin-user` appear in the list
3. Click each user to confirm their ARN was assigned
4. Take a screenshot of the users list

---

### Phase 3 — Create IAM Groups and Attach Policies

**Step 7 — Navigate to User Groups**
1. In the left navigation pane click User Groups
2. Click Create group at the top right

**Step 8 — Create the Developers group**
1. Group name: enter `Developers`
2. Scroll down to Attach permissions policies
3. In the search box type `ReadOnlyAccess`
4. Scroll to the R section and find the policy named exactly `ReadOnlyAccess`
   - Type: AWS managed - job function
   - Description: Provides read-only access to AWS services and resources
5. Check the box next to it
6. Click Create group

**Step 9 — Create the Administrators group**
1. Click Create group again
2. Group name: enter `Administrators`
3. In the search box type `AdministratorAccess`
4. Check the box next to `AdministratorAccess`
   - Type: AWS managed - job function
   - Description: Provides full access to AWS services and resources
5. Click Create group

**Step 10 — Verify both groups were created**
1. Return to IAM → User Groups
2. Confirm both Developers and Administrators appear
3. Click each group and verify the correct policy is attached under the Permissions tab
4. Take a screenshot of each group

---

### Phase 4 — Add Users to Groups

**Step 11 — Add dev-user to Developers**
1. In IAM → User Groups click on Developers
2. Click the Users tab
3. Click Add users
4. Check the box next to `dev-user`
5. Click Add users

**Step 12 — Add admin-user to Administrators**
1. In IAM → User Groups click on Administrators
2. Click the Users tab
3. Click Add users
4. Check the box next to `admin-user`
5. Click Add users

**Step 13 — Verify group memberships**
1. Go to Developers group → Users tab → confirm dev-user is listed
2. Go to Administrators group → Users tab → confirm admin-user is listed
3. Go to IAM → Users → click dev-user → Groups tab → confirm Developers is listed
4. Take screenshots of each confirmation

---

### Phase 5 — Enable MFA for dev-user

**Step 14 — Open dev-user Security credentials**
1. Go to IAM → Users
2. Click on `dev-user`
3. Click the Security credentials tab

**Step 15 — Assign a virtual MFA device**
1. Under Multi-factor authentication click Assign MFA device
2. Device name: enter `dev-user-mfa`
3. Select Authenticator app
4. Click Next

**Step 16 — Scan QR code and activate**
1. Open Google Authenticator or Authy on your phone
2. Tap the + button and scan the QR code shown in AWS Console
3. Enter the first 6-digit code into MFA code 1
4. Wait 30 seconds for the code to refresh
5. Enter the second 6-digit code into MFA code 2
6. Click Add MFA

**Step 17 — Confirm MFA is active**
1. Back on the Security credentials tab
2. Confirm the MFA device shows status Active
3. Take a screenshot showing the active MFA device

---

### Phase 6 — Test Permissions

**Step 18 — Test dev-user permissions**
1. Open a private or incognito browser window
2. Go to `https://<your-account-id>.signin.aws.amazon.com/console`
3. Sign in as `dev-user` with the password you set
4. Enter the MFA code from your authenticator app
5. Navigate to EC2 and try clicking Launch Instance
6. Expected result: permission denied error
7. Navigate to S3 and view the bucket list
8. Expected result: can view buckets but cannot create or delete
9. Take a screenshot of the permission denied error

**Step 19 — Test admin-user permissions**
1. Open another private browser window
2. Sign in as `admin-user` with the password you set
3. Navigate to EC2 and click Launch Instance
4. Expected result: launch wizard opens fully — cancel without proceeding
5. Navigate to IAM → Users and try creating a new user
6. Expected result: create user form opens successfully
7. Take a screenshot showing full access working

---

## Challenges Encountered

- Finding the correct `ReadOnlyAccess` policy among hundreds of similar policies
- The correct policy is labelled AWS managed - job function not just AWS managed
- Understanding the difference between service-specific read-only policies and the global ReadOnlyAccess policy
- MFA setup requires two consecutive TOTP codes from two different 30-second windows
- Always open a private browser window when testing users to avoid inheriting your current session

---

## Key Concepts

- **IAM:** AWS service to securely manage access to AWS resources
- **Least Privilege:** Grant only the minimum permissions needed to do a job
- **MFA:** Adds a second layer of security beyond username and password
- **Managed Policies:** Pre-built reusable permission sets maintained by AWS
- **Groups:** Collections of users that inherit the same permissions

---

## Author

- **Name:** Jesse Kyemting
- **GitHub:** jessekyemting-byte
- **Date:** May 2026

---

## References

- [AWS IAM Documentation](https://docs.aws.amazon.com/iam/)
- [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS Managed Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html)
