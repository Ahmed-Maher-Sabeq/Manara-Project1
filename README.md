# Project 1: Scalable Web Application with ALB and Auto Scaling

![Architecture diagram]
<img width="891" height="483" alt="459401961-fd920870-a66b-45a3-8c38-954855eff6d4" src="https://github.com/user-attachments/assets/ae5925b4-3d05-4ddd-ba31-b2dce4d4de22" />


**Architecture:** EC2-based, 3-tier

## Overview

This project deploys a web application on AWS using EC2 instances behind an Application Load Balancer, with an Auto Scaling Group handling capacity. The goal is a setup that stays available when an instance or an entire Availability Zone fails, scales up and down with traffic, and follows sensible security and cost practices.

The example workload is an online clothing store, which makes it easy to see what each tier is responsible for.

## AWS Services Used

- **EC2:** Hosts the web application on virtual servers.
- **Application Load Balancer (ALB):** Spreads incoming requests across healthy instances.
- **Auto Scaling Group (ASG):** Adds or removes instances based on demand.
- **Amazon RDS (optional):** MySQL or PostgreSQL database running in Multi-AZ mode.
- **IAM:** Roles that give instances only the access they need.
- **CloudWatch and SNS:** Metrics, alarms, and notifications.
- **Systems Manager (SSM):** Shell access to instances without a bastion host.
- **S3, CloudFront, and WAF:** Static asset storage, content caching, and request filtering.

## Architecture

The application is split into three tiers. Each tier lives in its own subnets and can only be reached by the tier directly above it.

### 1. Web Tier (Presentation)

This is what customers see and interact with. In the clothing store, it covers browsing the catalog, opening a product page, adding items to a cart, and starting checkout. Traffic reaches this tier through CloudFront and the ALB, which sits in the public subnets.

### 2. Application Tier (Business Logic)

This tier does the actual work behind the interface: handling login and accounts, managing the product catalog, processing orders and payments, and keeping inventory counts correct. The instances here run in private subnets and are managed by the Auto Scaling Group.

### 3. Data Tier (Database)

All persistent data lives here: product records, customer profiles, order history, and payment details. The database sits in isolated private subnets with no route to the internet, and only the application tier can connect to it.

## Key Components

### Networking

1. **VPC and Subnets:** The network is divided into public and private subnets across at least two Availability Zones, so each tier is isolated from the others and the app survives the loss of one zone.
2. **NAT Gateways and Route Tables:** Let instances in private subnets reach the internet for updates and packages without being exposed to inbound traffic. Each private subnet's route table points outbound traffic at a NAT gateway, while public subnets route through an internet gateway.
3. **Security Groups:** Each tier gets its own security group. The ALB accepts HTTP/HTTPS from the internet, the application instances accept traffic only from the ALB, and the database accepts connections only from the application instances.

### Compute and Scaling

4. **Auto Scaling Groups and Load Balancers:** The ASG keeps a minimum number of instances running, replaces unhealthy ones, and adds capacity when load rises. The ALB runs health checks and only sends traffic to instances that pass them.
5. **Launch Template:** Defines the AMI, instance type, instance profile, and user data script so that every new instance comes up configured the same way.

### Access and Security

6. **AWS Systems Manager (SSM):** Provides shell access to instances through Session Manager, so there is no bastion host and no open SSH port, which shrinks the attack surface.
7. **AWS WAF:** Filters out common web attacks such as SQL injection and cross-site scripting before they reach the application.
8. **IAM Roles:** The EC2 instance role lets instances talk to other AWS services without storing credentials on the machine.
   - `AmazonSSMManagedInstanceCore` for Systems Manager session access
   - `AmazonS3ReadOnlyAccess` so instances can pull assets from S3
   - CloudWatch permissions so instances can send metrics and logs

### Storage and Delivery

9. **Amazon S3:** Stores static assets and backups. Access goes through a VPC endpoint, so the traffic never crosses the public internet.
10. **Amazon CloudFront:** Caches content at edge locations close to users, which lowers latency and reduces load on the origin servers.

### Monitoring and Alerts

11. **CloudWatch:** Collects CPU, network, and request metrics and drives the scaling policies through alarms.
12. **SNS (Simple Notification Service):** Sends alerts for scaling events, failed health checks, and security issues. Publishing to a topic requires the `sns:Publish` permission.

## How Scaling Works

The Auto Scaling Group uses a target tracking policy based on average CPU utilization. When average CPU stays above the target, the group launches more instances. When it stays well below, the group terminates extras to save cost. The ALB registers new instances automatically once they pass their health check, and stops sending traffic to instances that are being removed.

Scaling activity triggers an SNS notification so changes in capacity are visible without having to watch the console.

## Security Design

- Application and database instances have no public IP addresses.
- No SSH port is open anywhere; all administration goes through SSM Session Manager.
- Security groups follow the principle of least privilege, with each tier only allowing traffic from the tier in front of it.
- WAF sits in front of the application to block common exploit patterns.
- Traffic to S3 stays on the AWS network through a VPC endpoint.
- IAM roles replace long-lived access keys.

## Deployment Steps

1. Create the VPC with public and private subnets in two Availability Zones.
2. Attach an internet gateway and create NAT gateways, then configure the route tables.
3. Create the security groups for the ALB, application tier, and database.
4. Create the IAM role and instance profile for the EC2 instances.
5. Create the S3 bucket and the VPC endpoint for S3.
6. Build a launch template with the user data script that installs and starts the web application.
7. Create the target group and the Application Load Balancer.
8. Create the Auto Scaling Group using the launch template, attached to the target group.
9. Set up the scaling policy, CloudWatch alarms, and the SNS topic.
10. Create the RDS instance in the database subnets with Multi-AZ enabled (optional).
11. Put CloudFront in front of the ALB and attach the WAF web ACL.

## Testing

- Open the CloudFront URL and confirm the application loads.
- Terminate one instance manually and confirm the ASG replaces it and the site stays up.
- Generate CPU load on an instance and confirm the group scales out.
- Connect to an instance with Session Manager to confirm access works without SSH.
- Send a test SQL injection string to confirm WAF blocks it.

## Cost Optimization

- The ASG scales down during low traffic so you are not paying for idle instances.
- CloudFront caching reduces the number of requests that reach EC2.
- Serving static files from S3 keeps them off the application instances.
- Right-sized instance types and a small minimum capacity keep the baseline low.
- Remember that NAT gateways and Multi-AZ RDS are billed hourly, so tear them down when you are done testing.

## Cleanup

To avoid ongoing charges, delete the resources in reverse order: CloudFront distribution, WAF web ACL, Auto Scaling Group, load balancer and target group, RDS instance, NAT gateways, VPC endpoint, and finally the VPC itself.

## What This Project Demonstrates

- Designing a multi-tier network with proper isolation between layers
- Building a highly available setup across multiple Availability Zones
- Using Auto Scaling and load balancing to handle changing demand
- Securing access with IAM roles, SSM, security groups, and WAF
- Monitoring a workload with CloudWatch and alerting with SNS
