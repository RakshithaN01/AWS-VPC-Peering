# AWS VPC Peering Project

## Project Overview

This project demonstrates private communication between two Amazon Virtual Private Clouds (VPCs) using AWS VPC Peering. It includes subnet configuration, route tables, security groups, EC2 instances, and secure access through a Bastion Host.

## Objectives

- Create and configure two AWS VPCs.
- Configure public and private subnets.
- Establish a VPC peering connection.
- Configure route tables and security groups.
- Access private EC2 instances through a Bastion Host using SSH.
- Verify connectivity using ICMP ping tests.
- Test how security group rules affect network communication.

## AWS Architecture

The project consists of:

- **VPC A:** `ewb-vpc-a` — `10.10.0.0/16`
- **VPC B:** `ewb-vpc-b` — `10.20.0.0/16`
- **Bastion Host:** `10.10.1.10`
- **App-A:** `10.10.2.10`
- **App-B:** `10.20.1.10`
- **VPC Peering:** `ewb-a-b-peer`

The Bastion Host is located in the public subnet of VPC A. App-A and App-B are located in private subnets. Route tables direct traffic through the peering connection, while security groups control permitted traffic.

## AWS Services and Tools

- Amazon VPC
- Amazon EC2
- VPC Peering
- Route Tables
- Security Groups
- Internet Gateway
- MobaXterm and SSH

## Testing and Results

- App-A to App-B: 4 packets received, 0% packet loss.
- App-B to App-A: 4 packets received, 0% packet loss.
- After temporarily removing the required ICMP inbound rule on App-B, ping showed 100% packet loss.
- After restoring the rule, connectivity was successful again.

These results demonstrate the importance of correct routing and security group configuration.

## Project Documentation

The `docs/` folder contains the project report PDF.

The `screenshots/` folder contains AWS configuration screenshots and connectivity-test evidence.

## Learning Outcomes

This project provided practical experience in AWS networking, VPC Peering, route configuration, security groups, EC2 administration, SSH access, and network troubleshooting.

## Region

AWS Asia Pacific (Mumbai) — `ap-south-1`

## Author

Rakshitha N

## Internship

EWB Courses — AWS Internship