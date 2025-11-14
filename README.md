# ECS Fargate Backend Deployment

CloudFormation template for deploying a containerized backend application on AWS ECS Fargate.

## Overview

This template creates a complete ECS infrastructure including:

- ECS Cluster with Container Insights
- Fargate Task Definition
- ECS Service
- IAM Roles for task execution
- Security Groups for network access

## Prerequisites

- AWS Account with appropriate permissions
- ECR repository with your container image
- VPC with public subnets

## Parameters

### Required Parameters

- **VpcId**: The VPC ID where the ECS service will be deployed
- **SubnetIds**: List of subnet IDs for ECS tasks (comma-separated)
- **ECRImageUri**: Full URI of your ECR image

### Optional Parameters

- **ContainerPort**: Port your application listens on (default: 8080)
- **ContainerName**: Name for the container (default: backend-container)
- **ClusterName**: Name for the ECS cluster (default: backend-cluster)
- **ServiceName**: Name for the ECS service (default: backend-service)
- **DesiredCount**: Number of tasks to run (default: 1, min: 1, max: 3)
- **TaskCpu**: CPU units for the task (default: 512)
- **TaskMemory**: Memory in MB (default: 512)

## Notes

- ECS tasks are assigned public IPs (AssignPublicIp: ENABLED)
- Security group allows inbound traffic on ports 80 and 8080
- Container health check endpoint: /health on port 8080
- ECS Exec is enabled for debugging running tasks
- Deployment circuit breaker is enabled for automatic rollback on failures

## Screenshots

<img width="1920" height="1080" alt="Screenshot (61)" src="https://github.com/user-attachments/assets/0ff1b65c-74bf-43db-af7d-79f19db9a852" />
<img width="1920" height="1080" alt="Screenshot (62)" src="https://github.com/user-attachments/assets/21ba3b12-0ab2-4514-8b2e-85e9c36f103a" />
<img width="1920" height="1080" alt="Screenshot (63)" src="https://github.com/user-attachments/assets/44665439-bed7-4ba7-8018-f1019746b19c" />
<img width="1920" height="1080" alt="Screenshot (64)" src="https://github.com/user-attachments/assets/21c12fe4-a066-45f2-bb6b-e4799a772e4c" />
<img width="1920" height="1080" alt="Screenshot (65)" src="https://github.com/user-attachments/assets/55af9aec-c051-48a1-89d7-953bf7798bec" />


