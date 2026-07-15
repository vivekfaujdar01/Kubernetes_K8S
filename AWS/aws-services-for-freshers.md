# ☁️ AWS Services You Must Know as a Fresher (DevOps + MERN Background)

> **Your Background:** MERN Stack | Docker | Jenkins | GitHub Actions | Kubernetes  
> **Goal:** Understand which AWS services map to what you already know and what's new to learn.

---

## 📌 How to Use This Guide

Since you already know containerization (Docker), orchestration (Kubernetes), CI/CD (Jenkins, GitHub Actions), and full-stack development (MERN), this guide maps your existing knowledge to AWS equivalents and highlights what's genuinely new to learn.

---

## 🗂️ CATEGORY 1 — Compute (You'll Use These the Most)

### 1. EC2 — Elastic Compute Cloud
- **What it is:** Virtual machines (like your local Linux server) on the cloud.
- **Why you need it:** Deploy backend (Node.js/Express) apps, set up Jenkins master/agents, run Docker containers manually.
- **Key concepts to learn:**
  - Instance types (t2.micro for free tier)
  - Key Pairs (SSH access)
  - Security Groups (firewall rules)
  - AMI (Amazon Machine Image — like a snapshot/template)
  - Elastic IP (fixed public IP)
- **Relates to:** Your local machine or VM where you run Docker/Node.js

---

### 2. ECS — Elastic Container Service
- **What it is:** AWS-managed container orchestration (like a simpler Kubernetes).
- **Why you need it:** Run Docker containers without managing Kubernetes clusters manually.
- **Key concepts to learn:**
  - Task Definition (like a docker-compose file)
  - Service (keeps containers running)
  - Fargate (serverless mode — no EC2 needed)
  - ECR integration (pull images from AWS registry)
- **Relates to:** Docker + docker-compose you already know

---

### 3. EKS — Elastic Kubernetes Service
- **What it is:** AWS-managed Kubernetes cluster.
- **Why you need it:** This is directly your Kubernetes knowledge on AWS cloud.
- **Key concepts to learn:**
  - Creating a cluster via eksctl or AWS Console
  - Node Groups (EC2 instances that run pods)
  - kubectl works exactly the same
  - IAM roles for service accounts (IRSA)
  - Integration with ALB Ingress Controller
- **Relates to:** Everything you know in Kubernetes — just managed by AWS

---

### 4. Lambda — Serverless Functions
- **What it is:** Run code without any server — event-driven, pay per execution.
- **Why you need it:** Trigger actions on S3 uploads, API responses, scheduled jobs.
- **Key concepts to learn:**
  - Function handler
  - Triggers (API Gateway, S3, DynamoDB Streams)
  - Environment variables
  - Layers (shared dependencies)
- **Relates to:** Lightweight backend logic (like a Node.js function, no Express server needed)

---

## 🗂️ CATEGORY 2 — Storage

### 5. S3 — Simple Storage Service
- **What it is:** Unlimited object storage (files, images, backups, static websites).
- **Why you need it:** Store Docker image layers (via ECR), store build artifacts, host React frontend, store logs.
- **Key concepts to learn:**
  - Buckets and Objects
  - Bucket Policies and ACLs
  - Static Website Hosting (host your React build here!)
  - Versioning and Lifecycle policies
  - Pre-signed URLs (temporary access)
- **Relates to:** Like a cloud hard drive for your MERN app's static files

---

### 6. EBS — Elastic Block Store
- **What it is:** Persistent disk storage attached to EC2 instances (like your hard drive).
- **Why you need it:** Store database data, application files on EC2.
- **Key concepts to learn:**
  - Volume types (gp3, io1)
  - Snapshots (backups)
  - Mounting to EC2
- **Relates to:** Kubernetes Persistent Volumes (PV/PVC) concept

---

### 7. EFS — Elastic File System
- **What it is:** Shared file storage accessible by multiple EC2/containers simultaneously.
- **Why you need it:** Shared storage across multiple pods/containers (like NFS).
- **Relates to:** Kubernetes ReadWriteMany PVC storage

---

## 🗂️ CATEGORY 3 — Networking

### 8. VPC — Virtual Private Cloud
- **What it is:** Your private, isolated network on AWS.
- **Why you need it:** Everything runs inside a VPC. Understanding it is critical for security.
- **Key concepts to learn:**
  - Subnets (Public vs Private)
  - Internet Gateway (for public access)
  - NAT Gateway (private subnet internet access)
  - Route Tables
  - Security Groups vs NACLs
- **Relates to:** Kubernetes networking namespaces and network policies

---

### 9. Route 53
- **What it is:** AWS DNS service and domain registrar.
- **Why you need it:** Point your domain to your EC2/EKS/CloudFront.
- **Key concepts to learn:**
  - Hosted Zones
  - A, CNAME, Alias records
  - Health checks and failover routing

---

### 10. CloudFront
- **What it is:** CDN (Content Delivery Network) — delivers content from edge locations worldwide.
- **Why you need it:** Fast delivery of your React frontend hosted on S3.
- **Key concepts to learn:**
  - Distribution and Origins
  - Cache behaviors
  - SSL/TLS with ACM (AWS Certificate Manager)
- **Relates to:** Serving your React app globally with low latency

---

### 11. ALB — Application Load Balancer
- **What it is:** Distributes incoming traffic to multiple targets (EC2, containers, Lambda).
- **Why you need it:** Used with EKS (Ingress), ECS services, and EC2 fleets.
- **Key concepts to learn:**
  - Listeners and Target Groups
  - Path-based and Host-based routing
  - Health checks
  - Integration with EKS Ingress Controller
- **Relates to:** Kubernetes Ingress controller you've used

---

## 🗂️ CATEGORY 4 — CI/CD & DevOps (Maps Directly to Your Skills)

### 12. CodeCommit
- **What it is:** AWS-managed Git repository (like GitHub on AWS).
- **Why you need it:** Store code privately within AWS ecosystem.
- **Relates to:** GitHub / GitLab you already use
- **Note:** GitHub is still preferred in industry; know this exists but prioritize GitHub Actions + AWS integration.

---

### 13. CodeBuild
- **What it is:** Fully managed build service (like Jenkins build agent or GitHub Actions runner).
- **Why you need it:** Build Docker images, run tests, compile code — all managed.
- **Key concepts to learn:**
  - `buildspec.yml` (like Jenkinsfile or GitHub Actions workflow)
  - Build environments
  - Integration with ECR to push images
- **Relates to:** Jenkins pipeline stages / GitHub Actions jobs

---

### 14. CodeDeploy
- **What it is:** Automated deployment service to EC2, Lambda, ECS.
- **Why you need it:** Deploy your app to EC2 or ECS automatically.
- **Key concepts to learn:**
  - `appspec.yml`
  - Deployment types (Rolling, Blue/Green, Canary)
- **Relates to:** Kubernetes rolling updates / blue-green deployments

---

### 15. CodePipeline
- **What it is:** Full CI/CD pipeline orchestrator (Source → Build → Test → Deploy).
- **Why you need it:** Connects CodeCommit/GitHub → CodeBuild → CodeDeploy in one pipeline.
- **Relates to:** Jenkins pipeline / GitHub Actions workflow end-to-end
- **Tip:** You can trigger CodePipeline from a GitHub push — useful to know!

---

### 16. ECR — Elastic Container Registry
- **What it is:** AWS Docker image registry (like Docker Hub, but private and within AWS).
- **Why you need it:** Store Docker images and pull them in ECS/EKS.
- **Key concepts to learn:**
  - Push/pull commands (similar to Docker Hub)
  - Image scanning for vulnerabilities
  - Lifecycle policies (auto-delete old images)
- **Relates to:** Docker Hub you've used — same concept, private AWS version

---

## 🗂️ CATEGORY 5 — Database

### 17. RDS — Relational Database Service
- **What it is:** Managed SQL databases (MySQL, PostgreSQL, etc.) — no server management.
- **Why you need it:** Production-grade database for your MERN backend (replacing local MongoDB with SQL or managed DB).
- **Key concepts to learn:**
  - Instance types and Multi-AZ (high availability)
  - Automated backups and snapshots
  - Parameter groups
  - Connecting from EC2/EKS (via private VPC)

---

### 18. DynamoDB
- **What it is:** AWS fully managed NoSQL database (like MongoDB, but AWS-native).
- **Why you need it:** Serverless, scales automatically — great for Lambda backends.
- **Key concepts to learn:**
  - Tables, Items, Attributes
  - Partition Key and Sort Key
  - DynamoDB Streams (trigger Lambda on data change)
- **Relates to:** MongoDB concepts you know — similar NoSQL idea

---

### 19. ElastiCache
- **What it is:** Managed in-memory caching (Redis or Memcached).
- **Why you need it:** Cache API responses, session management in your Node.js backend.
- **Relates to:** Redis you may have used locally with MERN stack

---

### 20. DocumentDB
- **What it is:** AWS-managed MongoDB-compatible database.
- **Why you need it:** If you want MongoDB on AWS without managing it yourself.
- **Relates to:** MongoDB — your MERN stack database, just managed

---

## 🗂️ CATEGORY 6 — Security & Identity

### 21. IAM — Identity and Access Management
- **What it is:** Controls WHO can do WHAT in AWS (users, roles, permissions).
- **Why you need it:** THE most important AWS concept. Every service interaction uses IAM.
- **Key concepts to learn:**
  - Users, Groups, Roles, Policies
  - Least Privilege Principle
  - Service Roles (EC2, Lambda, EKS assuming roles)
  - Policy types (Managed vs Inline)
  - Access Keys (for CLI/SDK access)
- **PRIORITY:** Learn this first before anything else!

---

### 22. Secrets Manager
- **What it is:** Securely store and rotate secrets (DB passwords, API keys).
- **Why you need it:** Don't hardcode secrets in your Node.js `.env` — store them in Secrets Manager.
- **Relates to:** Kubernetes Secrets / GitHub Actions secrets

---

### 23. ACM — AWS Certificate Manager
- **What it is:** Free SSL/TLS certificate management for AWS services.
- **Why you need it:** HTTPS for your CloudFront, ALB, API Gateway.
- **Relates to:** Let's Encrypt certificates you may have used

---

## 🗂️ CATEGORY 7 — Monitoring & Logging

### 24. CloudWatch
- **What it is:** AWS monitoring, logging, and alerting service.
- **Why you need it:** Monitor EC2, EKS, Lambda logs and metrics. Set alarms.
- **Key concepts to learn:**
  - Log Groups and Log Streams
  - Metrics and Dashboards
  - Alarms (trigger notifications or auto-scaling)
  - CloudWatch Agent (push EC2 logs to CloudWatch)
- **Relates to:** Like Prometheus + Grafana + ELK stack (Kubernetes monitoring)

---

### 25. CloudTrail
- **What it is:** Audit log of every API call made in your AWS account.
- **Why you need it:** Security auditing — who did what and when.
- **Relates to:** Git commit history, but for all AWS actions

---

## 🗂️ CATEGORY 8 — Infrastructure as Code

### 26. CloudFormation
- **What it is:** AWS native IaC (Infrastructure as Code) using JSON/YAML templates.
- **Why you need it:** Provision AWS resources automatically (like Kubernetes YAML manifests).
- **Relates to:** Kubernetes YAML manifests — define desired state, AWS provisions it

---

### 27. Terraform (Third-Party but Essential)
- **What it is:** Multi-cloud IaC tool — most popular in the industry.
- **Why you need it:** Almost every DevOps job requires Terraform knowledge.
- **Key concepts to learn:**
  - `main.tf`, `variables.tf`, `outputs.tf`
  - `terraform init`, `plan`, `apply`, `destroy`
  - Remote state with S3 backend
  - Modules (reusable components)
- **Note:** Not AWS-native, but critical for real DevOps work

---

## 🗂️ CATEGORY 9 — API & Messaging

### 28. API Gateway
- **What it is:** Create, manage, and expose REST/WebSocket APIs backed by Lambda or HTTP.
- **Why you need it:** Build serverless APIs (Lambda functions exposed as REST endpoints).
- **Relates to:** Express.js routing — but serverless

---

### 29. SQS — Simple Queue Service
- **What it is:** Managed message queue for decoupling services (like RabbitMQ).
- **Why you need it:** Async communication between microservices (e.g., order placed → process payment).
- **Relates to:** Message queue concept in distributed systems

---

### 30. SNS — Simple Notification Service
- **What it is:** Pub/Sub messaging — send notifications to email, SMS, Lambda, SQS.
- **Why you need it:** Send alerts, trigger workflows, fan-out messages to multiple services.

---

## 🗂️ CATEGORY 10 — Auto Scaling & High Availability

### 31. Auto Scaling Groups (ASG)
- **What it is:** Automatically add/remove EC2 instances based on traffic/load.
- **Why you need it:** Handle traffic spikes without manual intervention.
- **Relates to:** Kubernetes Horizontal Pod Autoscaler (HPA)

---

## 📊 Priority Learning Order for Freshers

| Priority | Service | Reason |
|----------|---------|--------|
| 🔴 Must Know | IAM | Every AWS action needs it |
| 🔴 Must Know | EC2 | Core compute, runs everything |
| 🔴 Must Know | S3 | Used everywhere — storage, hosting, artifacts |
| 🔴 Must Know | VPC | Networking foundation |
| 🔴 Must Know | EKS | Direct use of your Kubernetes skills |
| 🔴 Must Know | ECR | Docker images on AWS |
| 🔴 Must Know | CloudWatch | Monitoring and logs |
| 🟠 Should Know | ECS + Fargate | Simpler container alternative to EKS |
| 🟠 Should Know | RDS / DynamoDB | Database services |
| 🟠 Should Know | ALB | Load balancing for EKS/ECS |
| 🟠 Should Know | CodeBuild / CodePipeline | CI/CD on AWS (maps to Jenkins/GitHub Actions) |
| 🟠 Should Know | CloudFront + Route 53 | Production web app delivery |
| 🟠 Should Know | Secrets Manager | Security best practices |
| 🟡 Good to Know | Lambda | Serverless — growing in importance |
| 🟡 Good to Know | API Gateway | Serverless APIs |
| 🟡 Good to Know | SQS / SNS | Messaging / async patterns |
| 🟡 Good to Know | CloudFormation / Terraform | IaC — very important for senior roles |
| 🟡 Good to Know | Auto Scaling Groups | HA and scaling |

---

## 🗺️ Your MERN + DevOps Stack → AWS Equivalents

| What You Know | AWS Equivalent |
|---------------|---------------|
| Docker | ECS / EKS / ECR |
| Docker Hub | ECR (Elastic Container Registry) |
| Kubernetes | EKS (Elastic Kubernetes Service) |
| Jenkins / GitHub Actions | CodePipeline + CodeBuild |
| Local MongoDB | DynamoDB / DocumentDB / RDS |
| React Frontend | S3 + CloudFront |
| Node.js/Express Backend | EC2 / ECS / Lambda + API Gateway |
| Redis (caching) | ElastiCache |
| Nginx Ingress | ALB (Application Load Balancer) |
| Kubernetes Secrets | Secrets Manager / Parameter Store |
| Prometheus + Grafana | CloudWatch |
| Kubernetes HPA | Auto Scaling Groups |
| `.env` files | Secrets Manager / Systems Manager Parameter Store |
| kubectl | Same kubectl, just pointed to EKS |
| Helm | Same Helm works on EKS |

---

## 🚀 Recommended Learning Path

```
Week 1-2:  IAM + EC2 + VPC + S3  (Core Foundations)
Week 3:    ECR + ECS/EKS          (Containerization - Your Strength)
Week 4:    RDS + ElastiCache      (Databases)
Week 5:    ALB + CloudFront + Route 53  (Networking & Delivery)
Week 6:    CodeBuild + CodePipeline     (CI/CD - Maps to Jenkins/GitHub Actions)
Week 7:    CloudWatch + Secrets Manager (Monitoring & Security)
Week 8:    Lambda + API Gateway         (Serverless)
Week 9+:   Terraform + Advanced EKS     (IaC & Production-grade K8S)
```

---

## 💡 Pro Tips for Freshers

1. **Start with AWS Free Tier** — Most services have free usage for 12 months.
2. **Get AWS Certified** — Start with **AWS Certified Cloud Practitioner**, then **AWS Solutions Architect Associate**.
3. **Use eksctl** — Easiest way to create an EKS cluster from CLI (you'll feel right at home from kubectl).
4. **GitHub Actions + AWS** — You can connect GitHub Actions to AWS using OIDC (no access keys needed!) — a very in-demand skill.
5. **Terraform > CloudFormation** — Industry prefers Terraform; learn it after basics.
6. **Practice on real projects** — Deploy your MERN app on AWS: React on S3+CloudFront, Node.js on ECS/EKS, MongoDB on DocumentDB or Atlas.
7. **Always clean up resources** — Set billing alerts to avoid unexpected charges.

---

## 📚 Free Resources

- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Skill Builder](https://skillbuilder.aws/) — Free official AWS courses
- [KodeKloud AWS Courses](https://kodekloud.com/) — Hands-on labs
- [TechWorld with Nana - AWS for Beginners](https://www.youtube.com/@TechWorldwithNana)
- [AWS Documentation](https://docs.aws.amazon.com/)
- [Terraform AWS Provider Docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

---

*Last Updated: July 2026 | Tailored for: MERN + Docker + Jenkins + GitHub Actions + Kubernetes background*
