# AWS VPC Flow Logs to S3 – Network Traffic Monitoring

## Project Overview

This project demonstrates how to **capture and store network traffic logs from an AWS VPC using VPC Flow Logs and Amazon S3**.


In this project:

* Network traffic is generated from an **EC2 instance**
* **VPC Flow Logs** capture the traffic metadata
* Logs are delivered securely to **Amazon S3**
* **IAM Role and policies** ensure proper access permissions

This architecture helps in **security auditing, troubleshooting connectivity issues, and analyzing network behavior in AWS environments.**

---

# Architecture Diagram

![](./img/AWS%20VPC%20Flow%20Logs%20architecture%20diagram.png)

---

# Architecture Explanation

The architecture works as follows:

1. An **EC2 instance** generates network traffic inside the VPC.
2. The **VPC network layer** monitors traffic passing through network interfaces.
3. **VPC Flow Logs** capture metadata of the network traffic such as source IP, destination IP, ports, and action.
4. An **IAM Role** provides the required permissions for log delivery.
5. Flow logs are delivered to an **Amazon S3 bucket**.
6. The S3 bucket stores the logs in compressed `.log.gz` format for further analysis.

This setup helps teams **analyze network traffic patterns and detect potential security issues.**

---

# AWS Services Used

| Service       | Purpose                           |
| ------------- | --------------------------------- |
| Amazon VPC    | Provides isolated virtual network |
| VPC Flow Logs | Captures network traffic metadata |
| Amazon EC2    | Generates network traffic         |
| Amazon S3     | Stores network logs               |
| AWS IAM       | Provides secure permissions       |

---

# Project Architecture Flow

```
Internet Traffic
        │
        ▼
EC2 Instance
        │
        ▼
VPC Network
        │
        ▼
VPC Flow Logs
        │
        ▼
IAM Role (Log Delivery Permissions)
        │
        ▼
Amazon S3 Bucket
        │
        ▼
Stored Network Logs (.log.gz)
```

---

# Project Implementation Steps

## Step 1 – Create an S3 Bucket

Create a dedicated S3 bucket to store the VPC Flow Logs.

Example bucket name:

```
cloud-network-traffic-logs
```

Enable the following settings:

* Block all public access
* Default encryption enabled

---

## Step 2 – Configure Bucket Policy

Allow VPC Flow Logs service to write logs to the S3 bucket.

Example policy:

```json
{
 "Version": "2012-10-17",
 "Statement": [
  {
   "Sid": "VPCFlowLogsWrite",
   "Effect": "Allow",
   "Principal": {
    "Service": "vpc-flow-logs.amazonaws.com"
   },
   "Action": "s3:PutObject",
   "Resource": "arn:aws:s3:::cloud-network-traffic-logs/*"
  }
 ]
}
```

---

## Step 3 – Create IAM Role

Create an IAM role for VPC Flow Logs.

Trusted entity:

```
vpc-flow-logs.amazonaws.com
```

Attach policy allowing S3 write access.

---

## Step 4 – Enable VPC Flow Logs

Navigate to:

```
VPC → Your VPCs → Flow Logs → Create Flow Log
```

Configuration used:

| Setting              | Value                      |
| -------------------- | -------------------------- |
| Traffic Type         | All                        |
| Destination          | Amazon S3                  |
| Bucket               | cloud-network-traffic-logs |
| Log Format           | Default                    |
| Aggregation Interval | 10 minutes                 |

---

## Step 5 – Launch EC2 Instance

Launch a small EC2 instance to generate network traffic.

Instance type used:

```
t2.micro
```

---

## Step 6 – Generate Network Traffic

Connect to the EC2 instance and generate traffic using:

```
ping google.com
```

This ensures that network activity is recorded in the VPC Flow Logs.

---

# Logs Stored in S3

After enabling Flow Logs and generating traffic, logs are stored in the S3 bucket.

Example file format:

```
274213481093_vpcflowlogs_ap-south-1_fl-xxxxxxxx.log.gz
```

Path structure:

```
S3 Bucket
 └ AWSLogs
     └ Account-ID
         └ vpcflowlogs
             └ Region
                 └ Year
                     └ Month
                         └ Day
                             └ Log Files
```

---

# Sample VPC Flow Log Record

Example log entry:

```
2 274213481093 eni-abc123 172.31.12.25 142.250.194.238 443 49152 6 10 840 ACCEPT OK
```

| Field        | Description          |
| ------------ | -------------------- |
| version      | Flow log version     |
| account-id   | AWS account ID       |
| interface-id | Network interface ID |
| srcaddr      | Source IP address    |
| dstaddr      | Destination IP       |
| srcport      | Source port          |
| dstport      | Destination port     |
| protocol     | Network protocol     |
| packets      | Number of packets    |
| bytes        | Data transferred     |
| action       | ACCEPT or REJECT     |
| log-status   | Log delivery status  |

---

# Screenshots
## EC2 Instance

![](./img/ec2-instance-running.png)


## IAM Role Created

![](./img/iam-role-created.png)

## IAM Role Policy

![](./img/iam-role-policy.png)

## VPC Flow Log Configuration

![](./img/vpc-flow-log-created.png)

## Flow Log Active

![](./img/vpc-flow-log-active.png)


## EC2 Traffic Generation

![](./img/ec2-traffic-generated.png)

## Logs Stored in S3

![](./img/vpc-flow-logs-in-s3.png)
---

# Key Learnings

Through this project I gained hands-on experience with:

* AWS VPC networking
* VPC Flow Logs configuration
* IAM roles and policies
* S3 bucket permissions
* Network traffic monitoring in AWS

---

# Conclusion

This project demonstrates how **AWS VPC Flow Logs can be used to monitor and analyze network traffic within a VPC environment**.

By integrating **EC2, VPC Flow Logs, IAM roles, and Amazon S3**, organizations can build a centralized system to store and analyze network logs for **security auditing, troubleshooting, and traffic monitoring**.

---

# Author

**Neha Pawar**

DevOps & Cloud Enthusiast

GitHub:
 https://github.com/Iamnehapawar

Medium Blog: https://medium.com/@nehapawar29005

LinkedIn:
 https://www.linkedin.com/in/neha-pawar-3ba4a131b
