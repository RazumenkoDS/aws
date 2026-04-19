# commands.md (Execution Log)

## 0) Environment and Preflight

```powershell
git config --get credential.helper
echo "protocol=https`nhost=github.com" | git credential-manager erase

git clone https://github.com/mobile-os-dku-cis-mse/01-s3-static-web-hosting-RazumenkoDS.git

aws configure
aws sts get-caller-identity --output table

aws sts get-caller-identity
aws configure get region
date
```
**Key output:**
  - `manager`
  - Git clone initially failed with `Invalid username or token...`
  - `aws sts get-caller-identity` returned the expected AWS Account ID.
  - `aws configure get region` returned `us-east-1`.
**Interpretation:** Git authentication and AWS CLI authentication were validated before deployment work started

## 1) Build Artifact
```bash
cd "/c/Users/user/OneDrive - ITMO UNIVERSITY/Документы/GitHub/Dankook/01-s3-static-web-hosting-RazumenkoDS/toy-example"  
bash scripts/build.sh  
ls -la dist  
find dist -type f
```
**Key output:**
* `Build completed: /c/Users/user/OneDrive - ITMO UNIVERSITY/Документы/GitHub/Dankook/01-s3-static-web-hosting-RazumenkoDS/toy-example/dist`
- The `dist` directory contained:
    - `app.js`
    - `error.html`
    - `index.html`
    - `styles.css`
**Interpretation:**
* The static website artifact was built successfully from the source files
* The generated `dist` directory is ready for deployment to Amazon S3

## 2) Runtime Variables
```bash
export AWS_REGION="us-east-1"
export BUCKET_NAME="ccaws-a1-<student-id>-$(date +%s)"
echo "$AWS_REGION"
echo "$BUCKET_NAME"
```
**Key output:**
    - `AWS_REGION` was set to `us-east-1`
    - `BUCKET_NAME` was generated successfully and included the student ID 32249365 plus a timestamp suffix 1774784147
**Interpretation:**
    - Runtime variables were initialized successfully
    - The generated bucket name was globally unique and ready to be used by the deployment script

## 3) Deploy
```bash
bash scripts/deploy-s3.sh
```
**Key output:**
* Bucket exists: ccaws-a1-32249365-1774784147
* upload: dist\error.html to s3://ccaws-a1-32249365-1774784147/error.html
* upload: dist\app.js to s3://ccaws-a1-32249365-1774784147/app.js
* upload: dist\styles.css to s3://ccaws-a1-32249365-1774784147/styles.css
* upload: dist\index.html to s3://ccaws-a1-32249365-1774784147/index.html
* Deployment completed
* Website endpoint: http://ccaws-a1-32249365-1774784147.s3-website.us-east-1.amazonaws.com

**Interpretation:**
  - The deployment script successfully uploaded the built static website files from the `dist` directory to the S3 bucket
  - The bucket was configured for static website hosting, and a website endpoint was produced for browser testing

## 4) Verify
````bash
bash scripts/verify-s3.sh
````
**or**
````bash
$ aws s3api get-bucket-website --bucket "$BUCKET_NAME"
$ aws s3api get-bucket-policy --bucket "$BUCKET_NAME"
$ aws s3api list-object-versions --bucket "$BUCKET_NAME"
$ aws s3api get-public-access-block --bucket "$BUCKET_NAME"
````
The final bucket policy in `toy-example/bucket-policy.json`
````bash
aws s3api put-bucket-policy --bucket "$BUCKET_NAME" --policy file://bucket-policy.json
$ cat bucket-policy.json
````

**Key output:**
- `get-bucket-website` returned:
    - `IndexDocument.Suffix = index.html`
    - `ErrorDocument.Key = error.html`
- `get-bucket-policy` returned a policy with:
    - `Action = s3:GetObject`
    - `Resource = arn:aws:s3:::ccaws-a1-32249365-1774784147/*`
- `list-object-versions` returned object versions for:
    - `app.js`
    - `error.html`
    - `index.html`
    - `styles.css`
- `get-public-access-block` returned:
    - `BlockPublicAcls = false`
    - `IgnorePublicAcls = false`
    - `BlockPublicPolicy = false`
    -   `RestrictPublicBuckets = false`
- `cat bucket-policy.json` confirmed the final policy content preserved in the repository.
**Interpretation:**
- Static website hosting was configured correctly with `index.html` and `error.html`
- The bucket policy followed least privilege by allowing only `s3:GetObject`
- Versioning was enabled and object versions were recorded successfully
- Public access block settings were configured to allow the public website policy to function
- The final bucket policy was preserved in `toy-example/bucket-policy.json`
## 5) Browser Test
**Endpoint URL:** [`http://ccaws-a1-32249365-1774784147.s3-website-us-east-1.amazonaws.com`  ](http://ccaws-a1-32249365-1774784147.s3-website-us-east-1.amazonaws.com/)
**Error page URL:** http://ccaws-a1-32249365-1774784147.s3-website-us-east-1.amazonaws.com/not-found.html
**Test timestamp (KST):** `2026-03-29 22:27`

**Result:**  
* The index page loaded successfully in the browser.  
- The full website URL was visible in the browser address bar.  
- The error page also loaded correctly when a non-existent path was requested.
## 6) Failure and Recovery
### Case 1: GitHub authentication failure
- **Symptom:** Repository clone failed.
- **Error message:** `Invalid username or token. Password authentication is not supported for Git operations
- **Root cause:** Outdated credentials were cached in Git Credential Manager.
- **Fix command:** Removed the saved GitHub credentials and authenticated again.
- **Verification:** The repository was cloned successfully afterward.
```powershell
# paste command
git clone https://github.com/mobile-os-dku-cis-mse/01-s3-static-web-hosting-RazumenkoDS.git
Cloning into '01-s3-static-web-hosting-RazumenkoDS'...
remote: Invalid username or token. Password authentication is not supported for Git operations.

PS C:\Users\user> git config --get credential.helper
manager
PS C:\Users\user> echo "protocol=https`nhost=github.com" | git credential-manager erase
```

### Case 2: AWS CLI credentials missing
- **Symptom:** AWS CLI commands failed before S3 work started.
- **Error message:** `NoCredentials: Unable to locate credentials.`
- **Root cause:** AWS Academy temporary credentials had not yet been configured in the CLI.
- **Fix command:** Ran `aws configure` and entered the Access Key ID, Secret Access Key, Session Token, region, and output format.
- **Verification:** `aws sts get-caller-identity` returned the authenticated AWS account information.
```powershell
aws sts get-caller-identity
aws: [ERROR]: An error occurred (NoCredentials): Unable to locate credentials. You can configure credentials by running "aws login".
```

### Case 3: Deployment script failed while applying the bucket policy
- **Symptom:** The deployment script failed when trying to apply the S3 bucket policy during static website deployment.
- **Error message:** 
````bash
Bucket not found. Attempting to create: ccaws-a1-32249365-1774784147
{
    "Location": "/ccaws-a1-32249365-1774784147",
    "BucketArn": "arn:aws:s3:::ccaws-a1-32249365-1774784147"
}

aws: [ERROR]: An error occurred (ParamValidation): Error parsing parameter '--policy': Unable to load paramfile file:///c/Users/user/OneDrive - ITMO UNIVERSITY/▒▒▒▒▒▒▒▒▒/GitHub/Dankook/01-s3-static-web-hosting-RazumenkoDS/toy-example/bucket-policy.json: [Errno 2] No such file or directory: '/c/Users/user/OneDrive - ITMO UNIVERSITY/▒▒▒▒▒▒▒▒▒/GitHub/Dankook/01-s3-static-web-hosting-RazumenkoDS/toy-example/bucket-policy.json'
Failed to apply bucket policy.
If error mentions BlockPublicPolicy, run put-public-access-block first.
````
- **Root cause:** The deploy script deploy-s3.sh passed the bucket policy file to AWS CLI using a `file://` path generated from a Git Bash-style path. On Windows, this path was not resolved correctly by AWS CLI. The non-ASCII folder name with Cyrillic (Russian letters) in the working directory also increased the risk of path parsing issues.
- **Fix command:**
The script was changed to pass the JSON policy content directly to `aws s3api put-bucket-policy` instead of relying on the problematic `file://` path.
```bash
--policy "$(tr -d '\n' < "${POLICY_FILE}")"; then
```
- **Verification command:**
```bash
# scripts/deploy-s3.sh
```
- **Final status:** After modifying the script, the deployment completed successfully and the files were uploaded to the S3 bucket. The website endpoint was generated successfully.
