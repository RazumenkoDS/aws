# Assignment 1 Report: S3 Static Website Hosting

## 2) Objective and Scope
**Objective**: Deploy a simple static website using Amazon S3 and make it publicly accessible through the S3 static website hosting endpoint.  
**Scope (what was implemented):**  
1. built the static website artifact from the provided `toy-example`  
2. configured AWS CLI and used the target region `us-east-1`  
3. generated a unique S3 bucket name  
4. deployed the built artifact to Amazon S3  
5. configured static website hosting with `index.html` and `error.html`  
6. applied a least-privilege public read bucket policy using only `s3:GetObject`  
7. enabled versioning and verified object versions  
8. recorded CLI evidence and one failure/recovery case  
**Out of scope:**  
- CloudFront  
- Route 53  
- HTTPS/TLS  
- custom domain name  
- server-side application logic  
- advanced IAM redesign

## 3) Architecture Summary
**Bucket name:** `ccaws-a1-32249365-1774784147`  
**Endpoint URL:** [`http://ccaws-a1-32249365-1774784147.s3-website-us-east-1.amazonaws.com`  ](http://ccaws-a1-32249365-1774784147.s3-website-us-east-1.amazonaws.com/)
**Static files deployed:** `index.html`, `error.html`, `styles.css`, `app.js`  
**Access model (public website read policy):** public object read through a least-privilege bucket policy allowing only `s3:GetObject` on `arn:aws:s3:::ccaws-a1-32249365-1774784147/*`
## 4) Implementation Steps (What and Why)
### 0. Git Repository Setup
**Why this step is required:** this step was required to obtain the assignment repository and its starter files
#### 0.1 Initial clone attempt failed
I first attempted to clone the GitHub Classroom repository, but the operation failed because Git was using invalid stored credentials.

```powershell
PS C:\Users\user\OneDrive - ITMO UNIVERSITY\Документы\GitHub\Dankook\01> git clone https://github.com/mobile-os-dku-cis-mse/01-s3-static-web-hosting-RazumenkoDS.git
Cloning into '01-s3-static-web-hosting-RazumenkoDS'...
remote: Invalid username or token. Password authentication is not supported for Git operations.
fatal: Authentication failed for 'https://github.com/mobile-os-dku-cis-mse/01-s3-static-web-hosting-RazumenkoDS.git/'
```
#### 0.2 Fixed the authentication problem
To fix the problem, I checked the configured credential helper and cleared the old GitHub credentials stored in Git Credential Manager.
```powershell
PS C:\Users\user> git config --get credential.helper
manager
PS C:\Users\user> echo "protocol=https`nhost=github.com" | git credential-manager erase
```
**Why:**   The previous GitHub credentials were outdated or invalid, so they had to be removed before a successful authentication could be performed.
#### 0.3 Successful clone
After clearing the old credentials and signing in again, I successfully cloned the repository.
```powershell
PS C:\Users\user\OneDrive - ITMO UNIVERSITY\Документы\GitHub\Dankook> git clone https://github.com/mobile-os-dku-cis-mse/01-s3-static-web-hosting-RazumenkoDS.git
Cloning into '01-s3-static-web-hosting-RazumenkoDS'...
remote: Enumerating objects: 25, done.
remote: Counting objects: 100% (25/25), done.
remote: Compressing objects: 100% (21/21), done.
remote: Total 25 (delta 5), reused 21 (delta 3), pack-reused 0 (from 0)
Receiving objects: 100% (25/25), 10.74 KiB | 10.74 MiB/s, done.
Resolving deltas: 100% (5/5), done.
```
#### 0.4 Adjusted the folder structure
I then adjusted the folder structure by adding directories for screenshots and website files in order to keep the repository organized.
```powershell
PS C:\Users\user\OneDrive - ITMO UNIVERSITY\Документы\GitHub\Dankook\01-s3-static-web-hosting-RazumenkoDS> Get-ChildItem "C:\Users\user\OneDrive - ITMO UNIVERSITY\Документы\GitHub\Dankook\01-s3-static-web-hosting-RazumenkoDS" | Select-Object Name

Name
----
screenshots
templates
toy-example
.gitignore
commands.md
README.md
report.md
```

### 1. AWS Configuration
**Why this step is required:** This step proves that the CLI is authenticated correctly and that all subsequent S3 operations will run in the intended AWS account and region
#### 1.1 Web
I obtained temporary AWS Academy credentials in the web console
```` bash
cat .aws/credentials
````

#### 1.2 CLI
I copied the temporary AWS Academy credentials from the web console and configured AWS CLI on my laptop
```powershell
PS C:\WINDOWS\System32> aws configure
AWS Access Key ID [None]: 
AWS Secret Access Key [None]: 
AWS Session Token [None]: 
Default region name [None]: us-east-1
Default output format [None]: json
PS C:\WINDOWS\System32> aws sts get-caller-identity --output table
```


### 2. Build Artifact Preparation  
**Why this step is required:**  Before deployment, the static website files had to be assembled into a reproducible deployable artifact.  
**Command evidence reference:** 
```bash
bash scripts/build.sh  
ls -la dist  
find dist -type f
```
I built the website artifact using the provided `toy-example` structure in Git Bash on Windows. The build completed successfully and generated the `dist` directory containing `index.html`, `error.html`, `styles.css`, and `app.js`. This confirmed that the site files were prepared in a reproducible form for the subsequent S3 deployment step.
![Build artifact creation](screenshots/start-build.sh.png)

### 3. S3 Deployment and Configuration

#### 3.1 Bucket creation/check  
**Why this step is required:** The static site must be hosted in a uniquely named S3 bucket located in the target AWS region

**Command evidence reference:** 
`commands.md` → `## 2) Runtime Variables`, `## 3) Deploy`  

I set `AWS_REGION=us-east-1` and generated a unique bucket name using my student ID and a timestamp. During deployment, the script checked whether the bucket already existed and then used the bucket `ccaws-a1-32249365-1774784147` for the final deployment.
![Export Variables.sh](screenshots/runtime-var.png)


#### 3.2 Static website configuration (`index.html`, `error.html`)
**Why this step is required:**  S3 static website hosting must be configured with both an index document and an error document.  

**Command evidence reference:** 
````bash
bash scripts/verify-s3.sh
````
**or**
````bash
$ aws s3api get-bucket-website --bucket "$BUCKET_NAME"
{
    "IndexDocument": {
        "Suffix": "index.html"
    },
    "ErrorDocument": {
        "Key": "error.html"
    }
}
````

The deployment script configured static website hosting for the bucket and set `index.html` as the index document and `error.html` as the error document. CLI verification later confirmed that both settings were applied correctl
![Static website configuration](screenshots/static-web-config.png)
![Static website configuration by command](screenshots/static-web-config-manually.png)

#### 3.3 Public access block configuration
**Why this step is required for website mode:**  The bucket-level public access block settings must allow the public read website policy to work correctly.  

**Command evidence reference**: 
````bash
bash scripts/verify-s3.sh
````
**or**
````bash
$ aws s3api get-public-access-block --bucket "$BUCKET_NAME"
{
    "PublicAccessBlockConfiguration": {
        "BlockPublicAcls": false,
        "IgnorePublicAcls": false,
        "BlockPublicPolicy": false,
        "RestrictPublicBuckets": false
    }
}
````

The deployment script updated the bucket-level public access block configuration. CLI verification showed that `BlockPublicAcls`, `IgnorePublicAcls`, `BlockPublicPolicy`, and `RestrictPublicBuckets` were all set to `false`, which allowed the public website policy to work correctly..
![Public access block configuration](screenshots/pub-acc-block-config.png)

![Public access block configuration by command](screenshots/pub-acc-block-config-manually.png)
#### 3.4 Bucket policy application (`s3:GetObject`)
**Command evidence reference:** 
````bash
bash scripts/verify-s3.sh
````
**or**
````bash
$ aws s3api get-bucket-policy --bucket "$BUCKET_NAME"
{
    "Policy": "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Sid\":\"AllowPublicReadForStaticSite\",\"Effect\":\"Allow\",\"Principal\":\"*\",\"Action\":\"s3:GetObject\",\"Resource\":\"arn:aws:s3:::ccaws-a1-32249365-1774784147/*\"}]}"
}
````

**Policy scope justification (least privilege):**  The minimum permission required for a public static website is object read access only.  

A bucket policy was applied to allow public access only for `s3:GetObject` on objects inside the bucket. CLI verification confirmed that the policy did not grant broader wildcard administrative permissions. The final policy content was also preserved in `toy-example/bucket-policy.json`.
![Bucket policy application](screenshots/bucket-policy-app.png)
![Bucket policy application by command](screenshots/bucket-policy-app-manually.png)
#### 3.5 Versioning enablement
**Why this step is required:**  Versioning preserves object history and is explicitly required by the assignment.  

**Command evidence reference:** 
````bash
bash scripts/verify-s3.sh
````
**or**
````bash
$ aws s3api list-object-versions --bucket "$BUCKET_NAME"
{
    "Versions": [
        {
            "ETag": "\"b4b75ce1bc26ec8b83b4811cf1beef01\"",
            "ChecksumAlgorithm": [
                "CRC64NVME"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 346,
            "StorageClass": "STANDARD",
            "Key": "app.js",
            "VersionId": "l9pBCThFIVKobItgvS6k_W1T25LmfbJF",
            "IsLatest": true,
            "LastModified": "2026-03-29T11:59:55+00:00",
            "Owner": {
                "ID": "6aa9c6dedf605d7690fc2465b1fa4ead04a9a44fb71d7402544282935d0dcaa5"
            }
        },
        {
            "ETag": "\"f4c672ee40130a98e28296d0269c8864\"",
            "ChecksumAlgorithm": [
                "CRC64NVME"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 509,
            "StorageClass": "STANDARD",
            "Key": "error.html",
            "VersionId": "02tVEp8v68cvjb88he89iSuyHdsfPq33",
            "IsLatest": true,
            "LastModified": "2026-03-29T11:59:54+00:00",
            "Owner": {
                "ID": "6aa9c6dedf605d7690fc2465b1fa4ead04a9a44fb71d7402544282935d0dcaa5"
            }
        },
        {
            "ETag": "\"ebfaa771b9bfc4297b1b48c72cf70377\"",
            "ChecksumAlgorithm": [
                "CRC64NVME"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 1061,
            "StorageClass": "STANDARD",
            "Key": "index.html",
            "VersionId": "FOZslSJOk.nekDNhxceTdobh8GV07xCx",
            "IsLatest": true,
            "LastModified": "2026-03-29T11:59:55+00:00",
            "Owner": {
                "ID": "6aa9c6dedf605d7690fc2465b1fa4ead04a9a44fb71d7402544282935d0dcaa5"
            }
        },
        {
            "ETag": "\"116a742cac5ac1bf64a6bf77b80f3a63\"",
            "ChecksumAlgorithm": [
                "CRC64NVME"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 784,
            "StorageClass": "STANDARD",
            "Key": "styles.css",
            "VersionId": "bjOrsIoh23Nb4kR5JJWFj1QNoYOLzt2L",
            "IsLatest": true,
            "LastModified": "2026-03-29T11:59:55+00:00",
            "Owner": {
                "ID": "6aa9c6dedf605d7690fc2465b1fa4ead04a9a44fb71d7402544282935d0dcaa5"
            }
        }
    ],
    "RequestCharged": null,
    "Prefix": ""
}
````


The deployment script enabled bucket versioning. CLI verification confirmed that version entries existed for `app.js`, `error.html`, `index.html`, and `styles.css`.
![Versioning](screenshots/ver-manually.png)

#### 3.6 Upload/sync
**Command evidence reference:** 
```bash
bash scripts/deploy-s3.sh
```

**Validation summary:**  The generated artifact from `dist` was uploaded successfully to the target bucket.  

The deployment script synchronized the contents of the `dist` directory to the S3 bucket. The uploaded files included `index.html`, `error.html`, `styles.css`, and `app.js`. The script also returned the website endpoint for browser-based validation.
![Start deploy-s3.sh](screenshots/deploy-s3.sh-success.png)

#### 3.7 Verify
**Command evidence reference:** 
````bash
bash scripts/verify-s3.sh

aws s3api put-bucket-policy --bucket "$BUCKET_NAME" --policy file://bucket-policy.json
$ cat bucket-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicReadForStaticSite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::ccaws-a1-32249365-1774784147/*"
    }
  ]
}
````
**Validation summary:** CLI verification confirmed the bucket website configuration, least-privilege policy, object versions, public access block state, and final preserved policy file.
![Verify.sh](screenshots/verify-s3.sh.png)
Final policy content preserved in json-file
![JSON](screenshots/json-check.png)
## 4. Web Browser Check
Final check that the static website was reachable through the S3 website endpoint.
#### 4.1 Index page
![Open page](screenshots/web.png)
#### 4.2 Error page
![Error Page](screenshots/error_page.png)
## 5. Validation Results
- Website reachable: Yes
- Website config verified: Yes
- Policy verified: Yes
- Versioning/object versions verified: Yes
- Public access block state recorded: Yes

## 6. Failure and Recovery (At least one)
- **Symptom:** The deployment script failed when trying to apply the S3 bucket policy during static website deployment.
- **Error message:** 
![Problem with deploy-s3.sh](screenshots/deploy-s3.sh-error.png)
- **Root cause:** The deploy script deploy-s3.sh passed the bucket policy file to AWS CLI using a `file://` path generated from a Git Bash-style path. On Windows, this path was not resolved correctly by AWS CLI. The non-ASCII folder name with Cyrillic (Russian letters) in the working directory also increased the risk of path parsing issues.
- **Fix command:**
I modified the script so that the JSON policy content was passed directly to `aws s3api put-bucket-policy` instead of relying on the problematic file URI format.
![Fix the problem with deploy-s3.sh](screenshots/deploy-s3.sh-fix.png)
- **Verification command:**
After the fix, I re-ran the deployment successfully. The static files were uploaded to the bucket and the website endpoint worked correctly.
```bash
# scripts/deploy-s3.sh
```

## 7) Reproducibility Checklist
- [x] `commands.md` includes command + key output + interpretation
- [x] Endpoint is tested from browser
- [x] Evidence is aligned with rubric items
- [x] Final resources/state are documented
