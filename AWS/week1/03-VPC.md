# 🌐 AWS VPC — Virtual Private Cloud
## Week 1 | Day 3 | Complete Hands-On Guide

> **Think of VPC as:** Your own private data center network inside AWS. Just like your home WiFi router creates a private `192.168.x.x` network, a VPC creates a private network where all your AWS resources live — isolated from everyone else's resources.

---

## 📖 What is VPC?

A VPC is an **isolated virtual network** that you define in AWS. It gives you full control over:
- IP address ranges (CIDR blocks)
- Subnets (public vs private network segments)
- Routing (how traffic flows)
- Security (Security Groups + NACLs)
- Internet connectivity (Internet Gateway, NAT Gateway)

Every AWS resource (EC2, RDS, EKS, Lambda) lives inside a VPC.

---

## 🧱 Core VPC Concepts

### 1. CIDR Block (IP Range)
- CIDR = Classless Inter-Domain Routing — defines the IP range of your VPC
- Example: `10.0.0.0/16` → gives you 65,536 IP addresses (10.0.0.0 to 10.0.255.255)
- Rule: Pick a private IP range:
  - `10.0.0.0/8` → 10.x.x.x
  - `172.16.0.0/12` → 172.16.x.x to 172.31.x.x
  - `192.168.0.0/16` → 192.168.x.x

**CIDR Quick Reference:**
```
/16 → 65,536 IPs   (large VPC)
/24 → 256 IPs      (small subnet)
/28 → 16 IPs       (very small subnet)
```

---

### 2. Subnets
- A **subdivision** of your VPC's IP range in a specific Availability Zone
- All resources (EC2, RDS) are launched into subnets (not directly into VPC)

| Subnet Type | Description | Has Internet? |
|-------------|-------------|---------------|
| **Public Subnet** | Resources here have public IPs and can reach the internet | Yes (via Internet Gateway) |
| **Private Subnet** | Resources here have ONLY private IPs — no direct internet | No (by default) |

**Real-world architecture:**
```
Public Subnet  → Load Balancer, NAT Gateway, Bastion Host
Private Subnet → EC2 app servers, RDS databases, EKS nodes
```

---

### 3. Internet Gateway (IGW)
- Allows resources in **public subnets** to communicate with the internet
- Attach one IGW per VPC
- Think of it as the **main door/router** of your building that connects to the street (internet)

---

### 4. NAT Gateway
- Allows resources in **private subnets** to **initiate** outbound internet connections (e.g., download packages)
- But blocks **inbound** connections from internet (private resources stay hidden)
- Placed in a **public subnet** — acts as a middleman
- Think of it as a **one-way mirror**: private resources can see out, but internet can't see in

```
Private EC2 → NAT Gateway (in public subnet) → Internet Gateway → Internet
Internet    → BLOCKED from reaching private EC2 directly
```

---

### 5. Route Tables
- A set of rules that determine **where network traffic is directed**
- Each subnet is associated with exactly one route table
- Default route: `0.0.0.0/0` → where to send all traffic not matching other rules

**Public subnet route table:**
```
Destination       Target
10.0.0.0/16  →   local        (within VPC, route internally)
0.0.0.0/0    →   igw-xxx      (everything else goes to internet)
```

**Private subnet route table:**
```
Destination       Target
10.0.0.0/16  →   local        (within VPC)
0.0.0.0/0    →   nat-xxx      (everything else goes to NAT)
```

---

### 6. Security Groups vs NACLs

| Feature | Security Group | NACL (Network ACL) |
|---------|---------------|---------------------|
| Applies to | EC2 instance (resource level) | Subnet level |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (must define both in/out) |
| Rules | Allow only | Allow AND Deny |
| Evaluation | All rules evaluated | Rules evaluated in order (number) |
| Default | Deny all inbound, allow all outbound | Allow all |

**Analogy:**
- Security Group = Security guard at the office door (checks each person)
- NACL = Checkpoint at the building floor (broader rules for the whole floor)

---

### 7. VPC Peering
- Connect two VPCs to communicate as if they're in the same network
- Use case: Connect dev VPC with shared services VPC, or cross-account connections
- Traffic never leaves AWS backbone

---

### 8. Availability Zones (AZs)
- Each AWS Region has 2-6 AZs (e.g., `us-east-1a`, `us-east-1b`, `us-east-1c`)
- AZs are physically separate data centers in the same region
- For high availability: spread resources across multiple AZs

---

### 9. Default VPC
- AWS automatically creates a **Default VPC** in every region for you
- Has 1 public subnet per AZ, Internet Gateway attached, all subnets public
- Good for quick testing — **NOT** for production (everything is public!)

---

## 🏗️ Production VPC Architecture

```
                    INTERNET
                       │
              ┌────────▼─────────┐
              │  Internet Gateway │
              └────────┬─────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
    AZ-1a             AZ-1b          AZ-1c
        │              │              │
  ┌─────▼──────┐  ┌────▼──────┐  ┌───▼───────┐
  │Public Subnet│  │Public Sub │  │Public Sub │
  │10.0.1.0/24 │  │10.0.2.0/24│  │10.0.3.0/24│
  │  ALB node  │  │ ALB node  │  │ ALB node  │
  │ NAT Gateway│  │           │  │           │
  └─────┬──────┘  └────┬──────┘  └───┬───────┘
        │              │              │
  ┌─────▼──────┐  ┌────▼──────┐  ┌───▼───────┐
  │Private Sub │  │Private Sub│  │Private Sub│
  │10.0.4.0/24 │  │10.0.5.0/24│  │10.0.6.0/24│
  │  EC2/EKS  │  │  EC2/EKS  │  │  EC2/EKS  │
  └─────┬──────┘  └────┬──────┘  └───┬───────┘
        │              │              │
  ┌─────▼──────┐  ┌────▼──────┐  ┌───▼───────┐
  │  DB Subnet │  │  DB Subnet│  │  DB Subnet│
  │10.0.7.0/24 │  │10.0.8.0/24│  │10.0.9.0/24│
  │    RDS     │  │    RDS    │  │           │
  └────────────┘  └───────────┘  └───────────┘
```

---

## 💻 HANDS-ON PRACTICALS

### Prerequisites
```bash
# Ensure AWS CLI is configured
aws sts get-caller-identity

# Set your region
export AWS_REGION=us-east-1
```

---

### 🧪 Lab 1: Explore the Default VPC (5 minutes)

**Goal:** Understand what AWS gives you by default

```bash
# List all VPCs in your account
aws ec2 describe-vpcs \
  --query "Vpcs[*].{ID:VpcId, CIDR:CidrBlock, Default:IsDefault, Name:Tags[?Key=='Name'].Value|[0]}" \
  --output table

# Get details of default VPC
DEFAULT_VPC=$(aws ec2 describe-vpcs \
  --filters "Name=is-default,Values=true" \
  --query "Vpcs[0].VpcId" \
  --output text)
echo "Default VPC: $DEFAULT_VPC"

# List subnets in default VPC
aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=$DEFAULT_VPC" \
  --query "Subnets[*].{ID:SubnetId, AZ:AvailabilityZone, CIDR:CidrBlock, Public:MapPublicIpOnLaunch}" \
  --output table

# List Internet Gateways
aws ec2 describe-internet-gateways \
  --filters "Name=attachment.vpc-id,Values=$DEFAULT_VPC" \
  --query "InternetGateways[*].{ID:InternetGatewayId, Attached:Attachments[0].State}" \
  --output table

# Check route tables
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=$DEFAULT_VPC" \
  --query "RouteTables[*].{ID:RouteTableId, Routes:Routes[*].DestinationCidrBlock}" \
  --output table
```

---

### 🧪 Lab 2: Create a Custom VPC from Scratch (30 minutes)

**Goal:** Build a production-style VPC with public and private subnets

**Step 1: Create the VPC**
```bash
# Create VPC with CIDR 10.0.0.0/16
VPC_ID=$(aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=my-prod-vpc}]' \
  --query "Vpc.VpcId" \
  --output text)

echo "VPC ID: $VPC_ID"

# Enable DNS hostname (required for services like EKS)
aws ec2 modify-vpc-attribute \
  --vpc-id $VPC_ID \
  --enable-dns-hostnames

aws ec2 modify-vpc-attribute \
  --vpc-id $VPC_ID \
  --enable-dns-support
```

**Step 2: Create Public Subnets (in 2 AZs)**
```bash
# Public Subnet 1 (AZ: us-east-1a)
PUB_SUBNET_1=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=public-subnet-1a}]' \
  --query "Subnet.SubnetId" \
  --output text)

# Public Subnet 2 (AZ: us-east-1b)
PUB_SUBNET_2=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.2.0/24 \
  --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=public-subnet-1b}]' \
  --query "Subnet.SubnetId" \
  --output text)

echo "Public Subnet 1: $PUB_SUBNET_1"
echo "Public Subnet 2: $PUB_SUBNET_2"

# Enable auto-assign public IP for public subnets
aws ec2 modify-subnet-attribute \
  --subnet-id $PUB_SUBNET_1 \
  --map-public-ip-on-launch

aws ec2 modify-subnet-attribute \
  --subnet-id $PUB_SUBNET_2 \
  --map-public-ip-on-launch
```

**Step 3: Create Private Subnets (in 2 AZs)**
```bash
# Private Subnet 1 (for app servers - AZ: us-east-1a)
PRIV_SUBNET_1=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.3.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private-subnet-1a}]' \
  --query "Subnet.SubnetId" \
  --output text)

# Private Subnet 2 (for app servers - AZ: us-east-1b)
PRIV_SUBNET_2=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.4.0/24 \
  --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private-subnet-1b}]' \
  --query "Subnet.SubnetId" \
  --output text)

echo "Private Subnet 1: $PRIV_SUBNET_1"
echo "Private Subnet 2: $PRIV_SUBNET_2"
```

**Step 4: Create and Attach Internet Gateway**
```bash
# Create IGW
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=my-prod-igw}]' \
  --query "InternetGateway.InternetGatewayId" \
  --output text)

echo "Internet Gateway: $IGW_ID"

# Attach IGW to VPC
aws ec2 attach-internet-gateway \
  --internet-gateway-id $IGW_ID \
  --vpc-id $VPC_ID

echo "IGW attached to VPC!"
```

**Step 5: Create Public Route Table**
```bash
# Create route table for public subnets
PUB_RT=$(aws ec2 create-route-table \
  --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=public-rt}]' \
  --query "RouteTable.RouteTableId" \
  --output text)

echo "Public Route Table: $PUB_RT"

# Add route: all internet traffic → Internet Gateway
aws ec2 create-route \
  --route-table-id $PUB_RT \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id $IGW_ID

# Associate public subnets with public route table
aws ec2 associate-route-table \
  --route-table-id $PUB_RT \
  --subnet-id $PUB_SUBNET_1

aws ec2 associate-route-table \
  --route-table-id $PUB_RT \
  --subnet-id $PUB_SUBNET_2

echo "Public subnets associated with public route table!"
```

**Step 6: Create NAT Gateway for Private Subnets**
```bash
# Allocate an Elastic IP for NAT Gateway
NAT_EIP=$(aws ec2 allocate-address \
  --domain vpc \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=nat-gateway-eip}]' \
  --query "AllocationId" \
  --output text)

echo "NAT EIP Allocation: $NAT_EIP"

# Create NAT Gateway in PUBLIC subnet 1
NAT_GW=$(aws ec2 create-nat-gateway \
  --subnet-id $PUB_SUBNET_1 \
  --allocation-id $NAT_EIP \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=my-nat-gw}]' \
  --query "NatGateway.NatGatewayId" \
  --output text)

echo "NAT Gateway: $NAT_GW"

# Wait for NAT Gateway to be available (takes ~1-2 minutes)
echo "Waiting for NAT Gateway to be available..."
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_GW
echo "NAT Gateway is ready!"
```

**Step 7: Create Private Route Table**
```bash
# Create route table for private subnets
PRIV_RT=$(aws ec2 create-route-table \
  --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=private-rt}]' \
  --query "RouteTable.RouteTableId" \
  --output text)

# Add route: all internet traffic → NAT Gateway
aws ec2 create-route \
  --route-table-id $PRIV_RT \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id $NAT_GW

# Associate private subnets with private route table
aws ec2 associate-route-table \
  --route-table-id $PRIV_RT \
  --subnet-id $PRIV_SUBNET_1

aws ec2 associate-route-table \
  --route-table-id $PRIV_RT \
  --subnet-id $PRIV_SUBNET_2

echo "Private subnets configured with NAT Gateway!"
echo "VPC setup complete!"
```

---

### 🧪 Lab 3: Test Public vs Private Subnet Connectivity (20 minutes)

**Goal:** Launch EC2 in public and private subnets — prove the difference

**Step 1: Create Security Groups**
```bash
# Security group for public EC2 (bastion/jump host)
PUB_SG=$(aws ec2 create-security-group \
  --group-name "public-sg" \
  --description "Security group for public EC2" \
  --vpc-id $VPC_ID \
  --query "GroupId" \
  --output text)

MY_IP=$(curl -s https://checkip.amazonaws.com)

# SSH only from your IP
aws ec2 authorize-security-group-ingress \
  --group-id $PUB_SG \
  --protocol tcp \
  --port 22 \
  --cidr ${MY_IP}/32

# Security group for private EC2
PRIV_SG=$(aws ec2 create-security-group \
  --group-name "private-sg" \
  --description "Security group for private EC2" \
  --vpc-id $VPC_ID \
  --query "GroupId" \
  --output text)

# Allow SSH only from public subnet (bastion pattern)
aws ec2 authorize-security-group-ingress \
  --group-id $PRIV_SG \
  --protocol tcp \
  --port 22 \
  --source-group $PUB_SG

# Allow all traffic from within VPC
aws ec2 authorize-security-group-ingress \
  --group-id $PRIV_SG \
  --protocol -1 \
  --cidr 10.0.0.0/16
```

**Step 2: Launch Bastion Host (Public Subnet)**
```bash
# Get your AMI ID (Ubuntu 22.04)
AMI_ID=$(aws ec2 describe-images \
  --owners 099720109477 \
  --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" \
  --query "sort_by(Images, &CreationDate)[-1].ImageId" \
  --output text)

# Launch bastion in public subnet
BASTION_ID=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t2.micro \
  --key-name my-cli-key \
  --subnet-id $PUB_SUBNET_1 \
  --security-group-ids $PUB_SG \
  --associate-public-ip-address \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=bastion-host}]' \
  --query "Instances[0].InstanceId" \
  --output text)

aws ec2 wait instance-running --instance-ids $BASTION_ID
BASTION_IP=$(aws ec2 describe-instances \
  --instance-ids $BASTION_ID \
  --query "Reservations[0].Instances[0].PublicIpAddress" \
  --output text)
echo "Bastion IP: $BASTION_IP"
```

**Step 3: Launch Private EC2 (Private Subnet)**
```bash
PRIVATE_ID=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t2.micro \
  --key-name my-cli-key \
  --subnet-id $PRIV_SUBNET_1 \
  --security-group-ids $PRIV_SG \
  --no-associate-public-ip-address \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=private-ec2}]' \
  --query "Instances[0].InstanceId" \
  --output text)

aws ec2 wait instance-running --instance-ids $PRIVATE_ID
PRIVATE_IP=$(aws ec2 describe-instances \
  --instance-ids $PRIVATE_ID \
  --query "Reservations[0].Instances[0].PrivateIpAddress" \
  --output text)
echo "Private EC2 Private IP: $PRIVATE_IP"
echo "Notice: No public IP assigned!"
```

**Step 4: Test connectivity — SSH Jump (Bastion Pattern)**
```bash
# Copy your key to bastion (to SSH-hop into private EC2)
scp -i ~/.ssh/my-cli-key.pem ~/.ssh/my-cli-key.pem ubuntu@$BASTION_IP:~/.ssh/

# SSH into Bastion
ssh -i ~/.ssh/my-cli-key.pem ubuntu@$BASTION_IP

# From INSIDE bastion, SSH into private EC2
chmod 400 ~/.ssh/my-cli-key.pem
ssh -i ~/.ssh/my-cli-key.pem ubuntu@PRIVATE_EC2_PRIVATE_IP

# From inside private EC2, test internet (via NAT):
curl https://google.com  # Should WORK (NAT gateway routes it)
curl https://ifconfig.me # Shows NAT gateway's IP, not private EC2 IP!
```

> **Better way:** Use SSH Agent Forwarding (no need to copy .pem to bastion)
```bash
# On your local machine:
eval $(ssh-agent)
ssh-add ~/.ssh/my-cli-key.pem

# SSH to bastion with agent forwarding
ssh -A -i ~/.ssh/my-cli-key.pem ubuntu@$BASTION_IP

# From bastion, SSH to private EC2 (uses forwarded agent key)
ssh ubuntu@PRIVATE_IP
```

---

### 🧪 Lab 4: Create Security Groups with Layered Rules (10 minutes)

**Goal:** Build a 3-tier security architecture (Web → App → DB)

```bash
# Tier 1: Web Security Group (ALB/Nginx)
WEB_SG=$(aws ec2 create-security-group \
  --group-name "web-tier-sg" \
  --description "Web tier - public traffic" \
  --vpc-id $VPC_ID \
  --query "GroupId" --output text)

aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --protocol tcp --port 443 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $WEB_SG \
  --protocol tcp --port 22 --cidr ${MY_IP}/32

# Tier 2: App Security Group (Node.js/Express)
APP_SG=$(aws ec2 create-security-group \
  --group-name "app-tier-sg" \
  --description "App tier - only from web tier" \
  --vpc-id $VPC_ID \
  --query "GroupId" --output text)

# Only allow port 3000 FROM web tier security group (not from internet!)
aws ec2 authorize-security-group-ingress --group-id $APP_SG \
  --protocol tcp --port 3000 --source-group $WEB_SG
aws ec2 authorize-security-group-ingress --group-id $APP_SG \
  --protocol tcp --port 22 --source-group $WEB_SG  # SSH from bastion only

# Tier 3: DB Security Group (MongoDB/RDS)
DB_SG=$(aws ec2 create-security-group \
  --group-name "db-tier-sg" \
  --description "DB tier - only from app tier" \
  --vpc-id $VPC_ID \
  --query "GroupId" --output text)

# Only allow port 27017 (MongoDB) or 5432 (PostgreSQL) from App tier
aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 27017 --source-group $APP_SG
aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 5432 --source-group $APP_SG

echo "3-tier security groups created!"
echo "Web SG: $WEB_SG"
echo "App SG: $APP_SG"
echo "DB SG: $DB_SG"
```

---

### 🧪 Lab 5: VPC Peering (Connect Two VPCs) — 20 minutes

**Goal:** Create two VPCs and peer them — simulates connecting dev and prod environments

```bash
# Create second VPC (simulating prod)
VPC2_ID=$(aws ec2 create-vpc \
  --cidr-block 10.1.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=my-prod-vpc-2}]' \
  --query "Vpc.VpcId" --output text)

# Create subnet in VPC2
VPC2_SUBNET=$(aws ec2 create-subnet \
  --vpc-id $VPC2_ID \
  --cidr-block 10.1.1.0/24 \
  --availability-zone us-east-1a \
  --query "Subnet.SubnetId" --output text)

# Create peering connection
PEERING_ID=$(aws ec2 create-vpc-peering-connection \
  --vpc-id $VPC_ID \
  --peer-vpc-id $VPC2_ID \
  --tag-specifications 'ResourceType=vpc-peering-connection,Tags=[{Key=Name,Value=vpc1-to-vpc2}]' \
  --query "VpcPeeringConnection.VpcPeeringConnectionId" \
  --output text)

echo "Peering Connection ID: $PEERING_ID"

# Accept the peering connection
aws ec2 accept-vpc-peering-connection \
  --vpc-peering-connection-id $PEERING_ID

# Add routes in both VPCs' route tables to route through peering
# VPC1 → VPC2
aws ec2 create-route \
  --route-table-id $PUB_RT \
  --destination-cidr-block 10.1.0.0/16 \
  --vpc-peering-connection-id $PEERING_ID

# Get VPC2's main route table
VPC2_RT=$(aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=$VPC2_ID" "Name=association.main,Values=true" \
  --query "RouteTables[0].RouteTableId" --output text)

# VPC2 → VPC1
aws ec2 create-route \
  --route-table-id $VPC2_RT \
  --destination-cidr-block 10.0.0.0/16 \
  --vpc-peering-connection-id $PEERING_ID

echo "VPC Peering configured! Instances in both VPCs can now communicate."
```

---

### 🧪 Lab 6: Create a Network ACL (NACL) — 10 minutes

**Goal:** Add a subnet-level firewall blocking a specific IP range

```bash
# Create custom NACL
NACL_ID=$(aws ec2 create-network-acl \
  --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=network-acl,Tags=[{Key=Name,Value=custom-nacl}]' \
  --query "NetworkAcl.NetworkAclId" \
  --output text)

echo "NACL ID: $NACL_ID"

# Add inbound rules (NACLs are stateless — need both inbound AND outbound!)
# Rule 100: Allow HTTP from anywhere
aws ec2 create-network-acl-entry \
  --network-acl-id $NACL_ID \
  --rule-number 100 \
  --protocol tcp \
  --rule-action allow \
  --ingress \
  --cidr-block 0.0.0.0/0 \
  --port-range From=80,To=80

# Rule 200: Allow HTTPS from anywhere
aws ec2 create-network-acl-entry \
  --network-acl-id $NACL_ID \
  --rule-number 200 \
  --protocol tcp \
  --rule-action allow \
  --ingress \
  --cidr-block 0.0.0.0/0 \
  --port-range From=443,To=443

# Rule 300: DENY traffic from a malicious IP range
aws ec2 create-network-acl-entry \
  --network-acl-id $NACL_ID \
  --rule-number 300 \
  --protocol -1 \
  --rule-action deny \
  --ingress \
  --cidr-block 192.0.2.0/24

# Rule 32766: Allow all other traffic (high number = lower priority)
aws ec2 create-network-acl-entry \
  --network-acl-id $NACL_ID \
  --rule-number 32766 \
  --protocol -1 \
  --rule-action allow \
  --ingress \
  --cidr-block 0.0.0.0/0

# Add outbound rule (stateless — must add!)
aws ec2 create-network-acl-entry \
  --network-acl-id $NACL_ID \
  --rule-number 100 \
  --protocol -1 \
  --rule-action allow \
  --egress \
  --cidr-block 0.0.0.0/0

# Associate NACL with public subnet
aws ec2 associate-network-acl \
  --network-acl-id $NACL_ID \
  --subnet-id $PUB_SUBNET_1
```

---

### 🧪 Lab 7: VPC Flow Logs — Enable Network Monitoring (10 minutes)

**Goal:** Capture all network traffic metadata in your VPC (useful for security auditing)

```bash
# Create CloudWatch Log Group for flow logs
aws logs create-log-group --log-group-name /aws/vpc/flow-logs

# Create IAM role for VPC Flow Logs
cat > vpc-flow-logs-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {"Service": "vpc-flow-logs.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

FLOW_LOGS_ROLE=$(aws iam create-role \
  --role-name VPCFlowLogsRole \
  --assume-role-policy-document file://vpc-flow-logs-trust.json \
  --query "Role.Arn" --output text)

# Attach CloudWatch Logs policy
aws iam attach-role-policy \
  --role-name VPCFlowLogsRole \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchLogsFullAccess

# Enable flow logs on VPC
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids $VPC_ID \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flow-logs \
  --deliver-logs-permission-arn $FLOW_LOGS_ROLE

echo "VPC Flow Logs enabled! Check CloudWatch Logs for traffic data."
```

---

## 🧹 Cleanup (IMPORTANT — NAT Gateway Charges Money!)

```bash
# ⚠️ NAT Gateway costs ~$0.045/hour + $0.045/GB data — DELETE when done!

# Terminate EC2 instances first
aws ec2 terminate-instances --instance-ids $BASTION_ID $PRIVATE_ID

# Delete NAT Gateway
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_GW

# Wait for NAT Gateway to delete
aws ec2 wait nat-gateway-deleted --nat-gateway-ids $NAT_GW

# Release Elastic IP
aws ec2 release-address --allocation-id $NAT_EIP

# Detach and delete Internet Gateway
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID

# Delete subnets
aws ec2 delete-subnet --subnet-id $PUB_SUBNET_1
aws ec2 delete-subnet --subnet-id $PUB_SUBNET_2
aws ec2 delete-subnet --subnet-id $PRIV_SUBNET_1
aws ec2 delete-subnet --subnet-id $PRIV_SUBNET_2

# Delete route tables (not main one)
aws ec2 delete-route-table --route-table-id $PUB_RT
aws ec2 delete-route-table --route-table-id $PRIV_RT

# Delete security groups
aws ec2 delete-security-group --group-id $PUB_SG
aws ec2 delete-security-group --group-id $PRIV_SG

# Finally delete the VPC
aws ec2 delete-vpc --vpc-id $VPC_ID
aws ec2 delete-vpc --vpc-id $VPC2_ID

echo "Cleanup complete!"
```

---

## 📝 VPC Summary Cheat Sheet

```
VPC         → Your private network in AWS
CIDR        → IP range of VPC (e.g., 10.0.0.0/16)
Subnet      → Subdivision of VPC in one AZ (public or private)
IGW         → Door to internet for PUBLIC subnets
NAT Gateway → One-way internet access for PRIVATE subnets (no inbound)
Route Table → Traffic routing rules per subnet
Security Group → Stateful firewall per resource
NACL        → Stateless firewall per subnet (allow + deny)

Public Subnet:  has route 0.0.0.0/0 → IGW
Private Subnet: has route 0.0.0.0/0 → NAT Gateway

Bastion Host → Jump server in public subnet to SSH into private resources
VPC Peering  → Direct connection between two VPCs
Flow Logs    → Network traffic audit logs
```

---

## ✅ Self-Check Questions

1. What is the difference between a public subnet and private subnet?
2. What is the role of an Internet Gateway vs a NAT Gateway?
3. Why are Security Groups called "stateful" and NACLs "stateless"?
4. What is a bastion host and why is it used?
5. If an EC2 in a private subnet can reach the internet but the internet can't reach it directly — how is that achieved?
6. Why should production databases always be in private subnets?
7. What does `0.0.0.0/0` mean in a route table or security group rule?

---

## 🔗 Next Steps

- **Next File:** `04-S3.md` — Store files, host static websites, and access S3 from your VPC
- **Upcoming:** Connect EC2 in your custom VPC to S3 using VPC Endpoints (no internet needed!)

---

*Week 1 | Day 3 | VPC Complete ✅*
