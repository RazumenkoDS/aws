# commands.md (Execution Log)

## 0) Environment and Preflight
```bash
git clone https://github.com/mobile-os-dku-cis-mse/02-ec2-alb-RazumenkoDS.git

aws configure
aws sts get-caller-identity --output table

aws sts get-caller-identity
aws configure get region
date
```
**Key output**:
- `aws sts get-caller-identity` returned the active AWS account `392462911103` and the assumed lab role `arn:aws:sts::392462911103:assumed-role/voclabs/user4895445=Razumenko_Dmitrii`.  
- `aws configure get region` returned `us-east-1`.  
- `date` returned `18 April 2026, 21:20:22`.

**Interpretation**:
- The AWS CLI was configured correctly and authenticated successfully with the active AWS Academy lab account.  
- The deployment region was confirmed as `us-east-1`, which matches the assignment requirement.  
- The environment was ready for the next step: moving into the `toy-example` directory and running the deployment script.
## 1) Move to Project
```bash
cd /c/Dankook/AWS/02-ec2-alb-RazumenkoDS/toy-example
```
- Key output: we are in the directory .\toy-example
- Interpretation: we can start our assessment

## 2) Deploy
```bash
export AWS_REGION="us-east-1"
export NAME_PREFIX="ccaws-a2-32249365c"
bash scripts/deploy-ec2-alb.sh
```
**Key output:**
* The deployment script created the ALB security group and the EC2 security group.
* Inbound HTTP access on port 80 was configured for the ALB security group from `0.0.0.0/0`.
* Inbound HTTP access on port 80 was configured for the EC2 security group only from the ALB security group.
* The script completed successfully with the message `Deployment completed.`
* A state file was created: `/c/Dankook/AWS/02-ec2-alb-RazumenkoDS/toy-example/state.env`
* The ALB endpoint was created successfully: `http://ccaws-a2-32249365c-alb-1323150194.us-east-1.elb.amazonaws.com`

**Interpretation:**
* The cloud infrastructure was deployed successfully in `us-east-1`.
- The deployment created the required components for the assignment: two EC2 backend instances, separated security groups, a target group, an Application Load Balancer, and a listener.
- The generated `state.env` file stored the created resource identifiers and was later used for verification, failover testing, benchmarking, and cleanup.

## 3) Verify Core Status
```bash
bash scripts/verify-ec2-alb.sh
```
**Key output**:
- Both EC2 instances were in the `running` state:  
	- `i-0e1dcb3b8d2c55b9c`  
	- `i-0c086022f6ed04405`  
- Both targets in the target group became `healthy`.  
	- The ALB state became `active`.  
	- The listener was configured on HTTP port 80.  

**Interpretation:**  
- The EC2 backends were launched successfully.  
- The target group health checks passed for both instances.  
- The ALB and listener were configured correctly and ready to route traffic.

## 4) Request Distribution
**Endpoint**: `http://ccaws-a2-32249365c-alb-1323150194.us-east-1.elb.amazonaws.com`  
**Result table**: 

| Request # | Response server-id  |
| --------: | ------------------- |
|         1 | i-0c086022f6ed04405 |
|         2 | i-0e1dcb3b8d2c55b9c |
|         3 | i-0e1dcb3b8d2c55b9c |
|         4 | i-0c086022f6ed04405 |
|         5 | i-0c086022f6ed04405 |
|         6 | i-0e1dcb3b8d2c55b9c |
|         7 | i-0c086022f6ed04405 |
|         8 | i-0e1dcb3b8d2c55b9c |
|         9 | i-0c086022f6ed04405 |
|        10 | i-0e1dcb3b8d2c55b9c |
**Interpretation:**  
- The ALB distributed requests across both backend EC2 instances.  
- This confirmed that the target group registration and load balancing behavior were working correctly.

## 5) Failover Test
```bash
FAILOVER_TEST=true bash scripts/verify-ec2-alb.sh
```
**What was stopped**: One backend EC2 instance from the target group was stopped during the test.
Instance `i-0c086022f6ed04405` was removed from service during the failover test.
**Service still available after stop**: Yes
**Evidence summary**:
- Before failover, both backend targets were healthy.
- After one instance was stopped, target health changed to:
    - `i-0e1dcb3b8d2c55b9c` → `healthy`
    - `i-0c086022f6ed04405` → `unused` (`Target.InvalidState`)
- Post-stop requests were still served by the remaining healthy instance:
    - request 1 → `i-0e1dcb3b8d2c55b9c`
    - request 4 → `i-0e1dcb3b8d2c55b9c`
    - request 5 → `i-0e1dcb3b8d2c55b9c`
- One empty response occurred during the transition period while the stopped target was being removed from active routing.
- Overall, the ALB continued serving traffic after one backend instance became unavailable.
## 6) Failure and Recovery

### Issue 1: Missing dependency `jq`
- **Symptom**: The deployment script did not start successfully because a required dependency was missing.

- **Failed command**:
```bash
bash scripts/deploy-ec2-alb.sh
```
- **Error message**:  `Missing command: jq`
- **Root cause**:  The local environment did not have the `jq` JSON processor installed, but the deployment script required it to parse AWS CLI JSON output.
- **Fix**: Installed `jq` in Windows and restarted the shell so that Git Bash could detect the updated PATH.
- **Re-verification**:  `jq --version` returned `jq-1.8.1`, after which the deployment script was run again.
### Issue 2: AMI lookup failed through SSM
- **Symptom**: The deployment script failed before launching EC2 instances.
- Failed command:
```bash
bash scripts/deploy-ec2-alb.sh
```
- **Error message**:  `An error occurred (ParameterNotFound) when calling the GetParameter operation`
- **Root cause**: The script tried to resolve the AMI ID through AWS Systems Manager Parameter Store using:
```sh
AMI_ID=$(aws ssm get-parameter \  
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \  
  --query 'Parameter.Value' --output text --region "$AWS_REGION")
```
In the lab environment, this lookup did not succeed.
- **Additional diagnostics**:  A follow-up manual check using:
```bash
aws ssm get-parameters-by-path \  
  --path "/aws/service/ami-amazon-linux-latest" \  
  --recursive \  
  --region us-east-1 \  
  --query 'Parameters[].Name' \  
  --output text
```
returned a `ValidationException`, which indicated that the SSM path resolution in this shell/lab setup was unreliable.
- **Fix**: Replaced the separate AMI lookup with a direct SSM reference in the EC2 launch command:
```sh
AMI_REF="resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
```
and then used:
```sh
--image-id "$AMI_REF"
```
- **Re-verification**:  After updating the script, the deployment progressed further than the AMI lookup stage.
### Issue 3: `user-data.sh` file path was not recognized by AWS CLI
- **Symptom**: The deployment script created security groups, but failed when launching EC2 instances
- **Failed command**:
```bash
bash scripts/deploy-ec2-alb.sh
```
- **Error message**:
```sh
Error parsing parameter '--user-data': Unable to load paramfile file:///c/Dankook/AWS/02-ec2-alb-RazumenkoDS/toy-example/scripts/user-data.sh: [Errno 2] No such file or directory
```
- **Root cause**: The script was executed from Git Bash, which produced a POSIX-style path (`/c/...`), while the Windows AWS CLI expected a Windows-style path for `file://`.
- **Fix**:  Converted the Git Bash path into a Windows path using `cygpath -w`:
```sh
USER_DATA_FILE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/user-data.sh"  
USER_DATA_FILE_WIN="$(cygpath -w "$USER_DATA_FILE")"
```
and then used:
```sh
--user-data "file://${USER_DATA_FILE_WIN}"
```
- **Re-verification**:  After patching the file path handling, the deployment progressed further.

### Issue 4: Git Bash path conversion broke the health check path

- **Symptom**: The deployment script failed during target group creation.
- **Failed command**:

```bash
bash scripts/deploy-ec2-alb.sh
```

- **Error message:**
```sh
    `An error occurred (ValidationError) when calling the CreateTargetGroup operation: Health check path 'C:/Program Files/Git/' must begin with a '/' character and can only contain printable ASCII characters, without spaces`
```
- **Root cause**: Git Bash (MSYS) automatically converted the health check path `/` into a Windows-style path (`C:/Program Files/Git/`), which made the AWS CLI argument invalid.
- **Fix**: Disabled MSYS argument conversion for the target group creation command and passed the path explicitly:
```sh
TG_ARN=$(MSYS2_ARG_CONV_EXCL="*" aws elbv2 create-target-group \  
  --name "$TG_NAME" \  
  --protocol HTTP \  
  --port 80 \  
  --vpc-id "$VPC_ID" \  
  --target-type instance \  
  --health-check-path "/" \  
  --region "$AWS_REGION" \  
  --query 'TargetGroups[0].TargetGroupArn' --output text)
```
- **Re-verification**:  After patching the target group creation command, the script could be re-run with the corrected argument handling.
## 7) Benchmark
### 7-1) Enable direct access  
```bash  
DIRECT_CIDR="0.0.0.0/0" bash scripts/enable-direct-access.sh
```
**Key output:**
* Direct HTTP access to the EC2 backend security group was enabled temporarily.
* EC2 security group: `sg-0bacc6b6251644428`
* Temporary rule allowed TCP/80 from `0.0.0.0/0`.
**Interpretation**: This step temporarily exposed the backend instances for direct HTTP benchmarking so that ALB and direct-instance paths could be compared.

### 7-2) Run benchmark (ALB vs Direct)
```bash 
REQUESTS=200 CONCURRENCY=20 TARGET_MODE=all bash scripts/benchmark-ec2-alb.sh
```

**Summary file:** `benchmark/summary.csv`
**Key findings (ALB vs direct)**:
* **Benchmark targets**:
	* `alb` → `http://ccaws-a2-32249365c-alb-1323150194.us-east-1.elb.amazonaws.com`
	* `direct-1` → `http://98.91.235.41`
	* `direct-2` → `http://54.82.205.159`
* **Summary results**:
	* `alb`: 200 requests, 10 success, 190 failed, avg 0.439591 sec, p95 0.457876 sec, 28.57 req/s
	- `direct-1`: 200 requests, 10 success, 190 failed, avg 0.439413 sec, p95 0.456362 sec, 28.57 req/s
	- `direct-2`: 200 requests, 10 success, 190 failed, avg 0.440960 sec, p95 0.460025 sec, 28.57 req/s
* **Raw outputs**:
	- `benchmark/alb.curl.txt`
    - `benchmark/direct-1.curl.txt`
    - `benchmark/direct-2.curl.txt`
**Interpretation**:
* The benchmark script executed successfully and produced both summary and raw output files.
* However, the curl fallback results showed a high failure rate across all three targets.
* Because the same pattern appeared for ALB and direct endpoints, the benchmark is useful mainly as execution evidence, but not as a strong basis for a detailed performance comparison.

### 7-3) Disable direct access
```bash
bash scripts/disable-direct-access.sh
```
**Key output:**
* The temporary direct-access security group rule was revoked.
- Revoked rule id: `sgr-00f0836615b50ba29`
**Interpretation:**
* Backend instances were no longer directly exposed to the Internet.
- After the benchmark, access returned to the intended ALB-only design.

## 8) CLI Evidence

### 8-1) EC2 instances
```bash
aws ec2 describe-instances --instance-ids "$INSTANCE_ID_1" "$INSTANCE_ID_2" --region "$AWS_REGION" --query 'Reservations[].Instances[].{Id:InstanceId,State:State.Name,PrivateIp:PrivateIpAddress,PublicIp:PublicIpAddress}' --output table
```
**Key output:**
i-0e1dcb3b8d2c55b9c — running, private IP 172.31.40.31, public IP 98.91.235.41
i-0c086022f6ed04405 — running, private IP 172.31.20.125, public IP 54.82.205.159
**Interpretation:** Both backend EC2 instances were provisioned successfully and were in the running state.
### 8-2) Target health
```bash
aws elbv2 describe-target-health --target-group-arn "$TG_ARN" --region "$AWS_REGION" --query 'TargetHealthDescriptions[].{Id:Target.Id,State:TargetHealth.State,Reason:TargetHealth.Reason}' --output table
```
**Key output:**
i-0e1dcb3b8d2c55b9c — healthy
i-0c086022f6ed04405 — healthy
**Interpretation:** Both EC2 instances were successfully registered in the target group and passed the ALB health checks.
### 8-3) Load balancer
```bash
aws elbv2 describe-load-balancers --names "${NAME_PREFIX}-alb" --region "$AWS_REGION" --query 'LoadBalancers[].{Name:LoadBalancerName,DNS:DNSName,State:State.Code,Scheme:Scheme}' --output table
```
**Key output:**
* Name: ccaws-a2-32249365c-alb
* DNS: ccaws-a2-32249365c-alb-1323150194.us-east-1.elb.amazonaws.com
* State: active
* Scheme: internet-facing
**Interpretation:** The Application Load Balancer was created successfully and was active and reachable from the Internet.
### 8-4) Listener
```bash
aws elbv2 describe-listeners --load-balancer-arn "$ALB_ARN" --region "$AWS_REGION" --query 'Listeners[].{Port:Port,Protocol:Protocol,ListenerArn:ListenerArn}' --output table
```
**Key output:**
* Protocol: HTTP
* Port: 80
**Interpretation:** The ALB listener was configured correctly to accept HTTP traffic on port 80.

### 8-5) Instances security group settings
```bash
source state.env  
echo "INS1_ID=$INSTANCE_ID_1"  
echo "INS2_ID=$INSTANCE_ID_2"  
  
for id in "$INSTANCE_ID_1" "$INSTANCE_ID_2"; do  
sg=$(aws ec2 describe-instances \  
--instance-ids "$id" \  
--region "$AWS_REGION" \  
--query 'Reservations[0].Instances[0].SecurityGroups[0].GroupId' \  
--output text)  
  
sg_name=$(aws ec2 describe-security-groups \  
--group-ids "$sg" \  
--region "$AWS_REGION" \  
--query 'SecurityGroups[0].GroupName' \  
--output text)  
  
echo  
echo "=============================="  
echo "INSTANCE: $id"  
echo "SECURITY GROUP: $sg_name ($sg)"  
echo "=============================="  
echo  
echo "[Inbound rules]"  
aws ec2 describe-security-group-rules \  
--filters "Name=group-id,Values=$sg" \  
--region "$AWS_REGION" \  
--query 'SecurityGroupRules[?IsEgress==`false`].{RuleId:SecurityGroupRuleId,PortRange:join(`-`, [to_string(FromPort), to_string(ToPort)]),Protocol:IpProtocol,SourceSG:ReferencedGroupInfo.GroupId,SourceCIDR:CidrIpv4}' \  
--output table  
  
echo  
echo "[Outbound rules]"  
aws ec2 describe-security-group-rules \  
--filters "Name=group-id,Values=$sg" \  
--region "$AWS_REGION" \  
--query 'SecurityGroupRules[?IsEgress==`true`].{RuleId:SecurityGroupRuleId,PortRange:join(`-`, [to_string(FromPort), to_string(ToPort)]),Protocol:IpProtocol,DestSG:ReferencedGroupInfo.GroupId,DestCIDR:CidrIpv4}' \  
--output table  
done
```
**Key output**: Inbound TCP/80 allowed only from ALB SG
**Interpretation**: no direct public inbound rule on EC2 SG
## 9) Optional Cleanup
### cleanup
```bash
bash scripts/cleanup-ec2-alb.sh
```
**Key output:**
   - Both EC2 instances were terminated successfully.
   - The load balancer was no longer found.
   - The target group was no longer found.
   - The security groups were deleted successfully in the cleanup retry.
**Interpretation:**
    - The deployed AWS infrastructure was cleaned up successfully.
    - Post-cleanup verification confirmed that the EC2 instances were terminated and that the ALB and target group had already been removed.

### Post-cleanup verification
````bash
$ source state.env
aws ec2 describe-instances \
  --instance-ids "$INSTANCE_ID_1" "$INSTANCE_ID_2" \
  --region "$AWS_REGION" \
  --query 'Reservations[].Instances[].{Id:InstanceId,State:State.Name}' \
  --output table

aws elbv2 describe-load-balancers \
  --names "${NAME_PREFIX}-alb" \
  --region "$AWS_REGION"

aws elbv2 describe-target-groups \
  --target-group-arns "$TG_ARN" \
  --region "$AWS_REGION"
````
**Key output:**
   - `source state.env` loaded the saved resource identifiers from the deployment state file.
   - Both EC2 instances were shown in the `terminated` state:
	   - `i-0e1dcb3b8d2c55b9c`
       - `i-0c086022f6ed04405`
   - `describe-load-balancers` returned `LoadBalancerNotFound`.
   - `describe-target-groups` returned `TargetGroupNotFound`.
- Interpretation:
   - The cleanup result was verified successfully.
   - Both backend EC2 instances had already been terminated.
   - The Application Load Balancer and the target group had already been removed.
   - The `not found` messages confirmed that the ALB and target group no longer existed in the account.