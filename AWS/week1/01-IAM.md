# 🔐 AWS IAM — Identity and Access Management
## Week 1 | Day 1 | Complete Hands-On Guide

> **Why IAM First?** IAM is the security backbone of AWS. Before you touch any service — EC2, S3, EKS — everything goes through IAM. Understanding it first means you understand AWS properly.

---

## 📖 What is IAM?

IAM (Identity and Access Management) is the AWS service that controls:
- **WHO** can access your AWS account (Authentication)
- **WHAT** they can do (Authorization)

Think of it like this:
- Your AWS account = an office building
- IAM Users = employees with ID badges
- IAM Roles = temporary visitor passes
- IAM Policies = rulebook of what each person can do in which room

---

## 🧱 Core IAM Concepts

### 1. IAM Users
- Represent a **person or application** that interacts with AWS
- Has permanent **long-term credentials** (username/password or access keys)
- Example: `vivek-dev`, `jenkins-bot`, `github-actions-user`

### 2. IAM Groups
- A **collection of users** with the same permissions
- Assign policies to a group → all members inherit those permissions
- Example: `developers`, `devops-team`, `read-only-auditors`

### 3. IAM Roles
- Like a **temporary hat** that any entity (user, service, EC2, Lambda) can wear
- No permanent credentials — generates temporary tokens via STS (Security Token Service)
- Used when: EC2 needs to access S3, Lambda needs DynamoDB access, GitHub Actions deploys to AWS
- **Best practice:** Always prefer Roles over long-term access keys

### 4. IAM Policies
- JSON documents that define **Allow** or **Deny** permissions
- Attached to Users, Groups, or Roles
- Two types:
  - **AWS Managed Policies** — Pre-built by AWS (e.g., `AmazonS3FullAccess`)
  - **Customer Managed Policies** — Custom policies you write

### 5. Policy Structure (JSON)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ReadOnly",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }
  ]
}
```

**Breaking down the JSON:**
| Key | Meaning |
|-----|---------|
| `Version` | Always `"2012-10-17"` — this is standard |
| `Sid` | Optional statement ID (your label/comment) |
| `Effect` | `"Allow"` or `"Deny"` |
| `Action` | What API calls are permitted (e.g., `s3:GetObject`) |
| `Resource` | Which specific AWS resource (use ARN) |

### 6. ARN — Amazon Resource Name
Every AWS resource has a unique ARN. Format:
```
arn:aws:service:region:account-id:resource-type/resource-id
```
Examples:
```
arn:aws:s3:::my-bucket                          # S3 bucket (no region/account needed)
arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0
arn:aws:iam::123456789012:user/vivek-dev
```

---

## 🔑 IAM Authentication Methods

| Method | Used For | When to Use |
|--------|----------|-------------|
| Username + Password | AWS Console login | Human users logging into web UI |
| Access Key ID + Secret Key | AWS CLI / SDK / Terraform | Programmatic access |
| Temporary Credentials (STS) | Roles | EC2, Lambda, cross-account access |
| MFA (Multi-Factor Auth) | Extra security | Always enable for root and admin users |

---

## ⚠️ Root Account vs IAM User

| | Root Account | IAM User |
|---|---|---|
| Access | Full unrestricted access | Limited by policies |
| Best Practice | NEVER use for daily tasks | Create an admin IAM user |
| MFA | Must enable | Strongly recommended |
| Access Keys | Should NOT create | Create only when needed |

---

## 🛡️ IAM Security Best Practices

1. **Enable MFA on root account immediately**
2. **Never use root account for daily work**
3. **Follow Least Privilege Principle** — give only what's needed
4. **Rotate access keys regularly** (every 90 days)
5. **Never hardcode access keys** in code → use Roles or Secrets Manager
6. **Use groups** to manage permissions, not individual user policies
7. **Enable IAM Access Analyzer** to detect over-permissive policies

---

## 🛠️ How to Use These Labs (GUI vs CLI)

You can complete these labs in two ways:
1. **AWS Management Console (GUI):** This is the web interface (`https://console.aws.amazon.com`). Best for beginners to visualize what they are doing.
2. **AWS CLI (Command Line):** Best for DevOps engineers. 
   - **Where to run CLI commands?** 
     - **Option A (Local):** Install AWS CLI on your local terminal (Linux/Mac/Windows) and run `aws configure`.
     - **Option B (CloudShell):** Use **AWS CloudShell** (a browser-based terminal available directly in the AWS Console. It is pre-authenticated with your login! Just click the terminal icon `>_` at the top right of the AWS Console).

*In the labs below, we provide BOTH methods so you can learn visually first, and then see how it's done in the real DevOps world!*

---

## 💻 HANDS-ON PRACTICALS

---

### 🧪 Lab 1: Secure Your Root Account (5 minutes)

**Goal:** Enable MFA on root account

**Steps:**
1. Log into AWS Console → Top right → click your account name → **Security credentials**
2. Under **Multi-factor authentication (MFA)** → click **Assign MFA device**
3. Choose **Authenticator app** (use Google Authenticator or Authy on your phone)
4. Scan the QR code → enter 2 consecutive codes from the app → click **Add MFA**
5. ✅ Root account is now protected with MFA

**Verify:** Log out → log back in → you should be asked for MFA code

---

### 🧪 Lab 2: Create Your First IAM Admin User (10 minutes)

**Goal:** Stop using root account — create a dedicated admin IAM user

**Steps in AWS Console:**
1. Go to **IAM → Users → Create user**
2. Username: `vivek-admin` (use your name)
3. Check **Provide user access to the AWS Management Console**
4. Select **I want to create an IAM user**
5. Set a custom password → uncheck "must reset on next login" (for now)
6. Click **Next → Attach policies directly**
7. Search and select **AdministratorAccess**
8. Click **Next → Create user**
9. Download or note the console sign-in URL

**Using AWS CLI (alternative):**
```bash
# First install AWS CLI if not installed
# Configure with root credentials temporarily
aws configure

# Create IAM user
aws iam create-user --user-name vivek-admin

# Attach AdministratorAccess policy
aws iam attach-user-policy \
  --user-name vivek-admin \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

# Create console login profile (set password)
aws iam create-login-profile \
  --user-name vivek-admin \
  --password "MySecureP@ss123!" \
  --no-password-reset-required

# Verify
aws iam get-user --user-name vivek-admin
```

**Verify:** Log out of root → sign in using the new IAM user URL → you should have full admin access

---

### 🧪 Lab 3: Create IAM Groups and Add Users (10 minutes)

**Goal:** Organize users into groups with specific permissions

**Scenario:** You have a team:
- `vivek-dev` → developer (needs EC2 read + S3 full access)
- `vivek-ops` → devops engineer (needs EC2 full + EKS full + S3 full)

**🔹 Method 1: Using AWS Console (GUI)**
1. Go to **IAM → User groups → Create group**.
2. Name: `developers`.
3. Under **Attach permissions policies**, search for and check `AmazonEC2ReadOnlyAccess` and `AmazonS3FullAccess`. Click **Create group**.
4. Repeat to create `devops-engineers` group and attach `AmazonEC2FullAccess` and `AmazonS3FullAccess`.
5. Go to **IAM → Users → Create user**.
6. Username: `vivek-dev`. Click **Next**.
7. Select **Add user to group**, check `developers`, and click **Next → Create user**.
8. Repeat to create `vivek-ops` and add to the `devops-engineers` group.

**🔹 Method 2: Using AWS CLI**
```bash
# Step 1: Create Groups
aws iam create-group --group-name developers
aws iam create-group --group-name devops-engineers

# Step 2: Attach Policies to Groups
aws iam attach-group-policy --group-name developers --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess
aws iam attach-group-policy --group-name developers --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
aws iam attach-group-policy --group-name devops-engineers --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess
aws iam attach-group-policy --group-name devops-engineers --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess

# Step 3: Create Users and Add to Groups
aws iam create-user --user-name vivek-dev
aws iam create-user --user-name vivek-ops
aws iam add-user-to-group --user-name vivek-dev --group-name developers
aws iam add-user-to-group --user-name vivek-ops --group-name devops-engineers

# Verify group memberships
aws iam get-group --group-name developers
aws iam get-group --group-name devops-engineers
```

---

### 🧪 Lab 4: Create a Custom IAM Policy (15 minutes)

**Goal:** Write your own policy — allow listing and reading S3 objects only from a specific bucket

**🔹 Method 1: Using AWS Console (GUI)**
1. Go to **IAM → Policies → Create policy**.
2. Click the **JSON** tab and paste this code:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowListBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-mern-app-bucket"
    },
    {
      "Sid": "AllowReadObjects",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectVersion"],
      "Resource": "arn:aws:s3:::my-mern-app-bucket/*"
    }
  ]
}
```
3. Click **Next**, name the policy `S3ReadSpecificBucket`, and click **Create policy**.
4. Go to **IAM → Users → vivek-dev → Add permissions → Add permissions**.
5. Select **Attach policies directly**, search for `S3ReadSpecificBucket`, select it, and click **Next → Add permissions**.

**🔹 Method 2: Using AWS CLI**
```bash
# Step 1: Create policy JSON file
cat > s3-read-specific-bucket-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-mern-app-bucket"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectVersion"],
      "Resource": "arn:aws:s3:::my-mern-app-bucket/*"
    }
  ]
}
EOF

# Step 2: Create the policy in AWS
aws iam create-policy \
  --policy-name S3ReadSpecificBucket \
  --policy-document file://s3-read-specific-bucket-policy.json

# Step 3: Attach to user (replace YOUR_ACCOUNT_ID)
aws iam attach-user-policy \
  --user-name vivek-dev \
  --policy-arn arn:aws:iam::YOUR_ACCOUNT_ID:policy/S3ReadSpecificBucket
```

---

### 🧪 Lab 5: Create an IAM Role for EC2 (15 minutes)

**Goal:** Allow an EC2 instance to access S3 without hardcoding access keys

**Concept:** EC2 instance assumes a role → gets temporary credentials automatically → can access S3

**🔹 Method 1: Using AWS Console (GUI)**
1. Go to **IAM → Roles → Create role**.
2. **Trusted entity type:** Select **AWS service**.
3. **Use case:** Select **EC2**. Click **Next**.
4. **Add permissions:** Search for and select `AmazonS3ReadOnlyAccess`. Click **Next**.
5. **Role name:** Enter `EC2-S3-Access-Role`.
6. Click **Create role**. *(Note: The console automatically creates the Instance Profile for you!)*

**🔹 Method 2: Using AWS CLI**
```bash
# Step 1: Create a Trust Policy (who can assume this role)
cat > ec2-trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{"Effect": "Allow", "Principal": {"Service": "ec2.amazonaws.com"}, "Action": "sts:AssumeRole"}]
}
EOF

# Step 2: Create the Role
aws iam create-role --role-name EC2-S3-Access-Role --assume-role-policy-document file://ec2-trust-policy.json

# Step 3: Attach S3 policy to the role
aws iam attach-role-policy --role-name EC2-S3-Access-Role --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Step 4: Create Instance Profile (CLI requires this extra step to attach roles to EC2)
aws iam create-instance-profile --instance-profile-name EC2-S3-Access-Profile
aws iam add-role-to-instance-profile --instance-profile-name EC2-S3-Access-Profile --role-name EC2-S3-Access-Role
```

> **In EC2 Lab (next file):** You'll attach this role to an EC2 instance and test S3 access from inside the instance.

---

### 🧪 Lab 6: Create Access Keys for CLI Access (10 minutes)

**Goal:** Generate access keys for `vivek-admin` to use AWS CLI

**Step 1: Create access key**
```bash
aws iam create-access-key --user-name vivek-admin
# Output gives you AccessKeyId and SecretAccessKey
# SAVE THESE — you won't see SecretAccessKey again!
```

**Step 2: Configure AWS CLI with the new key**
```bash
aws configure --profile vivek-admin
# AWS Access Key ID: paste here
# AWS Secret Access Key: paste here
# Default region name: us-east-1 (or your preferred region)
# Default output format: json

# Test it
aws sts get-caller-identity --profile vivek-admin
# Output should show your account ID and user ARN
```

**Step 3: Use named profile**
```bash
# Use specific profile for commands
aws s3 ls --profile vivek-admin

# Set as default for session
export AWS_PROFILE=vivek-admin
aws s3 ls  # now uses vivek-admin profile
```

---

### 🧪 Lab 7: IAM Password Policy (5 minutes)

**Goal:** Enforce strong passwords for all IAM users in your account

```bash
aws iam update-account-password-policy \
  --minimum-password-length 12 \
  --require-symbols \
  --require-numbers \
  --require-uppercase-characters \
  --require-lowercase-characters \
  --allow-users-to-change-password \
  --max-password-age 90 \
  --password-reuse-prevention 5

# Verify
aws iam get-account-password-policy
```

---

### 🧪 Lab 8: IAM Role for GitHub Actions (Real DevOps Scenario)

**Goal:** Allow GitHub Actions to deploy to AWS without storing access keys in GitHub secrets

**Concept:** GitHub Actions uses OIDC (OpenID Connect) to assume an IAM Role temporarily

**Step 1: Create OIDC Identity Provider in AWS**
```bash
# Get GitHub's OIDC thumbprint
THUMBPRINT=$(curl -s https://token.actions.githubusercontent.com/.well-known/openid-configuration \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['jwks_uri'])")

# Create OIDC provider
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1
```

**Step 2: Create Trust Policy for GitHub Actions**
```bash
# Replace YOUR_GITHUB_USERNAME and YOUR_REPO with your values
cat > github-actions-trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::YOUR_ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:YOUR_GITHUB_USERNAME/YOUR_REPO:*"
        }
      }
    }
  ]
}
EOF

aws iam create-role \
  --role-name GitHubActionsRole \
  --assume-role-policy-document file://github-actions-trust-policy.json

# Attach ECR and EKS deploy permissions
aws iam attach-role-policy \
  --role-name GitHubActionsRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryFullAccess
```

**Step 3: GitHub Actions workflow using the role**
```yaml
# .github/workflows/deploy.yml
name: Deploy to AWS
on:
  push:
    branches: [main]

permissions:
  id-token: write   # Required for OIDC
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::YOUR_ACCOUNT_ID:role/GitHubActionsRole
          aws-region: us-east-1

      - name: Verify AWS identity
        run: aws sts get-caller-identity

      - name: Login to Amazon ECR
        run: |
          aws ecr get-login-password --region us-east-1 | \
          docker login --username AWS --password-stdin YOUR_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com
```

> **No access keys in GitHub!** OIDC tokens expire after 1 hour automatically.

---

## 🧹 Cleanup (Avoid Charges)

```bash
# Delete access keys
aws iam delete-access-key --user-name vivek-dev --access-key-id YOUR_KEY_ID

# Detach policies before deleting user
aws iam detach-user-policy --user-name vivek-dev \
  --policy-arn arn:aws:iam::YOUR_ACCOUNT_ID:policy/S3ReadSpecificBucket

# Remove user from group
aws iam remove-user-from-group --user-name vivek-dev --group-name developers

# Delete user
aws iam delete-user --user-name vivek-dev

# Delete custom policy
aws iam delete-policy --policy-arn arn:aws:iam::YOUR_ACCOUNT_ID:policy/S3ReadSpecificBucket

# Delete role (detach policies first)
aws iam detach-role-policy --role-name EC2-S3-Access-Role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam remove-role-from-instance-profile \
  --instance-profile-name EC2-S3-Access-Profile \
  --role-name EC2-S3-Access-Role
aws iam delete-instance-profile --instance-profile-name EC2-S3-Access-Profile
aws iam delete-role --role-name EC2-S3-Access-Role
```

---

## 📝 IAM Summary Cheat Sheet

```
IAM User     → Person/App with permanent credentials
IAM Group    → Collection of users sharing permissions
IAM Role     → Temporary identity assumed by services/users
IAM Policy   → JSON document defining Allow/Deny permissions

Key Rule: Always Least Privilege
Key Rule: Never use root for daily tasks
Key Rule: Use Roles (not access keys) for EC2/Lambda/EKS
Key Rule: Enable MFA on root + admin users
```

---

## ✅ Self-Check Questions

1. What is the difference between an IAM User and an IAM Role?
2. Why should you never use the root account for daily tasks?
3. What is the Least Privilege Principle?
4. How does an EC2 instance access S3 without hardcoded credentials?
5. What is the difference between `Allow` and `Deny` in a policy, and which takes precedence?
6. What is an ARN and can you construct one for an S3 bucket?
7. How does GitHub Actions authenticate to AWS without storing access keys?

---

## 🔗 Next Steps

- **Next File:** `02-EC2.md` — Launch a virtual machine and SSH into it
- In EC2 lab, you'll **attach the IAM role you created here** to your EC2 instance

---

*Week 1 | Day 1 | IAM Complete ✅*
