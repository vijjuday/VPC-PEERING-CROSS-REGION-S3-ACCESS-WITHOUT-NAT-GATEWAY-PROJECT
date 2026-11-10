# VPC Peering - Cross-Region S3 Access Without NAT Gateway

### Step 1: Create VPC in us-east-1
Create VPC with CIDR 10.0.0.0/16 and launch a Private EC2 instance.

### Step 2: Create S3 Bucket in us-west-2
Create S3 bucket in us-west-2 and upload a test file.

### Step 3: Create IAM Role
Create IAM Role with S3 read permissions and attach it to East EC2.

### Step 4: Create SSM Endpoints in East
Create 3 Interface Endpoints in us-east-1 for Session Manager:
- ssm
- ssmmessages
- ec2messages

### Step 5: Create S3 Gateway Endpoint in East
Create S3 Gateway Endpoint in us-east-1 and attach to private route table.

### Step 6: Create VPC in us-west-2
Create second VPC with CIDR 10.1.0.0/16.

### Step 7: Create VPC Peering
Create Peering from East to West, accept it in West.
Add routes in both route tables:
- East: 10.1.0.0/16 -> Peering
- West: 10.0.0.0/16 -> Peering

### Step 8: Create S3 Interface Endpoint in West
Create S3 Interface Endpoint in us-west-2:
com.amazonaws.us-west-2.s3

### Step 9: Test from East EC2
Connect via Session Manager and run:
aws s3 ls s3://<bucket-name> --endpoint-url https://bucket.<bucket-name>.s3.us-west-2.amazonaws.com --region us-west-2

Result: S3 bucket listed successfully without NAT Gateway.