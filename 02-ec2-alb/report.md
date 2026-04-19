# Assignment 2 Report: EC2 + ALB

## 2) Objective and Scope
- Objective: deploy a web service architecture in AWS using ALB between two EC2 instances and verify traffic distribution and fault-tolerant behavior.
- Scope
	- Provision two EC2 instances using User Data
	- Build ALB + Target Group routing
	- Validate failure behavior and round-robin (a cyclic request distribution method in which the load balancer forwards incoming requests to backend instances one by one in turn)
## 3) Architecture Summary
**EC2 instance count and type**: Two backend EC2 instances were deployed using the `t3.micro` instance type.
**Security group design** (ALB SG / EC2 SG):
- The ALB security group allowed inbound HTTP traffic from the Internet on port 80.
- The EC2 security group allowed inbound HTTP traffic only from the ALB security group on port 80.
- This separated public access from backend access and enforced the traffic flow through the load balancer.
**Target group** health check path: the target group used the health check path `/`.
**ALB listener configuration**:
- The Application Load Balancer was configured with an HTTP listener on port 80.
- The listener forwarded requests to the target group containing the two backend EC2 instances.
**ALB DNS**: `ccaws-a2-32249365c-alb-1323150194.us-east-1.elb.amazonaws.com`
## 4) Implementation Notes (What and Why)
### 0. Preparation:
**Why this step is required:** this step was required to obtain the assignment repository and synchronize my laptop with AWS.
#### 0.0 Git Repository Setup

I successfully cloned the repository.
```powershell
PS C:\Dankook\AWS> git clone https://github.com/mobile-os-dku-cis-mse/02-ec2-alb-RazumenkoDS.git
Cloning into '02-ec2-alb-RazumenkoDS'...
remote: Enumerating objects: 30, done.
remote: Counting objects: 100% (6/6), done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 30 (delta 3), reused 1 (delta 1), pack-reused 24 (from 1)
Receiving objects: 100% (30/30), 15.62 KiB | 319.00 KiB/s, done.
Resolving deltas: 100% (6/6), done.
```

#### 0.1 AWS Configuration
**Why this step is required:** this step proves that the CLI is authenticated correctly
* **Web**
I obtained temporary AWS Academy credentials in the web console
```` bash
cat .aws/credentials
````
* **CLI**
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

#### 0.2 Install jq
winget install --id jqlang.jq -e

### 1. EC2 provisioning and bootstrap method
**How**: Two backend EC2 instances were provisioned using AWS CLI in the `us-east-1` region. Bootstrap was performed with a User Data script. The script installed Nginx, retrieved the instance ID from the EC2 metadata service, generated a simple HTML page showing the server identity, enabled Nginx, and started the service automatically. 

**Sense**: This method ensured that both instances became ready to serve HTTP traffic without manual post-launch configuration.
![Instances](screenshots/description-instances.png)
*Figure Description of Instances.*

![User.data.sh script to run Nginx](screenshots/user-data-sh.png)
*Figure EC2 User Data script that installs, enables, and starts Nginx automatically at launch.*

![ALB Access](screenshots/alb_access.png)
*Figure Browser access*
### 2. SG separation and traffic path
**How:** Separate security groups were used for the ALB and the backend EC2 instances. The ALB security group allowed inbound HTTP traffic on port 80 from the Internet (`0.0.0.0/0`). The EC2 security group allowed inbound HTTP traffic on port 80 only from the ALB security group. 

**Sense**: 
* enforced the intended traffic path: Internet → ALB → EC2
* reduced direct exposure of backend instances and reflected the required separation of concerns
* improves security by reducing the backend attack surface: the ALB is the only Internet-facing component, while the EC2 instances are not exposed directly and accept traffic only from the ALB security group. As a result, external users and potential attackers can reach only the load balancer, not the backend servers themselves. A stronger network design is to place the ALB in a public or DMZ-like segment and keep the EC2 instances in a private internal segment without direct Internet access, enforcing the traffic path Internet → ALB → EC2 and aligning with layered security principles.
![Assigned security group for ALB](screenshots/alb-secgroup.png)
![ALB security group settings](screenshots/alb-secgroup-settings.png)
*Figure ALB security group settings*

![ALB security group settings](screenshots/instans_sec_settings.png)
*Figure Instances security group settings*
### 3. Target registration and health check tuning
**How**: A target group was created for HTTP traffic on port 80 with instance targets. Both EC2 instances were registered in the target group. The health check path was configured as `/`, which matched the default page served by Nginx from the bootstrap script.

**Sense**: This allowed the ALB to verify automatically whether each backend instance was healthy and ready to receive requests.
![description of target health](screenshots/description-target-health.png)
*Figure description of target health* for both instances
### 4. ALB routing verification
**How**: ALB routing was verified in two ways 
* First, repeated HTTP requests to the ALB DNS name showed that traffic was distributed across both backend instances, confirming load balancing behavior. 
* Second, a failover test was performed by stopping one backend instance. 
After the stop event, the target group showed one remaining healthy target, and the ALB continued serving traffic through the surviving backend. 

**Sense**: This confirmed fault-tolerant behavior in degraded mode.

![ALB routing verification](screenshots/alb-listeners.png)
## 5) Validation Results
- Both targets healthy: Yes
- Repeated ALB requests show service response: Yes
- One-instance stop test performed: Yes
- Degraded mode still serves traffic: Yes

## 6) Failure and Recovery
For more detailed information look at commands.md
The deployment initially failed during the AMI resolution stage because the script could not retrieve the required image ID from AWS Systems Manager Parameter Store and returned `ParameterNotFound`. As a result, the deployment did not complete and the `state.env` file was not created, so the verification script could not proceed and reported `state.env not found`. Additional manual diagnostics with `aws ssm get-parameters-by-path` also returned a `ValidationException`, which confirmed that SSM-based parameter resolution was not working reliably in this Git Bash / lab environment. The issue was addressed by replacing the separate SSM lookup with a direct `resolve:ssm:` image reference in the EC2 launch command, after which the deployment progressed successfully.
![Problem](screenshots/deploy-problem1.png)

	The deployment progressed far enough to create the required security group rules, but then failed during EC2 instance launch because the AWS CLI could not load the `user-data.sh` file. The error message showed that the script passed a Git Bash POSIX-style path (`/c/...`) to the `--user-data` parameter, while the Windows AWS CLI expected a Windows-formatted `file://` path. As a result, the bootstrap script was not attached to the instances and the deployment could not continue. This issue was fixed by converting the Git Bash path to Windows format with `cygpath -w` before passing it to the AWS CLI, after which the deployment progressed beyond the user data stage.
![Problem](screenshots/deploy-problem2.png)

	The deployment failed during target group creation because Git Bash on Windows automatically rewrote the health check path `/` into the invalid Windows-style path `C:/Program Files/Git/`. As a result, the AWS CLI returned a `ValidationError`, stating that the health check path must begin with `/` and must not contain spaces. This issue was caused by MSYS path conversion interfering with the `--health-check-path "/"` argument. It was resolved by disabling MSYS argument conversion for that command using `MSYS2_ARG_CONV_EXCL="*"`, which preserved the intended `/` value and allowed the target group creation step to proceed correctly.
![Problem](screenshots/deploy-problem3.png)



## 7) Reproducibility Checklist
- [x] `commands.md` includes normal and degraded-state evidence
- [x] Health-check evidence attached
- [x] SG rationale is explained
- [x] Commands can be replayed end-to-end

## 8) Benchmark
### 8.0 Preparation  
![check-before-bench](screenshots/check-before-bench.png)
### 8.1 Enable direct access  
Direct HTTP access to the EC2 backend security group was enabled temporarily in order to compare the ALB path with direct instance access.  
### 8.2 Run benchmark (ALB vs Direct)  
An additional benchmark was executed with `REQUESTS=200`, `CONCURRENCY=20`, and `TARGET_MODE=all`. The benchmark compared three targets:  
- `alb` → `http://ccaws-a2-32249365c-alb-1323150194.us-east-1.elb.amazonaws.com`  
- `direct-1` → `http://98.91.235.41`  
- `direct-2` → `http://54.82.205.159`  
  
The summary results showed the same pattern for all three targets:  
- `alb`: 200 requests, 10 success, 190 failed, avg 0.439591 sec, p95 0.457876 sec, 28.57 req/s  
- `direct-1`: 200 requests, 10 success, 190 failed, avg 0.439413 sec, p95 0.456362 sec, 28.57 req/s  
- `direct-2`: 200 requests, 10 success, 190 failed, avg 0.440960 sec, p95 0.460025 sec, 28.57 req/s  
The benchmark completed successfully and produced both summary and raw output files. However, because the same high failure pattern appeared for both the ALB and direct instance endpoints, these results are included only as supplementary execution evidence and not as a basis for a detailed performance comparison.  
### 8.3 Disable direct access  
After the benchmark, the temporary direct-access rule was revoked and the backend instances were returned to the intended ALB-only access model.
![bench](screenshots/bench.png)
## 9) CLI Evidence
![Descriptions](screenshots/descriptions.png)