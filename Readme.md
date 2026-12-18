# CloudGuard Advisor API: AWS setup

This guide takes you through building the AWS side of CloudGuard, one click at a time. You don't need to have seen
the code. Follow the steps in order, because each one uses something from the step before.

**What you are building.** A user signs in through **Cognito** and the web app calls **API Gateway**. API Gateway checks who
they are and passes the request to one of 23 **Lambda** functions. The function reads and writes one **DynamoDB** table.
**CloudWatch** keeps the logs and raises alarms.

> 📸 **Screenshot S-00: architecture overview** (optional diagram of Cognito → API Gateway → Lambda → DynamoDB, with CloudWatch)
> Save as `images/00-architecture-overview.png`, then replace this line with `![Architecture overview](images/00-architecture-overview.png)`

| Step | What you build | Where |
|---|---|---|
| [0](#0-before-you-start) | Access, tools, a values sheet and the code zip | Your computer |
| [1](#1-dynamodb-table-run-the-migration) | DynamoDB table | IAM console, then GitHub Actions |
| [2](#2-cognito) | Sign-in: user pool, app client, 4 groups, user accounts | Cognito console |
| [3](#3-iam-role-for-the-functions) | Permissions for the functions | IAM console |
| [4](#4-lambda-functions) | 6 shared settings, then 23 functions | Systems Manager and Lambda consoles |
| [5](#5-api-gateway-http-api) | The public API: 23 routes | API Gateway console |
| [6](#6-monitoring) | Alarms and email alerts | SNS and CloudWatch consoles |
| [7](#7-check-the-setup) | Full check, your user account, sample data | Your computer and Cognito console |
| [8](#8-deployment-pipeline) | Code deployment pipeline (later) | GitHub Actions |

Build all of `dev` first. When `dev` passes step 7, do the whole guide again for `prod`.

**By hand first, then a pipeline.** You build each part yourself in the console because that's how you learn what it does, and
it only happens once per stage. Releasing new code happens every week, so after the first setup a pipeline does it (step 8).
[Why a pipeline](#why-a-pipeline) explains why.

### How to read this guide

- **Bold** is something you click or a field on the screen. `This style` is something you type exactly.
- `<like-this>` is a placeholder. Replace all of it, **including the `<` and `>`**. If `<stage>` is `dev`, then
  `CloudGuardAdvisor-<stage>` becomes `CloudGuardAdvisor-dev`.
- Names are **exact**. The code looks for them, so a capital letter or a hyphen in the wrong place breaks it. Copy and paste.
- AWS changes its screens from time to time. If a label is slightly different, look for the same setting nearby. If you
  can't find a setting this guide names, stop and ask. Leave any setting the guide doesn't mention at its default.
- If a result doesn't match **You should see**, fix it before you carry on.

---

## 0. Before you start

### 0.1 Get access

Ask your team lead for:

- [ ] a sign-in to the AWS account that can manage IAM, Cognito, Lambda, API Gateway, Systems Manager, CloudWatch, SNS and DynamoDB
- [ ] access to the GitHub repository `Cupetence/cloud-guard-advisor`, including its **Settings** tab
- [ ] permission to push branches to that repository: in step 1 you write a pipeline
- [ ] the architecture the functions use: normally `x86_64`. You build the code zip yourself in 0.5.

### 0.2 Start a values sheet

Copy this table into a shared document, one copy for each stage. Fill it in as you go; later steps ask for these values.

| Value | Example | Yours | Where it comes from |
|---|---|---|---|
| `<stage>` | `dev` | | `dev` or `prod` |
| `<region>` | `us-east-1` | `us-east-1` | Team lead. `us-east-1` (N. Virginia) unless told otherwise |
| `<account>` | `447862603891` | `447862603891` | Console, top right: the 12-digit account ID, without hyphens |
| `<frontend-url>` | `https://app.example.com` | | Team lead. No `/` at the end. If the `dev` site doesn't exist yet, use `http://localhost:3000` |
| `<alert-email>` | `oncall@example.com` | | Team lead |
| `<user-pool-id>` | `us-east-1_AbCdEfGhI` | | Step 2.1 |
| `<client-id>` | `1h57kf5cpq17m0eml12EXAMPLE` | | Step 2.1 |
| `<cognito-domain>` | `us-east-1abcdefghi.auth.us-east-1.amazoncognito.com` | | Step 2.8. Without `https://` |
| `<api-id>` | `a1b2c3d4e5` | | Step 5.1 |

None of these are passwords. Never put a password or an AWS access key in this sheet.

> 📸 **Screenshot S-0.2: your completed values sheet** (blur anything sensitive)
> Save as `images/0-2-values-sheet.png`, then replace this line with `![Values sheet](images/0-2-values-sheet.png)`

### 0.3 Set the region

1. Sign in to the [AWS console](https://console.aws.amazon.com/).
2. At the top right, open the region menu and choose **US East (N. Virginia) us-east-1**.
3. Check it **every time you open a new service**. Something built in the wrong region looks as if it has disappeared.
   IAM is the exception: it shows **Global**.

> 📸 **Screenshot S-0.3: the region menu with us-east-1 selected**
> Save as `images/0-3-region-selector.png`, then replace this line with `![Region selector](images/0-3-region-selector.png)`

### 0.4 Set up your computer

You need this to build the code zip and run the check scripts. Use a Mac or Linux terminal.

> **On Windows**, use WSL, which runs Linux inside Windows. Follow [Set up WSL on Windows](windows-wsl-setup.md) first. It
> installs everything in step 1 below and brings you back to step 2. From then on, type every command in this guide into the
> **Ubuntu** window, not PowerShell or Command Prompt.

1. Install **Git**, **Python 3.12** and the **AWS CLI version 2**. On Windows, the WSL page did this. Also install the
   **Postman** desktop app (on Windows, the normal Windows version); you use it in 5.7 to call the API as a signed-in user.
2. Download the code and install what it needs:

   ```bash
   git clone https://github.com/Cupetence/cloud-guard-advisor.git
   cd cloud-guard-advisor
   python3.12 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

   > 📸 **Screenshot S-0.4a: terminal after the clone and `pip install` finish**
   > Save as `images/0-4a-clone-and-install.png`, then replace this line with `![Clone and install](images/0-4a-clone-and-install.png)`

3. Sign in to the AWS CLI the way your team does it. Ask your team lead; don't create access keys for yourself.
4. Check that it works:

   ```bash
   aws sts get-caller-identity
   ```

   **You should see** your account number next to `"Account"`. It must be `447862603891`.

   If it shows a different account, your terminal is signed in to another account you use. Ask your team lead which
   *profile* is CloudGuard's, run `export AWS_PROFILE=<profile>`, and check again. Do this in every new terminal, or every
   command in this guide reports `not found`.

   > 📸 **Screenshot S-0.4b: output of `aws sts get-caller-identity`** (account 447862603891 visible)
   > Save as `images/0-4b-sts-identity.png`, then replace this line with `![STS identity](images/0-4b-sts-identity.png)`

Whenever you open a new terminal, run `cd cloud-guard-advisor` and `source .venv/bin/activate` again before any
command in this guide.

### 0.5 Build the code zip

Every function runs the same zip, which holds the code *and* every Python package it needs. Lambda runs on Linux, and some
packages contain parts built for one kind of computer. So you ask `pip` for the Linux version, whatever computer you are on.

1. Check that you have `zip`:

   ```bash
   zip -v | head -1
   ```

   If it says `command not found` on WSL or Linux, run `sudo apt install zip`. Macs already have it.

2. In the `cloud-guard-advisor` folder, with `.venv` active, run:

   ```bash
   rm -rf build cloudguard-api.zip && mkdir build
   pip install -r requirements.txt -t build --platform manylinux2014_x86_64 \
     --implementation cp --python-version 3.12 --only-binary=:all:
   cp -r app build/
   (cd build && zip -qr ../cloudguard-api.zip . -x '*__pycache__*')
   ```

   If your functions use `arm64`, write `manylinux2014_aarch64` instead of `manylinux2014_x86_64`.

   | Part | Why |
   |---|---|
   | `-t build` | Put the packages in the `build` folder, not in `.venv` |
   | `--platform`, `--implementation`, `--python-version` | Get the versions for Linux and Python 3.12, which is what Lambda runs |
   | `--only-binary=:all:` | Only take ready-built packages, never build one on your computer |
   | `cp -r app build/` | Add the code next to the packages |
   | `cd build && zip` | Zip the **contents** of `build`. If you zip the folder itself, Lambda can't find `app`. |
   | `-x '*__pycache__*'` | Leave out Python's cache files |

3. Check it:

   ```bash
   ls -lh cloudguard-api.zip
   unzip -l cloudguard-api.zip | grep -E ' app/lambda_handler.py|linux-gnu.so' | head -3
   ```

   **You should see** a zip of about 26 MB. Then `app/lambda_handler.py`, with nothing in front of `app/`, and at least
   one file ending in `x86_64-linux-gnu.so` (or `aarch64-linux-gnu.so` for `arm64`).

   > 📸 **Screenshot S-0.5: output of the zip check** (zip size and `app/lambda_handler.py` line)
   > Save as `images/0-5-zip-check.png`, then replace this line with `![Zip check](images/0-5-zip-check.png)`

| If you see | Do this |
|---|---|
| `Could not find a version that satisfies the requirement` | Check the `--platform` spelling, and that you typed `--only-binary=:all:` |
| `build/app/lambda_handler.py` in the check | You zipped the folder, not its contents. Run step 2 again, including `cd build`. |
| A `.so` file ending in `darwin.so`, or a `.pyd` file | `pip` ignored `--platform`, or on Windows you ran it outside Ubuntu. Run step 2 again in Ubuntu, exactly as written. |
| `zip: command not found` on Windows | You're in PowerShell, not Ubuntu. Open **Ubuntu** from the Start menu. |

**On Windows**, the zip is inside Ubuntu, but you upload it from a Windows browser in 4.1. To find it, run
`explorer.exe .` in the `cloud-guard-advisor` folder. File Explorer opens there, and the browser's upload window can find it
under **Linux** → **Ubuntu-24.04** → **home** → your Ubuntu user name → `cloud-guard-advisor`. Don't zip anything from File Explorer or
PowerShell: a zip made there can store paths in a form Lambda can't read.

Git ignores `build` and the zip, so you won't commit them by mistake. **Build it again** whenever you get new code with
`git pull`, before you upload it anywhere.

---

## 1. DynamoDB table: run the migration

**Don't create the table in the console.** A *migration* is a script that creates the table with the right settings and
remembers what it has done. It runs in a GitHub Actions pipeline, which **you write yourselves** in the
[pipeline tutorial](pipeline-tutorial.md). First you give GitHub permission to reach AWS (1.1 to 1.4).

### 1.1 Let GitHub sign in to AWS

Do this **once per AWS account**. If `dev` and `prod` share an account, skip it the second time.

1. Open the **IAM** console.
2. In the left menu, choose **Identity providers**. If `token.actions.githubusercontent.com` is already listed, go to 1.2.
3. Choose **Add provider**.
4. For **Configure provider**, choose **OpenID Connect**.
5. For **Provider URL**, enter `https://token.actions.githubusercontent.com`
6. For **Audience**, enter `sts.amazonaws.com`
7. Choose **Add provider**.

**You should see** `token.actions.githubusercontent.com` in the list of providers.

> 📸 **Screenshot S-1.1a: the Add provider form filled in (step 3 to 6)**
> Save as `images/1-1a-add-oidc-provider.png`, then replace this line with `![Add OIDC provider](images/1-1a-add-oidc-provider.png)`

> 📸 **Screenshot S-1.1b: the identity providers list showing `token.actions.githubusercontent.com`**
> Save as `images/1-1b-provider-listed.png`, then replace this line with `![Provider listed](images/1-1b-provider-listed.png)`

### 1.2 Create the migration policy

A *policy* is a list of allowed actions.

1. In the IAM left menu, choose **Policies**, then **Create policy**.
2. In **Policy editor**, choose **JSON**.
3. Delete everything in the box and paste this. Replace `<stage>` on **both** `Resource` lines (the region and account are already filled in):

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "Migrations",
         "Effect": "Allow",
         "Action": ["dynamodb:CreateTable", "dynamodb:DescribeTable", "dynamodb:UpdateTable",
                    "dynamodb:UpdateContinuousBackups", "dynamodb:DescribeContinuousBackups",
                    "dynamodb:TagResource", "dynamodb:Query", "dynamodb:PutItem"],
         "Resource": ["arn:aws:dynamodb:us-east-1:447862603891:table/CloudGuardAdvisor-<stage>",
                      "arn:aws:dynamodb:us-east-1:447862603891:table/CloudGuardAdvisor-<stage>/index/*"]
       }
     ]
   }
   ```

   > 📸 **Screenshot S-1.2a: the policy editor with the JSON pasted in**
   > Save as `images/1-2a-migration-policy-json.png`, then replace this line with `![Migration policy JSON](images/1-2a-migration-policy-json.png)`

4. Choose **Next**.
5. For **Policy name**, enter `cloudguard-migrate-<stage>`
6. Choose **Create policy**.

> 📸 **Screenshot S-1.2b: the policy `cloudguard-migrate-<stage>` in the policies list**
> Save as `images/1-2b-migration-policy-created.png`, then replace this line with `![Migration policy created](images/1-2b-migration-policy-created.png)`

### 1.3 Create the migration role

A *role* is an identity that GitHub can use for a short time. The *trust policy* says who may use it.

1. In the IAM left menu, choose **Roles**, then **Create role**.
2. Choose **Custom trust policy**.
3. Delete everything in the box and paste this. The account ID is already filled in, so you don't need to change anything:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": {"Federated": "arn:aws:iam::447862603891:oidc-provider/token.actions.githubusercontent.com"},
         "Action": "sts:AssumeRoleWithWebIdentity",
         "Condition": {
           "StringEquals": {
             "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
             "token.actions.githubusercontent.com:sub": "repo:Cupetence@366271293/cloud-guard-advisor@1487805622:ref:refs/heads/main"
           }
         }
       }
     ]
   }
   ```

   > Leave the `sub` line exactly as it is, including the numbers, which are GitHub's permanent IDs for this repository. It
   > means that only this repository's `main` branch can use the role. Never replace it with `*`.

   > 📸 **Screenshot S-1.3a: the custom trust policy box with the JSON pasted in**
   > Save as `images/1-3a-trust-policy.png`, then replace this line with `![Trust policy](images/1-3a-trust-policy.png)`

4. Choose **Next**.
5. On the permissions page, search for `cloudguard-migrate-<stage>` and tick it. Choose **Next**.
6. For **Role name**, enter `cloudguard-migrate-<stage>-role`
7. Choose **Create role**.
8. Open the new role and copy its **ARN**. It looks like `arn:aws:iam::123456789012:role/cloudguard-migrate-dev-role`.

> 📸 **Screenshot S-1.3b: the new role's summary page showing the ARN**
> Save as `images/1-3b-migration-role-arn.png`, then replace this line with `![Migration role ARN](images/1-3b-migration-role-arn.png)`

### 1.4 Tell GitHub about the role

1. On GitHub, open the repository and choose **Settings**.
2. In the left menu, under **Security**, choose **Secrets and variables**, then **Actions**.
3. Choose the **Variables** tab (not **Secrets**).
4. Choose **New repository variable**.
5. For **Name**, enter `AWS_MIGRATE_ROLE_DEV` for `dev`, or `AWS_MIGRATE_ROLE_PROD` for `prod`.
6. For **Value**, paste the role ARN from 1.3. Choose **Add variable**.
7. Only if your region isn't `us-east-1`: add another variable named `AWS_REGION` with your region.

> 📸 **Screenshot S-1.4: the GitHub Actions **Variables** tab showing the new variable**
> Save as `images/1-4-github-variable.png`, then replace this line with `![GitHub variable](images/1-4-github-variable.png)`

### 1.5 Run the migration

**For `dev`, the first time:** the pipeline doesn't exist yet. Do the [pipeline tutorial](pipeline-tutorial.md) now. Lesson 5
creates the `dev` table. Then come back to 1.6. You can do lessons 1 to 3 before 1.1 to 1.4, because they don't use AWS.

**For `prod`, or to run it again** once the pipeline is finished:

1. On GitHub, choose the **Actions** tab.
2. In the left menu, choose **Database migrations** (**Migrate and deploy** once you've done part 2 of the tutorial).
3. Choose **Run workflow**. Leave the branch on `main`.
4. For `dev`, leave **Also migrate prod** (later, **Also release to prod**) unticked. For `prod`, agree it with your team lead
   first, then tick it. GitHub won't ask anyone else to approve. If you've done part 2, the first `prod` run ends with a red
   `deploy_prod` job, because the functions don't exist yet. That's expected; check that the `prod` job is green.
5. Choose the green **Run workflow** button. Refresh the page after a few seconds and open the new run.
6. Wait for the `test` job and then the `dev` job to go green (and `prod`, if you ticked it). It takes a few minutes.
7. Open the job for your stage and expand **Apply pending migrations**.

**You should see** `CloudGuardAdvisor-<stage>: applied 0001_create_table`, or `up to date` if it had already run.

> 📸 **Screenshot S-1.5a: the **Run workflow** dialog**
> Save as `images/1-5a-run-workflow.png`, then replace this line with `![Run workflow](images/1-5a-run-workflow.png)`

> 📸 **Screenshot S-1.5b: the finished run with green jobs, and the expanded **Apply pending migrations** output**
> Save as `images/1-5b-migration-output.png`, then replace this line with `![Migration output](images/1-5b-migration-output.png)`

| If you see | Do this |
|---|---|
| `Credentials could not be loaded` | Check the variable name in 1.4. It must be under **Variables**, not **Secrets**. Check that the job has `id-token: write`. |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Compare the role's **Trust relationships** tab with 1.3: the account ID and the `sub` line. Check that the provider from 1.1 exists. |
| `AccessDeniedException` for a `dynamodb:` action | Check the region, account and stage in the policy from 1.2, and that it is attached to the role. |
| `exists but doesn't match migration` | Someone created the table by hand. Don't delete it. Ask the developers. |
| The `test` job is red | It isn't an AWS problem. Tell the developers. |

### 1.6 Look at the table

1. Open the **DynamoDB** console and choose **Tables**.
2. Open `CloudGuardAdvisor-<stage>`.

**You should see** status **Active** and these settings. Only look: schema changes always go through a new migration.

| Setting | Value |
|---|---|
| Partition key / sort key | `PK` (String) / `SK` (String) |
| Indexes | `GSI1`, `GSI2`, `GSI3` |
| Capacity mode | On-demand |
| Point-in-time recovery | On |
| Deletion protection | On |

> 📸 **Screenshot S-1.6a: the table overview showing status **Active**, keys and capacity mode**
> Save as `images/1-6a-table-overview.png`, then replace this line with `![Table overview](images/1-6a-table-overview.png)`

> 📸 **Screenshot S-1.6b: the **Indexes** tab (GSI1, GSI2, GSI3) and the backups / deletion protection settings**
> Save as `images/1-6b-table-indexes-backups.png`, then replace this line with `![Table indexes and backups](images/1-6b-table-indexes-backups.png)`

From now on, a new migration merged to `main` is applied to `dev` automatically. `prod` always needs a manual run.

**Step 1 checklist**

- [ ] The workflow run is green
- [ ] The table is **Active** in the right region

---

## 2. Cognito

Cognito stores the users and checks their passwords. A *user pool* is the list of users. An *app client* is the web app's
entry point to it.

### 2.1 Create the user pool and app client

1. Open the **Amazon Cognito** console and check the region.
2. Choose **User pools**, then **Create user pool**.
3. Under **Define your application**, choose **Single-page application (SPA)**. This matters: the other web type creates a
   client secret, which a browser app can't keep safe, and you can't remove it later.
4. For **Name your application**, enter `cloudguard-web-<stage>`
5. For **Options for sign-in identifiers**, tick **Email** only. You can't change this later.
6. If there is an **Enable self-registration** option, untick it. If not, you turn it off in 2.3.
7. For **Required attributes for sign-up**, choose `email`.
8. For the **return URL**, enter `<frontend-url>`.

   > 📸 **Screenshot S-2.1a: the Create user pool form filled in (steps 3 to 8)**
   > Save as `images/2-1a-create-user-pool.png`, then replace this line with `![Create user pool](images/2-1a-create-user-pool.png)`

9. Choose the create button at the bottom of the page. If you get a page of code examples, scroll down and choose **Go to overview**.
10. On the pool's **Overview** page, choose **Rename** and change the name to `cloudguard-<stage>`
11. Copy the **User pool ID** into your values sheet as `<user-pool-id>`.
12. In the left menu, choose **App clients**. Copy the **Client ID** of `cloudguard-web-<stage>` into your values sheet as `<client-id>`.

> 📸 **Screenshot S-2.1b: the pool **Overview** page showing the name and User pool ID**
> Save as `images/2-1b-user-pool-overview.png`, then replace this line with `![User pool overview](images/2-1b-user-pool-overview.png)`

> 📸 **Screenshot S-2.1c: the **App clients** page showing the Client ID**
> Save as `images/2-1c-app-client-id.png`, then replace this line with `![App client ID](images/2-1c-app-client-id.png)`

### 2.2 Set the password rules

1. In the pool's left menu, choose **Authentication methods**.
2. Find **Password policy** and choose **Edit**.
3. For **Password policy mode**, choose **Custom**.
4. Set **Password minimum length** to `12`.
5. Under **Password requirements**, tick all four: number, special character, uppercase letter and lowercase letter.
6. Choose **Save changes**.

> 📸 **Screenshot S-2.2: the password policy with length 12 and all four requirements ticked**
> Save as `images/2-2-password-policy.png`, then replace this line with `![Password policy](images/2-2-password-policy.png)`

### 2.3 Stop people signing themselves up

1. In the left menu, choose **Sign-up**.
2. Find **Self-service sign-up** and choose **Edit**.
3. Untick **Enable self-registration**. Choose **Save changes**.
4. On the same page, check that Cognito is set to verify the **email** address automatically. This is normally the default.

> 📸 **Screenshot S-2.3: the Sign-up page showing self-registration turned off and email verification on**
> Save as `images/2-3-self-registration-off.png`, then replace this line with `![Self-registration off](images/2-3-self-registration-off.png)`

### 2.4 Turn on optional MFA

1. In the left menu, choose **Sign-in**.
2. Find **Multi-factor authentication** and choose **Edit**.
3. Choose **Optional MFA**.
4. Under **MFA methods**, tick **Authenticator apps** only.
5. Choose **Save changes**.

> 📸 **Screenshot S-2.4: the MFA settings showing Optional MFA and Authenticator apps only**
> Save as `images/2-4-optional-mfa.png`, then replace this line with `![Optional MFA](images/2-4-optional-mfa.png)`

### 2.5 Set up the app client

1. In the left menu, choose **App clients** and open `cloudguard-web-<stage>`.
2. Check that there is **no client secret**. If there is one, this is the wrong type: create a new app client with type
   **Single-page application**, update `<client-id>`, and delete this one.
3. Edit the app client information and set:

   | Setting | Value |
   |---|---|
   | Authentication flows | Tick only `ALLOW_USER_SRP_AUTH` (secure remote password) and `ALLOW_REFRESH_TOKEN_AUTH` (get new tokens). Untick any others. |
   | Access token expiration | 1 hour |
   | ID token expiration | 1 hour |
   | Prevent user existence errors | On |

4. Save the changes.

> 📸 **Screenshot S-2.5a: the app client page showing no client secret**
> Save as `images/2-5a-no-client-secret.png`, then replace this line with `![No client secret](images/2-5a-no-client-secret.png)`

> 📸 **Screenshot S-2.5b: the app client settings (authentication flows, token expiration, user existence errors)**
> Save as `images/2-5b-app-client-settings.png`, then replace this line with `![App client settings](images/2-5b-app-client-settings.png)`

### 2.6 Create the four groups

A user's group decides what they can do. The names must match exactly, including capitals, with no spaces.

1. In the left menu, choose **Groups**, then **Create a group**.
2. Enter the **Group name** and **Precedence** from the table. Leave **IAM role** empty.
3. Choose **Create**.
4. Repeat for all four:

   | Group name | Precedence |
   |---|---|
   | `Admin` | 10 |
   | `SecurityReviewer` | 20 |
   | `CloudEngineer` | 30 |
   | `ExecutiveViewer` | 40 |

> 📸 **Screenshot S-2.6: the **Groups** list showing all four groups and their precedence**
> Save as `images/2-6-groups-list.png`, then replace this line with `![Groups list](images/2-6-groups-list.png)`

### 2.7 Create user accounts

Self-registration is off (2.3), so nobody can use CloudGuard until you create an account for them. Every user needs **two**
things: an account in the pool, and a place in **one** group. An account with no group can sign in, but the API refuses
everything with `403`.

**Now:** create one account for yourself in the `Admin` group, so you can test the stage in step 7. Create accounts for
other people only when they need one, and in `prod` only when your team lead says who gets which role.

**Which group?** Pick the one that matches the person's job. Give each person the lowest one that lets them do it.

| Group | For | They can |
|---|---|---|
| `ExecutiveViewer` | Business leaders | Read only: dashboard, findings, recommendations, remediation, reports |
| `CloudEngineer` | Engineers who fix issues | Also run detection, ask for AI advice, work remediation items, save reports |
| `SecurityReviewer` | Security and compliance reviewers | Also approve or reject AI advice, accept risks, read the audit trail |
| `Admin` | System administrators | Everything, including the user list |

[Roles and permissions](technical-info.md#roles) has the full list.

**Create the account**

1. In the pool's left menu, choose **Users**, then **Create user**.
2. For **Invitation message**, choose **Send an email invitation**.
3. For **Email address**, enter the person's work email address. Tick **Mark email address as verified**.
   The email address is what they sign in with.
4. For **Temporary password**, choose **Generate a password**. Never set one yourself: then you would know their password.
5. Choose **Create user**.

**You should see** the user in the list with **Confirmation status** `Force change password`. Cognito has emailed them a
temporary password.

> 📸 **Screenshot S-2.7a: the Create user form filled in** (blur the email address if you prefer)
> Save as `images/2-7a-create-user-form.png`, then replace this line with `![Create user form](images/2-7a-create-user-form.png)`

> 📸 **Screenshot S-2.7b: the users list showing `Force change password`** (blur the email address)
> Save as `images/2-7b-user-force-change-password.png`, then replace this line with `![User created](images/2-7b-user-force-change-password.png)`

**Put them in a group**

1. Choose the user's name to open it.
2. Under **Group memberships**, choose **Add user to group**.
3. Tick the one group from the table above, then choose **Add**.

**You should see** the group listed on the user's page.

> 📸 **Screenshot S-2.7c: the user's page with **Admin** under **Group memberships****
> Save as `images/2-7c-user-group-membership.png`, then replace this line with `![Group membership](images/2-7c-user-group-membership.png)`

**What the person does next.** They sign in to the web app (or, before it exists, Cognito's login page, as in 2.8) with their
email address and the temporary password, then choose their own password (at least 12 characters, with upper and lower case, a number and a symbol). After that the status changes
to `Confirmed`. The temporary password expires after **7 days**.

**Look after accounts later**

| To | Do this |
|---|---|
| Send a new invitation (the 7 days ran out, or the email got lost) | Open the user, choose **Actions**, then **Resend invitation** |
| Change someone's role | Open the user. Remove them from the old group, then add them to the new one. Keep them in one group only. The change takes effect when their token renews, within 1 hour. |
| Stop someone signing in (they left, or the account may be misused) | Open the user, choose **Actions**, then **Disable user access**. Do this first, before anything else. |
| Remove someone for good | Disable them first, then **Actions**, **Delete user**. You can't undo this. |

Don't share accounts, and don't create a user called something like `test` or `admin`: every account belongs to one named
person, because the audit trail records who did what.

### 2.8 Check it

**The groups and your account**

```bash
aws cognito-idp list-groups --region us-east-1 --user-pool-id <user-pool-id> --query 'Groups[].GroupName'
aws cognito-idp list-users-in-group --region us-east-1 --user-pool-id <user-pool-id> --group-name Admin \
  --query 'Users[].Attributes[?Name==`email`].Value[]'
```

**You should see** all four group names in any order, then your own email address.

> 📸 **Screenshot S-2.8a: the output of the two commands** (blur your email address)
> Save as `images/2-8a-cli-groups-and-admin.png`, then replace this line with `![CLI groups and admin](images/2-8a-cli-groups-and-admin.png)`

**Sign in for the first time**

The web app may not exist yet, so use the login page Cognito hosts for the app client.

1. In the pool's left menu, choose **Domain** (under **Branding**). Copy the domain into your values sheet as
   `<cognito-domain>`, without `https://`. If there is no domain, choose **Create Cognito domain**, accept the suggested
   prefix, and save.
2. In the left menu, choose **App clients**, open `cloudguard-web-<stage>`, and choose the **Login pages** tab.
3. Choose **View login page**. Sign in with your email address and the temporary password from the invitation email.
4. Cognito asks for a new password. Choose one that meets the rules in 2.2. Store it in your password manager.
5. Cognito sends the browser on to `<frontend-url>`. If the web app isn't running, that page fails to load. That's expected:
   the sign-in has already worked.
6. Check the account's status:

   ```bash
   aws cognito-idp admin-get-user --region us-east-1 --user-pool-id <user-pool-id> \
     --username <your-email> --query UserStatus
   ```

**You should see** `"CONFIRMED"`. You test what your group allows later, through the API (5.7).

> 📸 **Screenshot S-2.8b: the **Domain** page showing the Cognito domain**
> Save as `images/2-8b-cognito-domain.png`, then replace this line with `![Cognito domain](images/2-8b-cognito-domain.png)`

> 📸 **Screenshot S-2.8c: the Cognito hosted login page** (do not show your password)
> Save as `images/2-8c-hosted-login-page.png`, then replace this line with `![Hosted login page](images/2-8c-hosted-login-page.png)`

> 📸 **Screenshot S-2.8d: the `admin-get-user` output showing `"CONFIRMED"`**
> Save as `images/2-8d-user-confirmed.png`, then replace this line with `![User confirmed](images/2-8d-user-confirmed.png)`

| If you see | Do this |
|---|---|
| `redirect_mismatch` | The return URL in the app client's **Login pages** settings isn't exactly `<frontend-url>`. Fix it there. |
| `Incorrect username or password` with the temporary password | It is more than 7 days old. **Resend invitation** (2.7), then use the new one. |
| `"FORCE_CHANGE_PASSWORD"` | You haven't finished step 4. Sign in again and choose the new password. |

**Step 2 checklist**

- [ ] User pool is named `cloudguard-<stage>`
- [ ] Self-registration is off
- [ ] The app client has no secret
- [ ] All four groups exist
- [ ] Your own account exists, is in `Admin`, and is `CONFIRMED`
- [ ] `<user-pool-id>`, `<client-id>` and `<cognito-domain>` are in the values sheet

---

## 3. IAM role for the functions

All 23 functions share one role. It lets them use this stage's table and settings, and nothing else.

### 3.1 Create the policy

1. Open the **IAM** console. Choose **Policies**, then **Create policy**.
2. In **Policy editor**, choose **JSON**.
3. Delete everything in the box and paste this. Replace every `<stage>` (the region and account are already filled in):

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "TableAccess",
         "Effect": "Allow",
         "Action": ["dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:UpdateItem", "dynamodb:Query",
                    "dynamodb:BatchWriteItem", "dynamodb:ConditionCheckItem"],
         "Resource": ["arn:aws:dynamodb:us-east-1:447862603891:table/CloudGuardAdvisor-<stage>",
                      "arn:aws:dynamodb:us-east-1:447862603891:table/CloudGuardAdvisor-<stage>/index/*"]
       },
       {
         "Sid": "BedrockInvoke",
         "Effect": "Allow",
         "Action": "bedrock:InvokeModel",
         "Resource": "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-haiku-20240307-v1:0"
       },
       {
         "Sid": "AppConfig",
         "Effect": "Allow",
         "Action": "ssm:GetParametersByPath",
         "Resource": "arn:aws:ssm:us-east-1:447862603891:parameter/cloudguard/<stage>"
       }
     ]
   }
   ```

   The two colons together in the `bedrock` line (`us-east-1::foundation-model`) are correct.

   > 📸 **Screenshot S-3.1a: the policy editor with the JSON pasted in**
   > Save as `images/3-1a-functions-policy-json.png`, then replace this line with `![Functions policy JSON](images/3-1a-functions-policy-json.png)`

4. Check that no `<` or `>` is left in the box. Choose **Next**.
5. For **Policy name**, enter `cloudguard-api-<stage>`
6. Choose **Create policy**.

> 📸 **Screenshot S-3.1b: the policy `cloudguard-api-<stage>` in the policies list**
> Save as `images/3-1b-functions-policy-created.png`, then replace this line with `![Functions policy created](images/3-1b-functions-policy-created.png)`

Don't add more permissions, such as Scan or DeleteItem. The functions don't need them.

### 3.2 Create the role

1. In the left menu, choose **Roles**, then **Create role**.
2. For **Trusted entity type**, choose **AWS service**.
3. For **Service or use case**, choose **Lambda**. Choose **Next**.
4. Search for `cloudguard-api-<stage>` and tick it.
5. Clear the search, search for `AWSLambdaBasicExecutionRole` and tick it too. It lets the functions write logs.
6. Choose **Next**.
7. For **Role name**, enter `cloudguard-api-<stage>-role`
8. Check that **both** policies are listed, then choose **Create role**.

> 📸 **Screenshot S-3.2: the new role's **Permissions** tab listing both policies**
> Save as `images/3-2-functions-role-permissions.png`, then replace this line with `![Functions role permissions](images/3-2-functions-role-permissions.png)`

**Step 3 checklist**

- [ ] Role `cloudguard-api-<stage>-role` exists
- [ ] Its **Permissions** tab lists `cloudguard-api-<stage>` and `AWSLambdaBasicExecutionRole`

---

## 4. Lambda functions

Each endpoint (each thing the API can do) has its own function: 23 in total. They all use the same zip, role and
settings. Only the **name** and the **handler** differ. The handler tells Lambda which endpoint the function serves.

### Stage settings: do this once

The functions share six settings. You store them once in Parameter Store, and every function reads them when it starts.

1. Open the **Systems Manager** console and check the region.
2. In the left menu, choose **Parameter Store**, then **Create parameter**.
3. For **Name**, enter the first name from the table below, starting with `/`.
4. For **Parameter tier**, choose **Standard**. For **Type**, choose **String**. For **Data type**, keep `text`.
5. For **Value**, enter the value from the table, with no spaces before or after.
6. Choose **Create parameter**.
7. Repeat for all six:

   | Name | Value |
   |---|---|
   | `/cloudguard/<stage>/APP_ENV` | `<stage>`. Never `local` or `test`: those are for developers' computers. |
   | `/cloudguard/<stage>/TABLE_NAME` | `CloudGuardAdvisor-<stage>` |
   | `/cloudguard/<stage>/AUTH_MODE` | `apigateway` |
   | `/cloudguard/<stage>/AI_PROVIDER` | `template` |
   | `/cloudguard/<stage>/CORS_ORIGINS` | `<frontend-url>`, with no `/` at the end |
   | `/cloudguard/<stage>/LOG_LEVEL` | `INFO` |

   > 📸 **Screenshot S-4.0a: the Create parameter form filled in for one parameter**
   > Save as `images/4-0a-create-parameter.png`, then replace this line with `![Create parameter](images/4-0a-create-parameter.png)`

8. Check them:

   ```bash
   aws ssm get-parameters-by-path --region us-east-1 --path /cloudguard/<stage> --query 'Parameters[].[Name,Value]' --output table
   ```

   **You should see** six rows. Compare each one with the table, letter by letter.

   > 📸 **Screenshot S-4.0b: the output of the command showing six rows**
   > Save as `images/4-0b-ssm-parameters-check.png`, then replace this line with `![SSM parameters check](images/4-0b-ssm-parameters-check.png)`

### The list of functions

Copy this table into a shared spreadsheet. Add the columns *created*, *tested* and *route added*, and tick them off as you go.

| # | Function name: `cloudguard-api-<stage>-` + | Handler | Route (step 5) |
|---|---|---|---|
| 1 | `health` | `app.lambda_handler.health` | `GET /health` |
| 2 | `me` | `app.lambda_handler.me` | `GET /me` |
| 3 | `users-list` | `app.lambda_handler.users_list` | `GET /users` |
| 4 | `ai-controls` | `app.lambda_handler.ai_controls` | `GET /ai/controls` |
| 5 | `audit-events-list` | `app.lambda_handler.audit_events_list` | `GET /audit-events` |
| 6 | `dashboard-summary` | `app.lambda_handler.dashboard_summary` | `GET /dashboard/summary` |
| 7 | `resources-list` | `app.lambda_handler.resources_list` | `GET /resources` |
| 8 | `resources-get` | `app.lambda_handler.resources_get` | `GET /resources/{resource_id+}` |
| 9 | `findings-list` | `app.lambda_handler.findings_list` | `GET /findings` |
| 10 | `findings-generate` | `app.lambda_handler.findings_generate` | `POST /findings/generate` |
| 11 | `findings-rules` | `app.lambda_handler.findings_rules` | `GET /findings/rules` |
| 12 | `findings-get` | `app.lambda_handler.findings_get` | `GET /findings/{finding_id}` |
| 13 | `recommendations-list` | `app.lambda_handler.recommendations_list` | `GET /recommendations` |
| 14 | `recommendations-generate` | `app.lambda_handler.recommendations_generate` | `POST /recommendations/generate` |
| 15 | `recommendations-review` | `app.lambda_handler.recommendations_review` | `POST /recommendations/{recommendation_id}/review` |
| 16 | `remediation-list` | `app.lambda_handler.remediation_list` | `GET /remediation` |
| 17 | `remediation-create` | `app.lambda_handler.remediation_create` | `POST /remediation` |
| 18 | `remediation-get` | `app.lambda_handler.remediation_get` | `GET /remediation/{remediation_id}` |
| 19 | `remediation-update` | `app.lambda_handler.remediation_update` | `PUT /remediation/{remediation_id}` |
| 20 | `reports-list` | `app.lambda_handler.reports_list` | `GET /reports` |
| 21 | `reports-create` | `app.lambda_handler.reports_create` | `POST /reports` |
| 22 | `reports-executive-summary` | `app.lambda_handler.reports_executive_summary` | `GET /reports/executive-summary` |
| 23 | `reports-get` | `app.lambda_handler.reports_get` | `GET /reports/{report_id}` |

To print it with the full names for your stage, so you can copy and paste:

```bash
python scripts/list_functions.py --prefix cloudguard-api-<stage>
```

> 📸 **Screenshot S-4.0c: your completed function tracking spreadsheet** (created / tested / route added columns)
> Save as `images/4-0c-function-tracking-sheet.png`, then replace this line with `![Function tracking sheet](images/4-0c-function-tracking-sheet.png)`

> **Build two functions first.** Do 4.1 and 4.2 for number 1 (`health`) and number 2 (`me`). Then do step 5 for those two, and
> test them. When both work, come back and build the other 21. A mistake is much quicker to fix in two functions than in 23.

### 4.1 Create one function

This example is for function 2, `me`, in `dev`. Change the **name** and the **handler** for each function.

**Create its log group**

1. Open the **CloudWatch** console. In the left menu, open **Logs** (or **Log Management**) and choose **Log groups**.
2. Choose **Create log group**.
3. For the name, enter `/aws/lambda/` followed by the full function name: `/aws/lambda/cloudguard-api-dev-me`
4. If there is a retention setting, choose **30 days** (it may say *1 month*). Choose **Create**.
5. If there wasn't one, find the log group in the list, choose **Never expire** in its **Retention** column, choose 30 days and save.

> 📸 **Screenshot S-4.1a: the log group in the list showing 30 days retention**
> Save as `images/4-1a-log-group-retention.png`, then replace this line with `![Log group retention](images/4-1a-log-group-retention.png)`

Create the log group before you run the function. Otherwise Lambda creates it and keeps the logs forever.

**Create the function**

6. Open the **Lambda** console and check the region.
7. Choose **Create function** (newer screens say **Create Event Function**).
8. Choose **Author from scratch**.
9. For **Function name**, enter `cloudguard-api-dev-me`
10. For **Runtime**, choose **Python 3.12**. The console picks the newest Python by default, so open the list and change
    it. Don't keep a newer version: the zip is built for 3.12, and on any other version every request fails with
    `Unable to import module`.
11. For **Architecture**, choose the one that matches the zip, normally **x86_64**.
12. Under **Permissions**, expand **Change default execution role**. Choose the option to use an existing (or *another*)
    role, then choose `cloudguard-api-dev-role`.
13. Choose the create button at the bottom, and wait for the function's page to open.

> 📸 **Screenshot S-4.1b: the Create function form filled in (name, runtime Python 3.12, architecture, existing role)**
> Save as `images/4-1b-create-function.png`, then replace this line with `![Create function](images/4-1b-create-function.png)`

**Upload the code**

14. Choose the **Code** tab.
15. Choose **Upload from**, then **.zip file**.
16. Choose **Upload**, pick the `cloudguard-api.zip` you built in [0.5](#05-build-the-code-zip), then choose **Save**. Wait until the upload finishes. The zip is about
    26 MB, and it's normal if the console says it is too large to show the code.

> 📸 **Screenshot S-4.1c: the zip upload dialog, and the function page after the upload finishes**
> Save as `images/4-1c-upload-zip.png`, then replace this line with `![Upload zip](images/4-1c-upload-zip.png)`

> **Upload by hand only while you build `dev`.** Once the pipeline exists, it does this for all 23 functions on every
> release. While you build the 23 functions, notice how often you repeat the same steps, and how easy it would be to miss one.
> That's the problem the pipeline solves ([Why a pipeline](#why-a-pipeline)).

**Set the handler**

17. Still on the **Code** tab, scroll down to **Runtime settings** and choose **Edit**.
18. For **Handler**, replace `lambda_function.lambda_handler` with `app.lambda_handler.me`
19. On the same screen, check that **Runtime** is still **Python 3.12** and **Architecture** is still **x86_64**. This is also
    where you fix them later. Choose **Save**.

> 📸 **Screenshot S-4.1d: the **Runtime settings** edit screen with the handler, runtime and architecture**
> Save as `images/4-1d-runtime-settings.png`, then replace this line with `![Runtime settings](images/4-1d-runtime-settings.png)`

> The function **name** uses hyphens (`findings-list`). The **handler** uses underscores (`findings_list`).

**Set the memory and timeout**

20. Choose the **Configuration** tab, then **General configuration**, then **Edit**.
21. Set **Memory** to `512` MB.
22. Set **Timeout** to `0` min `29` sec.
23. Choose **Save**.

> 📸 **Screenshot S-4.1e: the **General configuration** showing 512 MB memory and 29 sec timeout**
> Save as `images/4-1e-general-configuration.png`, then replace this line with `![General configuration](images/4-1e-general-configuration.png)`

**Tell it where the settings are**

24. On the **Configuration** tab, choose **Environment variables**, then **Edit**.
25. Choose **Add environment variable**.
26. For **Key**, enter `SSM_PARAMETER_PATH`. For **Value**, enter `/cloudguard/dev`, with no `/` at the end.
27. Choose **Save**. This is the only variable. Don't add the six stage settings here: they would override Parameter Store.

> 📸 **Screenshot S-4.1f: the **Environment variables** section showing only `SSM_PARAMETER_PATH`**
> Save as `images/4-1f-environment-variable.png`, then replace this line with `![Environment variable](images/4-1f-environment-variable.png)`

Tick *created* in your spreadsheet.

### 4.2 Test one function

You can test a function before the API exists.

1. On the function's page, choose the **Test** tab.
2. Choose **Create new event**. For **Event name**, enter `check`. For **Event sharing settings**, choose **Private**.
3. Delete everything in the **Event JSON** box and paste this. It copies the shape of a request from API Gateway, with no
   sign-in (no `Authorization` header):

   ```json
   {
     "version": "2.0",
     "rawPath": "/me",
     "rawQueryString": "",
     "headers": {"host": "test"},
     "requestContext": {
       "requestId": "console-test",
       "http": {"method": "GET", "path": "/me", "sourceIp": "127.0.0.1"}
     },
     "isBase64Encoded": false
   }
   ```

4. Change it to match the function's route. The path appears **twice** (`rawPath` and `path`), and the method once.
   Replace anything in `{ }` with `x`:

   | Route | `method` | `rawPath` and `path` |
   |---|---|---|
   | `GET /health` | `GET` | `/health` |
   | `GET /findings/{finding_id}` | `GET` | `/findings/x` |
   | `GET /resources/{resource_id+}` | `GET` | `/resources/x` |
   | `POST /recommendations/{recommendation_id}/review` | `POST` | `/recommendations/x/review` |

5. Choose **Save**, then **Test**. Under **Execution result**, expand **Details** and find `statusCode`. A green box only
   means the code ran without crashing, so always check `statusCode` too.

**You should see** `"statusCode": 401` for every function except `health`, which gives `200`. A `401` is what you want here:
the function works, and it refused a request from someone who isn't signed in.

> 📸 **Screenshot S-4.2a: the test event with the JSON pasted in**
> Save as `images/4-2a-test-event.png`, then replace this line with `![Test event](images/4-2a-test-event.png)`

> 📸 **Screenshot S-4.2b: the execution result for `me` showing `"statusCode": 401`**
> Save as `images/4-2b-test-result-401.png`, then replace this line with `![Test result 401](images/4-2b-test-result-401.png)`

> 📸 **Screenshot S-4.2c: the execution result for `health` showing `"statusCode": 200`**
> Save as `images/4-2c-test-result-200.png`, then replace this line with `![Test result 200](images/4-2c-test-result-200.png)`

| If you see | Do this |
|---|---|
| `404`, `405` or `307` | The handler and the route don't match. Check the handler (4.1, line 18), then the method and both paths in the test event. |
| `Unable to import module` ... `cannot import name` ... `(unknown location)` | The runtime or architecture doesn't match the zip. Fix them in **Runtime settings** (4.1, line 19): Python 3.12 and x86_64. You don't need to upload again. |
| Any other `Unable to import module` | Check the start of the handler (`app.lambda_handler.`), the runtime and the architecture, and that the zip uploaded. Then check the zip, as in [0.5](#05-build-the-code-zip), step 3. |
| `Handler '...' missing on module` | There is a spelling mistake at the end of the handler. Look for hyphens where there should be underscores. |
| `No parameters found under SSM_PARAMETER_PATH` | Check the spelling of the variable's value, and that the six settings are in the same region. |
| `AccessDeniedException` with `ssm:GetParametersByPath` | Check that the function uses `cloudguard-api-<stage>-role` (**Configuration** → **Permissions**), then check the policy in 3.1. |
| `Task timed out after 3.00 seconds` | The timeout is still the default. Do 4.1, lines 20 to 23. |

Tick *tested*. After `health` and `me`, go to [step 5](#5-api-gateway-http-api).

**Step 4 checklist** (after all 23)

- [ ] Every row in the spreadsheet is ticked *created* and *tested*
- [ ] Every function has its own log group with 30 days' retention

> 📸 **Screenshot S-4.3: the Lambda **Functions** list showing all 23 `cloudguard-api-<stage>-*` functions**
> Save as `images/4-3-all-functions-list.png`, then replace this line with `![All functions list](images/4-3-all-functions-list.png)`

### 4.3 For later: update code, change a setting or turn on Bedrock

**Update the code by hand.** Only in `dev`, and only until the pipeline exists (step 8). Never in `prod`.

1. Run `git pull`, then build the zip again ([0.5](#05-build-the-code-zip)).
2. On the function's **Code** tab, upload the zip as in 4.1, lines 14 to 16.
3. Run its test event (4.2).
4. If the function has a `live` alias ([Every function has a live alias](#every-function-has-a-live-alias)), the API still
   calls the old code. On the **Versions** tab, choose **Publish new version**. Then, on the **Aliases** tab, edit `live`
   and point it at the new version.
5. Repeat for each function. They all run the same zip, so update all 23, not only the one whose endpoint changed.

**You should see** the new time under **Last modified** on each function, and the test still passes.

**Change a setting.**

1. In Parameter Store, open the parameter, choose **Edit**, change the value and save.
2. Restart the functions, because a running function keeps the old value. This command updates each function's description,
   which forces a restart:

   ```bash
   for fn in $(python scripts/list_functions.py --prefix cloudguard-api-<stage> --names); do
     aws lambda update-function-configuration --region us-east-1 --function-name "$fn" \
       --description "Settings reloaded $(date -u +%Y-%m-%dT%H:%M:%SZ)" --query FunctionName --output text || break
   done
   ```

   **You should see** all 23 function names.

**Turn on Bedrock (AI).** Only when the developers ask. The API works without it, using built-in templates.

1. Ask the developers to confirm the model. The default is `anthropic.claude-3-haiku-20240307-v1:0`.
2. In the **Amazon Bedrock** console, in the same region, check that your account can use that model.
3. If it's a different model, change the `bedrock` line of the policy in 3.1, and create a parameter
   `/cloudguard/<stage>/BEDROCK_MODEL_ID` with the new model ID.
4. Change the parameter `/cloudguard/<stage>/AI_PROVIDER` to `bedrock`, then restart the functions as above.

---

## 5. API Gateway (HTTP API)

API Gateway is the API's public address. Each *route* (a method and a path) sends requests to one function.

Do 5.1 to 5.7 for `health` and `me`. For the other 21, repeat only 5.2, 5.3 and 5.4.

### 5.1 Create the API

1. Open the **API Gateway** console and check the region.
2. Choose **Create API**.
3. Find **HTTP API** and choose **Build**. Don't choose REST API: it looks similar but won't work.
4. For the name, enter `cloudguard-<stage>`
5. Don't add any integrations or routes yet. If the screens ask for them, leave them empty and choose **Next**.
6. If you see a stage setting, keep the name `$default` and keep **Auto-deploy** on.
7. Choose **Review and create** if it's there, then **Create**.
8. Copy the **API ID** into your values sheet as `<api-id>`.
9. In the left menu, choose **Stages**. **You should see** one stage, `$default`, with automatic deployment on. If it isn't
   there, choose **Create**, enter `$default`, turn on automatic deployment and create it.

Don't create a stage called `dev` or `prod`. It would add `/dev` to every address, and every request would get a 404.

> 📸 **Screenshot S-5.1a: the API's details page showing the API ID**
> Save as `images/5-1a-api-created.png`, then replace this line with `![API created](images/5-1a-api-created.png)`

> 📸 **Screenshot S-5.1b: the **Stages** page showing `$default` with auto-deploy on**
> Save as `images/5-1b-default-stage.png`, then replace this line with `![Default stage](images/5-1b-default-stage.png)`

### 5.2 Add a route

1. In the left menu, choose **Routes**, then **Create**.
2. Choose the method from the table in step 4. Don't leave it on `ANY`.
3. Enter the path exactly as in the table, including anything in `{ }` and the `+`. For example: method `GET`, path `/me`.
4. Choose **Create**.

Never create a route called `ANY /{proxy+}` or `$default`, and don't add `OPTIONS` routes. API Gateway answers those itself (5.5).

> 📸 **Screenshot S-5.2: the **Create route** form with method `GET` and path `/me`**
> Save as `images/5-2-create-route.png`, then replace this line with `![Create route](images/5-2-create-route.png)`

### 5.3 Connect the route to its function

1. On the **Routes** page, choose the route's **method** (for example, **GET** under `/me`).
2. Choose **Attach integration**, then **Create and attach an integration**.
3. For the integration type, choose **Lambda function**.
4. Check the region. For the function, choose the one on the **same row** of the table. For `GET /me` in `dev`, that is
   `cloudguard-api-dev-me`.
5. If there is a setting that lets API Gateway invoke the function, keep it **on**.
6. Open the advanced settings and check that **Payload format version** is **2.0**.
7. Choose **Create**.

**You should see** the function's name on the route's page.

> 📸 **Screenshot S-5.3a: the integration form (Lambda function, region, function name, payload format 2.0)**
> Save as `images/5-3a-create-integration.png`, then replace this line with `![Create integration](images/5-3a-create-integration.png)`

> 📸 **Screenshot S-5.3b: the route's page showing the attached function name**
> Save as `images/5-3b-route-integration-attached.png`, then replace this line with `![Route integration attached](images/5-3b-route-integration-attached.png)`

### 5.4 Protect the route

> **Every route except `GET /health` must have the authorizer.** The authorizer checks that the user is signed in. The
> functions trust it and don't check again, so a route without it isn't protected. Do this straight after you add each route.

**The first time only: create the authorizer**

1. In the left menu, choose **Authorization**.
2. Choose the **Manage authorizers** tab, then **Create**.
3. For **Authorizer type**, choose **JWT**.
4. Fill in:

   | Field | Value |
   |---|---|
   | Name | `CognitoJwt` |
   | Identity source | `$request.header.Authorization` |
   | Issuer URL | `https://cognito-idp.us-east-1.amazonaws.com/<user-pool-id>` |
   | Audience | `<client-id>` |

5. Choose **Create**.

> 📸 **Screenshot S-5.4a: the **Create authorizer** form filled in (name, identity source, issuer URL, audience)**
> Save as `images/5-4a-create-authorizer.png`, then replace this line with `![Create authorizer](images/5-4a-create-authorizer.png)`

**For every route except `GET /health`: attach it**

1. In the left menu, choose **Authorization** and the tab that lists the routes.
2. Choose the route's method.
3. In the list of authorizers, choose `CognitoJwt`, then **Attach authorizer**.

**You should see** a *JWT Auth* label next to the route. `GET /health` must not have one.

> 📸 **Screenshot S-5.4b: the routes list showing the *JWT Auth* label next to `/me` and none next to `/health`**
> Save as `images/5-4b-jwt-auth-label.png`, then replace this line with `![JWT auth label](images/5-4b-jwt-auth-label.png)`

Tick *route added* in your spreadsheet.

### 5.5 Set up CORS

CORS lets the web app, which has a different address, call the API. Do this once.

1. In the left menu, choose **CORS**, then **Configure**.
2. Fill in the fields below. After you type each value, choose **Add**, or it won't be saved.

   | Field | Value |
   |---|---|
   | Access-Control-Allow-Origin | `<frontend-url>`: exactly the same as the `CORS_ORIGINS` parameter |
   | Access-Control-Allow-Methods | `GET`, `POST`, `PUT`, `OPTIONS` |
   | Access-Control-Allow-Headers | `authorization`, `content-type`, `x-request-id` |

3. Leave everything else as it is, and choose **Save**.

> 📸 **Screenshot S-5.5: the CORS configuration after saving**
> Save as `images/5-5-cors-configuration.png`, then replace this line with `![CORS configuration](images/5-5-cors-configuration.png)`

### 5.6 Test the first two routes

```bash
curl -i https://<api-id>.execute-api.us-east-1.amazonaws.com/health
curl -i https://<api-id>.execute-api.us-east-1.amazonaws.com/me
```

**You should see** `200` on the first line for `/health`, and `401` with `{"message":"Unauthorized"}` for `/me`.

> 📸 **Screenshot S-5.6: the output of both `curl` commands (200 for `/health`, 401 for `/me`)**
> Save as `images/5-6-curl-health-and-me.png`, then replace this line with `![curl health and me](images/5-6-curl-health-and-me.png)`

| If you see | Do this |
|---|---|
| `/me` gives `401`, but the reply contains `"error"` | **The route has no authorizer.** The request got through to the function. Do 5.4. |
| `404` with `{"message":"Not Found"}` | Check the route's spelling and method, and that the stage is `$default`. |
| `500` with `{"message":"Internal Server Error"}` | Test the function on its own (4.2). If it works there, API Gateway isn't allowed to call it: open the function, choose **Configuration** → **Permissions**, and look for `apigateway.amazonaws.com` under **Resource-based policy statements**. If it's missing, delete the integration and do 5.3 again. |
| `Could not resolve host` | Check the API ID and the region in the address. |

### 5.7 Call `/me` as a signed-in user

The `401` in 5.6 shows the API turns away strangers. This test shows it lets you in, and that the function sees your group.
To get in, the request needs a **token**: a long string starting with `eyJ` that Cognito gives you when you sign in. It goes
in the request's `Authorization: Bearer <token>` header.

You need:

- `<cognito-domain>`, `<client-id>` and `<frontend-url>` from your values sheet
- your own account in `Admin` (2.7), and the password you chose at your first sign-in (2.8)

There are two ways to get the token. Use **Option A** unless you need the raw token for something else.

> **Treat the token like a password.** For the next hour, anyone who has it can act as you. Don't paste it into chat, tickets
> or shared Postman collections.

#### Option A: Postman gets the token for you

1. In Postman, create a request: `GET https://<api-id>.execute-api.us-east-1.amazonaws.com/me`
2. On the **Authorization** tab, set **Auth Type** to **OAuth 2.0** and **Add auth data to** to **Request Headers**.
3. Under **Configure New Token**, fill in:

   | Field | Value |
   |---|---|
   | Token Name | `cloudguard-<stage>` |
   | Grant Type | **Authorization Code (With PKCE)** |
   | Callback URL | `<frontend-url>`, exactly as in Cognito |
   | Authorize using browser | **Unticked** |
   | Auth URL | `https://<cognito-domain>/oauth2/authorize` |
   | Access Token URL | `https://<cognito-domain>/oauth2/token` |
   | Client ID | `<client-id>` |
   | Client Secret | Empty. The app client has none. |
   | Code Challenge Method | `SHA-256` |
   | Scope | `openid email` |
   | Client Authentication | **Send client credentials in body** |

   Keep **Authorize using browser** unticked: Postman then opens its own sign-in window and catches the redirect, even if
   `<frontend-url>` doesn't load. Don't add Postman's own callback URL to Cognito instead.

   > 📸 **Screenshot S-5.7a: the Postman **Configure New Token** form filled in** (no secrets are shown here)
   > Save as `images/5-7a-postman-configure-token.png`, then replace this line with `![Postman configure token](images/5-7a-postman-configure-token.png)`

4. Choose **Get New Access Token**. Cognito's login page opens. Sign in with the password you chose in 2.8.
5. In **Manage Access Tokens**, choose **Use Token**.
6. Under **Current Token**, set **Use Token Type** to **ID token**. Postman uses the access token by default, but only the ID
   token carries your email address.
7. Choose **Send**. Postman adds the `Authorization` header for you.

**You should see** `200`, with your email address and `Admin` in the roles.

> 📸 **Screenshot S-5.7b: the Postman response showing `200`, your email address (blurred) and `Admin` in the roles**
> Save as `images/5-7b-postman-me-200.png`, then replace this line with `![Postman me 200](images/5-7b-postman-me-200.png)`

To see the token itself, open **Manage Access Tokens**: it is the `id_token` value.

#### Option B: get the token yourself, with a browser and curl

1. Open this address in your browser, with your values in place of the placeholders:

   ```
   https://<cognito-domain>/oauth2/authorize?response_type=code&client_id=<client-id>&redirect_uri=<frontend-url>&scope=openid+email
   ```

2. Sign in. The browser goes on to `<frontend-url>?code=...`. The page may fail to load; that's fine. Copy the `code` value
   from the address bar: everything after `code=`.
3. Within 5 minutes, swap the code for tokens. A code works only once.

   ```bash
   curl -s -X POST https://<cognito-domain>/oauth2/token \
     -H 'Content-Type: application/x-www-form-urlencoded' \
     -d grant_type=authorization_code -d client_id=<client-id> \
     -d code=<code> -d redirect_uri=<frontend-url>
   ```

   **You should see** a reply with `id_token`, `access_token` and `refresh_token`.
4. Copy the `id_token` value, without the quotes, and call the API with it:

   ```bash
   TOKEN=<id_token>
   curl -i -H "Authorization: Bearer $TOKEN" https://<api-id>.execute-api.us-east-1.amazonaws.com/me
   ```

**You should see** `200`, with your email address and `Admin` in the roles.

> 📸 **Screenshot S-5.7c (only if you use Option B): the final `curl` output showing `200`** (do not show the token)
> Save as `images/5-7c-curl-me-200.png`, then replace this line with `![curl me 200](images/5-7c-curl-me-200.png)`

If step 3 gives `invalid_grant` or `invalid_request` even with a fresh code, the app client insists on PKCE, which this
short version leaves out. Use Option A.

#### If something goes wrong

| If you see | Do this |
|---|---|
| No domain on the pool's **Domain** page | Create one (2.8), and put it in your values sheet. |
| `redirect_mismatch` in the sign-in window | The Callback URL (A) or `redirect_uri` (B) isn't exactly `<frontend-url>`. Check for a `/` at the end and `http` against `https`. |
| `invalid_scope` | Open the app client's **Login pages** tab, edit the settings, and make sure the scopes `openid` and `email` are allowed. |
| `invalid_grant` from the token request (B) | The code was already used, is more than 5 minutes old, or `redirect_uri` doesn't match. Sign in again for a new code. |
| `401`, and the request has no `Authorization` header | The token isn't being sent. In Postman, check **Add auth data to** is **Request Headers** and that you chose **Use Token**. |
| `401` `{"message":"Unauthorized"}` with the header | The token is over an hour old (get a new one), it's the access token instead of the ID token, or the issuer URL or audience in 5.4 doesn't match your values sheet. |
| `403` with `"error"` | Your token is fine, but you are in no group. Do 2.7. |

Tokens last 1 hour, and a token keeps the groups you had when you got it. After any group change, get a new token. In
Postman, delete the old one in **Manage Access Tokens** first.

**Tip.** Put `<api-id>`, `<cognito-domain>`, `<client-id>` and `<frontend-url>` in a Postman **environment** per stage, and use
`{{variables}}` in the request. You then switch between `dev` and `prod` with the environment menu. They aren't secrets, but
don't save a token into a shared collection.

### 5.8 Build the rest

1. Go back to [4.1](#41-create-one-function) and build the other 21 functions. Do 4.2, 5.2, 5.3 and 5.4 for each one.
2. After every few functions, run the check script in [7.1](#71-run-the-check-script). It changes nothing, and its `FAIL` lines
   are your to-do list.

> 📸 **Screenshot S-5.8: the API Gateway **Routes** page showing all 23 routes, 22 with *JWT Auth***
> Save as `images/5-8-all-routes.png`, then replace this line with `![All routes](images/5-8-all-routes.png)`

**Step 5 checklist**

- [ ] There are 23 routes, each connected to the function on its own row
- [ ] 22 routes have the authorizer; only `GET /health` doesn't
- [ ] `/health` gives `200` and `/me` gives `401`
- [ ] With your token, `/me` gives `200` with your email address and `Admin`

---

## 6. Monitoring

You create an email list (an SNS *topic*), then four alarms that send to it.

### 6.1 Create the email alerts

1. Open the **Amazon SNS** console and check the region.
2. In the left menu, choose **Topics**, then **Create topic**.
3. For **Type**, choose **Standard**. FIFO topics can't send email.
4. For **Name**, enter `cloudguard-alarms-<stage>`, then choose **Create topic**.
5. In the left menu, choose **Subscriptions**, then **Create subscription**.
6. For **Topic ARN**, choose the topic you just made.
7. For **Protocol**, choose **Email**. For **Endpoint**, enter `<alert-email>`.
8. Choose **Create subscription**.
9. Ask the owner of that mailbox to open the email from AWS and choose **Confirm subscription**. It may be in spam.

**You should see** the subscription's status change to **Confirmed**. Until then, no alerts are sent.

> 📸 **Screenshot S-6.1a: the SNS topic `cloudguard-alarms-<stage>` after creation**
> Save as `images/6-1a-sns-topic.png`, then replace this line with `![SNS topic](images/6-1a-sns-topic.png)`

> 📸 **Screenshot S-6.1b: the subscription showing status **Confirmed** (blur the email address)**
> Save as `images/6-1b-subscription-confirmed.png`, then replace this line with `![Subscription confirmed](images/6-1b-subscription-confirmed.png)`

### 6.2 Create the first alarm: API server errors

CloudWatch only lists a metric after it has some data. First open `/health` a few times, then wait about five minutes.

1. Open the **CloudWatch** console. In the left menu, choose **Alarms**, then **All alarms**.
2. Choose **Create alarm**, then **Select metric**.
3. Choose **ApiGateway**, then the group with both **ApiId** and **Stage**.
4. Tick the row where **ApiId** is `<api-id>`, **Stage** is `$default` and the metric is `5xx`.
5. Choose the **Graphed metrics** tab. Set **Statistic** to **Sum** and **Period** to **5 minutes**. Choose **Select metric**.
6. Under **Conditions**, choose **Static** and **Greater/Equal**, and enter `1`.
7. Open **Additional configuration**. Set **Datapoints to alarm** to `1` out of `1`, and **Missing data treatment** to treat
   missing data as **good (not breaching)**.
8. Choose **Next**.
9. Under **Notification**, choose **In alarm**, then the existing topic `cloudguard-alarms-<stage>`. Choose **Next**.
10. For the name, enter `cloudguard-<stage>-api-5xx`. Choose **Next**, check the summary, then choose **Create alarm**.

> 📸 **Screenshot S-6.2a: the metric selection (steps 3 and 4) with the `5xx` metric ticked**
> Save as `images/6-2a-select-5xx-metric.png`, then replace this line with `![Select 5xx metric](images/6-2a-select-5xx-metric.png)`

> 📸 **Screenshot S-6.2b: the conditions and additional configuration (steps 6 and 7)**
> Save as `images/6-2b-alarm-conditions.png`, then replace this line with `![Alarm conditions](images/6-2b-alarm-conditions.png)`

> 📸 **Screenshot S-6.2c: the alarm summary just before you choose **Create alarm****
> Save as `images/6-2c-alarm-summary.png`, then replace this line with `![Alarm summary](images/6-2c-alarm-summary.png)`

### 6.3 Create the other three alarms

Do 6.2 again with these values. The condition is always **Static** and **Greater/Equal**, missing data is always **good**,
and the topic is always the same.

| Alarm name | Metric (lines 3 and 4) | Statistic | Period | Threshold | Datapoints |
|---|---|---|---|---|---|
| `cloudguard-<stage>-api-latency` | **ApiGateway** → ApiId and Stage → `Latency` | `p95` | 1 minute | `5000` | 3 out of 5 |
| `cloudguard-<stage>-lambda-errors` | **Lambda** → **Across All Functions** → `Errors` | Sum | 5 minutes | `1` | 1 out of 1 |
| `cloudguard-<stage>-lambda-throttles` | **Lambda** → **Across All Functions** → `Throttles` | Sum | 5 minutes | `1` | 1 out of 1 |

- **The 5xx alarm matters most.** When something goes wrong, the app replies with a 500 error, so Lambda thinks the call
  succeeded. The Lambda alarms only catch timeouts, running out of memory and functions that fail to start.
- **Across All Functions** covers every function in this account and region, including the other stage and other projects. If that
  causes false alarms, ask your team lead. The 5xx alarm also catches failed and throttled functions in this API.

**You should see** all four alarms as **OK** after a few minutes. **Insufficient data** is normal at first.

> 📸 **Screenshot S-6.3: the CloudWatch **All alarms** list showing all four alarms**
> Save as `images/6-3-all-alarms.png`, then replace this line with `![All alarms](images/6-3-all-alarms.png)`

**Step 6 checklist**

- [ ] The email subscription is **Confirmed**
- [ ] All four alarms exist and send to the topic

---

## 7. Check the setup

### 7.1 Run the check script

In your terminal, in the repository folder:

```bash
python scripts/verify_aws.py --region us-east-1 --table CloudGuardAdvisor-<stage> \
  --user-pool-id <user-pool-id> --client-id <client-id> \
  --function-prefix cloudguard-api-<stage> --api-id <api-id>
```

It only reads; it never changes anything. It checks the table, the Cognito groups and app client, the six stage settings, all 23
functions, and that every route goes to the right function and has the authorizer.

**You should see** `All checks passed` on the last line. Fix every `FAIL` line and run it again:

> 📸 **Screenshot S-7.1: the output of `verify_aws.py` ending in `All checks passed`**
> Save as `images/7-1-verify-aws-passed.png`, then replace this line with `![verify_aws passed](images/7-1-verify-aws-passed.png)`

| If it says | Do this |
|---|---|
| `table ... not found` | Step 1, or the wrong region |
| `group ... exists` (FAIL) | 2.6 |
| `app client has no secret` or `allows SRP sign-in` (FAIL) | 2.5 |
| `/cloudguard/... exists` (FAIL), or a value that isn't the expected one | [Stage settings](#stage-settings-do-this-once), then restart the functions (4.3) |
| `function not found` | 4.1. Check the spelling and the region. |
| `handler is ...`, `runtime is ...`, `timeout is ...` or `SSM_PARAMETER_PATH is ...` | 4.1, for the function it names |
| `... is set on the function and overrides Parameter Store` | Delete that environment variable from the function |
| `route ... exists` (FAIL) | 5.2 |
| `route ... requires the JWT authorizer` | **Fix this first.** 5.4 |
| `route ... invokes ... (expected ...)` | 5.3. The route is connected to the wrong function. |
| `route ... isn't an endpoint of this API` | Delete that route |
| `alias live not found` (with `--alias live`) | [Every function has a live alias](#every-function-has-a-live-alias) |
| `alias live points at $LATEST` | Point the alias at a published version |
| `alias live still sends part of its traffic` | A release stopped during its canary. Run the pipeline again. |
| `authorizer ... issuer` or `audience` | 5.4. Compare the issuer URL and audience with your values sheet. |

Once the routes go through the `live` alias ([lesson 15](pipeline-tutorial-deploy.md#lesson-15-versions-and-a-live-alias)), add
`--alias live` to the command. Then it also checks that every function has the alias, and that every route calls it.

It doesn't check the IAM roles, CORS in API Gateway, log groups or alarms. Use the checklists for those. Run it again after
any change in the console.

### 7.2 Check your user account

You created your own `Admin` account in [2.7](#27-create-user-accounts). In the Cognito console, open your user pool, then
**Users**, and open your account.

**You should see** `Admin` under **Group memberships**. If the invitation is more than 7 days old and you haven't signed in
yet, choose **Actions**, then **Resend invitation**.

> 📸 **Screenshot S-7.2: your user account page showing `Admin` under **Group memberships** and status `Confirmed`** (blur the email address)
> Save as `images/7-2-admin-account.png`, then replace this line with `![Admin account](images/7-2-admin-account.png)`

Create accounts for the people who will test the stage now, the same way (2.7).

### 7.3 Load the sample data

Until the app can read real AWS accounts, it uses a made-up set of 18 resources. Ask your team lead before doing this in `prod`.

```bash
python scripts/seed.py --region us-east-1 --table CloudGuardAdvisor-<stage> --generate-findings
```

**You should see** `Loaded 18 resources into CloudGuardAdvisor-<stage>`.

> 📸 **Screenshot S-7.3: the output of `seed.py` showing `Loaded 18 resources`**
> Save as `images/7-3-seed-output.png`, then replace this line with `![Seed output](images/7-3-seed-output.png)`

### 7.4 Try it for real

If the web app is ready, sign in with your account. You should see the dashboard with data. If it isn't ready yet, use the
Postman request from 5.7 and change the path to `/dashboard/summary`. **You should see** `200`, with costs and finding counts
that aren't all zero.

> 📸 **Screenshot S-7.4: the web app dashboard with data, or the Postman `/dashboard/summary` response showing `200`**
> Save as `images/7-4-dashboard-check.png`, then replace this line with `![Dashboard check](images/7-4-dashboard-check.png)`

If something fails, note the time and the `requestId` in the error, then search for that ID in the log group of the function
that handled the request.

**Step 7 checklist**

- [ ] `verify_aws.py` says `All checks passed`
- [ ] Your account is in `Admin`, and testers have accounts
- [ ] The sample data is loaded
- [ ] You have sent the developers the [hand-back](#hand-back) values

---

## 8. Deployment pipeline

> **Not needed for the first setup.** Finish steps 0 to 7 for `dev` first. Then write the pipeline by following
> [part 2 of the tutorial](pipeline-tutorial-deploy.md), lessons 8 to 16. This section is the reference for those lessons.

After the first setup, releases should go through a pipeline, not through console uploads. Use GitHub Actions. You
wrote the migration part in the [pipeline tutorial](pipeline-tutorial.md). The build and code deployment below come next.

### Why a pipeline

Building `dev` by hand was the right way to learn it. It's the wrong way to release code every week. Here is what one
release of CloudGuard involves:

1. Get the latest code and run the tests.
2. Build the zip, with the Linux packages (0.5).
3. Run any new migration on the table, **before** the new code goes out.
4. Upload the zip to all 23 functions.
5. Run `verify_aws.py`, then try `/health` and `/me`.
6. Do it all again for `prod`, with **exactly the same zip**.

That's 46 uploads per release, and each step is a chance for a mistake that nobody sees straight away:

| By hand, someone... | What happens | The pipeline instead |
|---|---|---|
| skips the tests, because "it's a small change" | A bug that a test would have caught reaches users | Runs the tests on every pull request. A red test stops the release. |
| builds on a Mac and forgets `--platform` | Every function fails with `Unable to import module` | Builds the same way, on Linux, every time |
| uploads the code before running its migration | Endpoints fail because the table isn't ready for them | Lets the deploy job start only after the migration job succeeds (`needs`) |
| updates 22 functions and forgets one | One endpoint runs old code, and it may be weeks before anyone notices | Loops over the list in `app/functions.py`, so function 24 is included without anyone remembering it |
| builds the zip again for `prod` | `prod` gets a package version that was never tested in `dev` | Builds once, keeps the zip, and releases that same zip to both |
| can't say what's running | "Who released what, and when?" has no answer | Logs every run with the commit, the person and the time. Each Lambda version records its commit. |
| has rights to change `prod` functions | A mistake, or a stolen laptop, can break `prod` | Uses a deploy role that only it can use. It can update code in one stage, and can't delete anything. |
| has to work out what the last good version was | Rolling back is slow and stressful | Re-runs the last good run, or, with a canary, rolls back on its own |
| is the only one who knows the steps | No releases while they're on holiday | Lets anyone who can merge release, because the steps are written down in the workflow file and reviewed like code |

There's one more benefit: the workflow file *is* the release process. A new team member reads one file instead of asking around,
and a change to the process goes through a pull request like any other change.

**What stays in the console, and why.** The roles, the API, Cognito, the alarms and the stage settings change rarely, and
each change needs a person's judgement. You build them once, and `verify_aws.py` checks them on every release. The code
changes several times a week and must go out the same way every time, so the pipeline does it. A rule of thumb: if you do
something more than twice, and it must be done exactly the same way each time, automate it.

**Going further.** The console parts are still done by hand. If `dev` were deleted, rebuilding it would take this whole
guide again. *Infrastructure as code* (tools such as Terraform, AWS CloudFormation or the AWS CDK) applies the same idea to
the infrastructure itself: you describe it in files, review changes in pull requests, and a pipeline builds it. That's a
later step for this team, but now you know which problem it solves.

**Think about it:** a teammate says, "I only changed one function. It's quicker to upload it to `prod` in the console." What
could go wrong?

<details><summary>Answer</summary>

Almost every row in the table. The zip may not be what was tested, or even what's on `main`. The tests and the migration may
have been skipped. Nobody can see that it happened, so the next pipeline release silently overwrites it, or someone loses an
afternoon working out why `prod` behaves differently from `main`. Then there's the access itself: it means a person can change
`prod` without review. It's quicker once, and costs far more later.

</details>

### What it must do

Trigger it on every merge to the main branch. A manual run of an older build is how you roll back (see below).

When you build the code deployment, add it as jobs in the same workflow file, with each stage's deploy job set to
`needs` that stage's migration job, and remove the `paths` filter from `push`. In a separate workflow, new code could go live
before the migration it depends on.

| Stage | Runs | Stop the release if |
|---|---|---|
| 1. Test | Python 3.12: `pip install -r requirements-dev.txt`, then `pytest` | any test fails |
| 2. Build | The zip commands in the README's [Build the code zip](../README.md#build-the-code-zip) section, for the Lambda's architecture. Keep `cloudguard-api.zip` as a build artifact. | the build fails |
| 3. Deploy to `dev` | The deploy steps below, with `<stage>` = `dev` | any step fails |
| 4. Approval | A person starts the `prod` run by hand. GitHub's approval step (*required reviewers*) isn't available for private repositories on the Free plan. | not agreed |
| 5. Deploy to `prod` | The **same zip** as stage 3, with `<stage>` = `prod` | any step fails |

Deploy steps for one environment, **in this order**:

```bash
set -euo pipefail   # stop at the first failure, including inside the loops

# a. schema first: this stage's job in the Database migrations workflow must have succeeded

pip install -r requirements.txt

# b. new code, on every function: upload, publish a version, then move the live alias
functions=$(python scripts/list_functions.py --prefix cloudguard-api-<stage> --names)
for fn in $functions; do
  aws lambda update-function-code --region us-east-1 --function-name "$fn" \
    --zip-file fileb://cloudguard-api.zip --query FunctionName --output text
done
declare -A version
for fn in $functions; do
  aws lambda wait function-updated-v2 --region us-east-1 --function-name "$fn"
  version[$fn]=$(aws lambda publish-version --region us-east-1 --function-name "$fn" \
    --description "<commit id>" --query Version --output text)
done
for fn in $functions; do
  aws lambda update-alias --region us-east-1 --function-name "$fn" --name live \
    --function-version "${version[$fn]}" --query FunctionVersion --output text
done

# c. the environment still matches what the code expects
python scripts/verify_aws.py --region us-east-1 --table CloudGuardAdvisor-<stage> \
  --user-pool-id <user-pool-id> --client-id <client-id> \
  --function-prefix cloudguard-api-<stage> --api-id <api-id> --alias live

# d. smoke test
curl -fsS https://<api-id>.execute-api.us-east-1.amazonaws.com/health
test "$(curl -s -o /dev/null -w '%{http_code}' https://<api-id>.execute-api.us-east-1.amazonaws.com/me)" = 401
```

Store the region (`us-east-1`), `<user-pool-id>`, `<client-id>` and `<api-id>` as per-environment pipeline settings. None of
them are secrets.

> 📸 **Screenshot S-8.1: the GitHub Actions workflow run showing the test, build, migrate and deploy jobs** (once your pipeline exists)
> Save as `images/8-1-pipeline-run.png`, then replace this line with `![Pipeline run](images/8-1-pipeline-run.png)`

API Gateway calls each function's `live` alias, so users get the new code only when the aliases move. Moving 23 aliases
takes seconds, but for that short time some endpoints run the new code and others the old. If the loop fails partway, run
the deploy again: it is safe to repeat. If it can't be fixed quickly, roll back.

The pipeline in [lesson 16](pipeline-tutorial-deploy.md#lesson-16-canary-release) goes one step further. Before moving each alias, it sends 10% of
requests to the new version (a **canary**), watches the `api-5xx` and `lambda-errors` alarms, and moves every alias back if
they go off or if step c or d fails.

The pipeline updates the functions' **code only**. The stage settings, environment variables, the handlers, the role, the API
and Cognito stay under your control in the console. If a release needs one of those changed, the developers
will say so in the release notes. A release that adds an endpoint needs a new function and route first. Make the change before the deploy runs, then let `verify_aws.py` confirm it.

### Every function has a live alias

After [lesson 15](pipeline-tutorial-deploy.md#lesson-15-versions-and-a-live-alias), API Gateway calls each function's `live` alias, never
the function itself. So a new function needs two more things after 4.1:

1. On its **Versions** tab, choose **Publish new version**, with the description `first version`.
2. On its **Aliases** tab, choose **Create alias**. Name it `live`, and point it at version `1`.

> 📸 **Screenshot S-8.2: a function's **Aliases** tab showing the `live` alias pointing at a published version**
> Save as `images/8-2-live-alias.png`, then replace this line with `![Live alias](images/8-2-live-alias.png)`

In 5.3, enter the function's ARN with `:live` at the end:
`arn:aws:lambda:us-east-1:447862603891:function:cloudguard-api-<stage>-<name>:live`. If calls give `Internal Server Error`,
check the permission on the alias, as in lesson 15, part D.

Don't delete a version that an alias points at. Delete older versions every month, keeping the last five, because each one
keeps a 26 MB copy of the code and the account has 75 GB for code in each region.

### Pipeline permissions

Migrations have their own role (step 1.3). For the code deployment, create a second role per stage,
`cloudguard-deploy-<stage>-role`, with the same trust policy and the policy below, named `cloudguard-deploy-<stage>`. Don't use an IAM user with access keys. Fill in `<stage>`, `<user-pool-id>` and `<api-id>` (the region and account are already filled in):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "VerifyTable",
      "Effect": "Allow",
      "Action": ["dynamodb:DescribeTable", "dynamodb:DescribeContinuousBackups", "dynamodb:Query"],
      "Resource": "arn:aws:dynamodb:us-east-1:447862603891:table/CloudGuardAdvisor-<stage>"
    },
    {
      "Sid": "DeployCode",
      "Effect": "Allow",
      "Action": ["lambda:UpdateFunctionCode", "lambda:GetFunction", "lambda:GetFunctionConfiguration",
                 "lambda:PublishVersion", "lambda:GetAlias", "lambda:UpdateAlias"],
      "Resource": "arn:aws:lambda:us-east-1:447862603891:function:cloudguard-api-<stage>-*"
    },
    {
      "Sid": "ReadAlarms",
      "Effect": "Allow",
      "Action": "cloudwatch:DescribeAlarms",
      "Resource": "*"
    },
    {
      "Sid": "VerifySettings",
      "Effect": "Allow",
      "Action": "ssm:GetParametersByPath",
      "Resource": "arn:aws:ssm:us-east-1:447862603891:parameter/cloudguard/<stage>"
    },
    {
      "Sid": "VerifyCognito",
      "Effect": "Allow",
      "Action": ["cognito-idp:ListGroups", "cognito-idp:DescribeUserPoolClient"],
      "Resource": "arn:aws:cognito-idp:us-east-1:447862603891:userpool/<user-pool-id>"
    },
    {
      "Sid": "VerifyApi",
      "Effect": "Allow",
      "Action": "apigateway:GET",
      "Resource": ["arn:aws:apigateway:us-east-1::/apis/<api-id>",
                   "arn:aws:apigateway:us-east-1::/apis/<api-id>/*"]
    }
  ]
}
```

The role can publish versions and move aliases, but not create or delete them: a person does that in the console. The
`ReadAlarms` statement only reads alarm states, which is why it can use `*`. The test and build stages need no AWS access.

> 📸 **Screenshot S-8.3: the deploy role `cloudguard-deploy-<stage>-role` showing its attached policy**
> Save as `images/8-3-deploy-role.png`, then replace this line with `![Deploy role](images/8-3-deploy-role.png)`

### Rolling back

- **Code:** when the canary's alarms, the checks or the smoke test fail, the pipeline moves every alias back on its own. For
  a bad release that got through, run the deploy stage again with the zip from the last good build, then revert the bad change on `main`
  ([lesson 13](pipeline-tutorial-deploy.md#lesson-13-roll-back)). Keep build artifacts for at
  least as long as you'd want to roll back, for example 30 days.
- **Schema:** migrations only move forward and are written so that older code keeps working on the new
  schema. Don't undo a migration by hand. If one has to be reversed, the developers will write a new migration for it.

### Check it

After the first pipeline run to each environment, confirm that the migration job is green and that
`verify_aws.py` passes in the pipeline log.

## Hand back

Send the developers:

- the API URL: `https://<api-id>.execute-api.us-east-1.amazonaws.com`
- the user pool ID and app client ID, which the frontend needs for sign-in
- the region and the Lambda architecture
- the output of `verify_aws.py`
- confirmation that the **Database migrations** workflow is green for the stage
