# IAM Groups

## Groups Created

| Group Name | Policy Attached | Permission Level | Users Assigned |
|-----------------|--------------------------|---------------------|-----------------|
| `Developers` | `ReadOnlyAccess` | View only | `dev-user` |
| `Administrators` | `AdministratorAccess` | Full access | `admin-user` |

---

## What is an IAM Group?
An IAM Group is a collection of IAM users. Groups let you
assign permissions to multiple users at once by attaching
policies to the group instead of each individual user.

---

## Step 1 — Navigate to User Groups
1. In the IAM Console click User Groups in the left nav
2. Click Create group at the top right

**Why:** Using groups follows role-based access control.
Change one group policy and all members are updated instantly.

---

## Step 2 — Create the Developers Group
1. Group name: enter `Developers`
2. Scroll to Attach permissions policies
3. In the search box type `ReadOnlyAccess`
4. Find the policy named exactly ReadOnlyAccess
   - Type: AWS managed - job function
   - Description: Provides read-only access to AWS services and resources
5. Check the box next to it
6. Click Create group

**Why:** ReadOnlyAccess allows Get, List, and Describe actions
across all AWS services. Developers can inspect infrastructure
without accidentally modifying or deleting anything.

---

## Step 3 — Create the Administrators Group
1. Click Create group again
2. Group name: enter `Administrators`
3. In the search box type `AdministratorAccess`
4. Check the box next to AdministratorAccess
   - Type: AWS managed - job function
   - Description: Provides full access to AWS services and resources
5. Click Create group

**Why:** AdministratorAccess grants full control over all AWS
services. Placing it on a group makes it easy to audit who
has admin privileges by viewing group members.

---

## Step 4 — Verify Both Groups Were Created
1. Return to IAM → User Groups
2. Confirm both Developers and Administrators are listed
3. Click each group and verify the correct policy is attached
   under the Permissions tab

**Why:** Always verify after creation. A typo in the group
name or wrong policy would cause access issues later.

---

## Step 5 — Add dev-user to Developers
1. Click on Developers group
2. Click the Users tab
3. Click Add users
4. Check the box next to dev-user
5. Click Add users

**Why:** dev-user now inherits ReadOnlyAccess through group
membership — no policy is attached directly to the user.

---

## Step 6 — Add admin-user to Administrators
1. Click on Administrators group
2. Click the Users tab
3. Click Add users
4. Check the box next to admin-user
5. Click Add users

**Why:** admin-user inherits AdministratorAccess through the
group. Removing admin access later is as simple as removing
the user from the group.

---

## Step 7 — Verify Group Memberships
1. Developers group → Users tab → confirm dev-user is listed
2. Administrators group → Users tab → confirm admin-user is listed
3. IAM → Users → dev-user → Groups tab → confirm Developers
4. IAM → Users → admin-user → Groups tab → confirm Administrators

**Why:** Cross-checking from both directions confirms the
relationship was established correctly.

---

## Policy Comparison

| | ReadOnlyAccess | AdministratorAccess |
|---|---|---|
| View resources | Yes | Yes |
| Create resources | No | Yes |
| Delete resources | No | Yes |
| Manage IAM users | No | Yes |
| Billing access | No | Yes |

---

## Challenges Encountered

| Challenge | Resolution |
|-----------|------------|
| Could not find ReadOnlyAccess | It is labelled AWS managed - job function not just AWS managed |
| Confused service-specific vs global policy | ReadOnlyAccess covers all services — individual ones like AmazonS3ReadOnlyAccess cover only one service |
