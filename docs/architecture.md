# System Architecture

## Overview
This architecture implements a cost-optimized, secure, and scalable GraphQL serverless platform on AWS:
- **Frontend**: React (Vite + TypeScript) hosted in a private **Amazon S3** bucket behind **Amazon CloudFront** with Origin Access Control (OAC) and **ACM SSL/TLS**.
- **API & Compute**: **API Gateway (HTTP + WebSocket)** invokes TypeScript **AWS Lambda** functions managed by **Serverless Framework**.
- **Private GraphQL Tier**: **AWS ECS Fargate** runs a containerized `graphql-yoga` server inside **private subnets**, fronted by an **internal ALB** accessible only from the Lambda security group.
- **Database**: **Amazon RDS for PostgreSQL** in **private subnets**, encrypted at rest, accessible only from Lambda and ECS Fargate security groups.
- **Security & Observability**: **AWS Secrets Manager** stores DB credentials and internal API keys; **AWS CloudWatch** collects logs, metrics, and triggers **SNS** alarms.

## Network & Service Topology

```mermaid
flowchart TB
    subgraph Edge["Edge & CDN"]
        User["Browser"] -->|HTTPS + ACM SSL| CF["CloudFront Distribution"]
        CF -->|OAC SigV4| S3["Private S3 Bucket (React App)"]
    end

    subgraph Serverless["API Gateway & Lambda"]
        User -->|HTTPS POST /graphql| HTTPAPI["API Gateway HTTP API"]
        User -->|WSS /subscribe| WSAPI["API Gateway WebSocket API"]
        HTTPAPI --> QLambda["Lambda: graphqlQuery"]
        HTTPAPI --> MLambda["Lambda: graphqlMutation"]
        WSAPI --> WSLambda["Lambda: wsConnect / wsDisconnect / wsSubscribe"]
    end

    subgraph VPC["VPC (10.20.0.0/16) - Private Subnets"]
        QLambda -->|Port 80| IntALB["Internal ALB"]
        MLambda -->|Port 80| IntALB
        IntALB -->|Port 4000| ECS["ECS Fargate: Private GraphQL Server"]
        ECS -->|Port 5432| RDS[("RDS PostgreSQL (Private)")]
        QLambda -->|Port 5432| RDS
        MLambda -->|Port 5432| RDS
        WSLambda -->|Port 5432| RDS
    end

    subgraph Platform["Security, Secrets & Monitoring"]
        SM["AWS Secrets Manager"]
        CW["CloudWatch Logs & Alarms"]
        SNS["SNS Alert Topic"]
        QLambda -.-> SM
        ECS -.-> SM
        ECS -.-> CW
        QLambda -.-> CW
        RDS -.-> CW
        CW --> SNS
    end
```
