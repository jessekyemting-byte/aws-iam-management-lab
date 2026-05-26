# IAM Users

## Users Created

| Username | Console Access | Group | MFA Enabled |
|-------------|----------------|-----------------|-------------|
| `dev-user` | Yes | Developers | Yes |
| `admin-user` | Yes | Administrators | No |

---

## Step 1 — Navigate to IAM Console
1. Sign in to AWS Management Console
2. Search for IAM in the top search bar
3. Click IAM under Services

**Why:** IAM is the central location for managing all
identities and access policies in your AWS account.

---

## Step 2 — Create dev-user
1. Click Users in the left navigation pane
2. Click Create user
3. User name: enter `dev-user`
4. Check "Provide user access to the AWS Management Console"
5. Select "I want to create an IAM user"
6. Choose Custom password and set a strong password
7. Click Next
8. Skip permissions for now and click Next
9. Click Create user
10. Download or copy credentials immediately — shown only once

**Why:** Creating a separate user for each person ensures
individual accountability and audit trails in CloudTrail.
Skipping permissions here demonstrates that users can exist
without access — permissions are granted through groups.

---

## Step 3 — Create admin-user
1. Click Create user again
2. User name: enter `admin-user`
3. Enable AWS Management Console access
4. Set a custom password
5. Click Next, skip permissions, click Next
6. Click Create user
7. Save credentials immediately

**Why:** A dedicated admin user instead of using root follows
AWS best practices. The root account should only be used for
initial setup and billing tasks.

---

## Step 4 — Verify Users Were Created
1. Return to IAM → Users
2. Confirm both dev-user and admin-user appear in the list
3. Click each user to confirm their ARN was assigned

**Why:** The ARN uniquely identifies each IAM entity and is
used in policies and audit logs.

---

## Step 5 — Enable MFA for dev-user
1. Click on dev-user
2. Click the Security credentials tab
3. Under Multi-factor authentication click Assign MFA device
4. Device name: enter `dev-user-mfa`
5. Select Authenticator app
6. Click Next

**Why:** MFA adds a second layer of security. Even if the
password is stolen, an attacker cannot log in without the
physical device generating the TOTP code.

---

## Step 6 — Scan QR Code and Activate MFA
1. Open Google Authenticator on your phone
2. Tap the + button and scan the QR code shown in AWS
3. Enter the first 6-digit code into MFA code 1
4. Wait 30 seconds for the code to refresh
5. Enter the second code into MFA code 2
6. Click Add MFA

**Why:** AWS requires two consecutive codes to confirm the
device is correctly time-synced. A single code could be
replayed — two consecutive codes cannot.

---

## Step 7 — Confirm MFA is Active
1. On the Security credentials tab confirm status shows Active
2. Take a screenshot as evidence

**Why:** Always verify MFA is active before logging out.
A failed setup might show the device as not assigned.

---

## Testing dev-user Permissions
1. Open a private browser window
2. Sign in as dev-user with password and MFA code
3. Navigate to EC2 → try clicking Launch Instance
4. Expected: permission denied error
5. Navigate to S3 → view bucket list
6. Expected: can view but cannot create or delete

---

## Testing admin-user Permissions
1. Open another private browser window
2. Sign in as admin-user with password
3. Navigate to EC2 → try clicking Launch Instance
4. Expected: launch wizard opens fully — cancel immediately
5. Navigate to IAM → Users → try creating a user
6. Expected: create user form opens successfully

---

## Challenges Encountered

| Challenge | Resolution |
|-----------|------------|
| MFA code rejected | Waited for full 30-second refresh before entering second code |
| Console sign-in URL not found | Located under IAM Dashboard AWS Account section |
| Credentials not saved | Reset password from root account |
