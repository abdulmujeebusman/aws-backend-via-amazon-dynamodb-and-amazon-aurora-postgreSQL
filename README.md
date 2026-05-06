☁️ AWS Database Architecture Project: DynamoDB & Aurora PostgreSQL

Author: Abdulmujeeb Usman | May 2026

This repository documents a personal cloud engineering project where I provisioned, queried, and managed both NoSQL (Amazon DynamoDB) and Relational (Amazon Aurora PostgreSQL) databases on AWS.

To challenge myself and gain a deeper understanding of the underlying infrastructure, I restricted this build entirely to the terminal. No AWS Management Console was used. Everything was executed via the AWS CLI v2 and the psql client using Windows PowerShell.

🧠 Challenges & Lessons Learned

DynamoDB Index Backfilling: While adding a Global Secondary Index (GSI) to an active table, I learned firsthand that index creation is not instantaneous. The table remained in an UPDATING state for 40 minutes, reinforcing the importance of planning NoSQL access patterns upfront.

Aurora Networking: Setting up Aurora via CLI requires explicitly defining Subnet and Security Groups. I initially faced psql timeout issues, which forced me to troubleshoot and properly configure my VPC Security Group to allow inbound TCP traffic on port 5432 from my local IP.

PowerShell JSON Parsing: Passing inline JSON to the AWS CLI on Windows can be tricky. I learned to properly escape inner double quotes (\") inside my JSON payloads so that PowerShell parses the CLI parameters successfully.

📋 Prerequisites & Environment Setup

If you want to reproduce this project, ensure the following are in place:

Required Tools

AWS CLI v2 installed and configured (aws configure)

An AWS account with sufficient IAM permissions

psql client installed (for Aurora PostgreSQL)

Windows PowerShell

A text editor or IDE

IAM Permissions Required

Service

Required Permissions

DynamoDB

dynamodb:* (scope down in production)

Aurora PostgreSQL

rds:*, rds-db:connect, secretsmanager:GetSecretValue

VPC / Security Groups

ec2:DescribeVpcs, ec2:DescribeSubnets, ec2:AuthorizeSecurityGroupIngress

IAM

iam:PassRole (for RDS monitoring role)

💡 Tip: All CLI commands in this guide include --region us-east-1. Replace with your preferred region throughout.

⚠️ Cost Warning: These resources incur AWS charges. Ensure you run the cleanup commands provided at the end of each section.

Part 1 — Amazon DynamoDB (NoSQL)

Key-Value Database Provisioning and Querying via CLI

Step 1: Create the DynamoDB Table

I created an Orders table configured with On-Demand billing (PAY_PER_REQUEST) to handle inserts without worrying about capacity provisioning.

1. Create the table

aws dynamodb create-table `
  --table-name Orders `
  --attribute-definitions `
      AttributeName=customerId,AttributeType=S `
      AttributeName=orderId,AttributeType=S `
  --key-schema `
      AttributeName=customerId,KeyType=HASH `
      AttributeName=orderId,KeyType=RANGE `
  --billing-mode PAY_PER_REQUEST `
  --region us-east-1


2. Verify table creation

aws dynamodb describe-table `
  --table-name Orders `
  --region us-east-1 `
  --query "Table.TableStatus"


✅ Expected Output: "ACTIVE"

Step 2: DynamoDB CRUD Operations

1. Insert seed data (Note the escaped inner quotes for PowerShell)

aws dynamodb put-item `
  --table-name Orders `
  --item '{\"customerId\": {\"S\": \"CUST-001\"}, \"orderId\": {\"S\": \"ORD-001\"}, \"status\": {\"S\": \"PENDING\"}, \"total\": {\"N\": \"149.99\"}, \"items\": {\"N\": \"3\"}, \"createdAt\": {\"S\": \"2026-04-01T10:00:00Z\"}}' `
  --region us-east-1

aws dynamodb put-item `
  --table-name Orders `
  --item '{\"customerId\": {\"S\": \"CUST-001\"}, \"orderId\": {\"S\": \"ORD-002\"}, \"status\": {\"S\": \"SHIPPED\"}, \"total\": {\"N\": \"299.50\"}, \"items\": {\"N\": \"5\"}, \"createdAt\": {\"S\": \"2026-04-05T14:30:00Z\"}}' `
  --region us-east-1


2. Query orders for a specific customer

aws dynamodb query `
  --table-name Orders `
  --key-condition-expression "customerId = :cid" `
  --expression-attribute-values '{\":cid\": {\"S\": \"CUST-001\"}}' `
  --region us-east-1


3. Update an order status

aws dynamodb update-item `
  --table-name Orders `
  --key '{\"customerId\": {\"S\": \"CUST-001\"}, \"orderId\": {\"S\": \"ORD-001\"}}' `
  --update-expression "SET #s = :newStatus, updatedAt = :ts" `
  --expression-attribute-names '{\"#s\": \"status\"}' `
  --expression-attribute-values '{\":newStatus\": {\"S\": \"PROCESSING\"}, \":ts\": {\"S\": \"2026-04-15T08:00:00Z\"}}' `
  --return-values ALL_NEW `
  --region us-east-1


Step 3: Add a Global Secondary Index (GSI)

To query orders by status without executing a full table scan, I attached a GSI.

aws dynamodb update-table `
  --table-name Orders `
  --attribute-definitions AttributeName=status,AttributeType=S `
  --global-secondary-index-updates '[{\"Create\": {\"IndexName\": \"status-index\", \"KeySchema\": [{\"AttributeName\": \"status\", \"KeyType\": \"HASH\"}], \"Projection\": {\"ProjectionType\": \"ALL\"}}}]' `
  --region us-east-1


Note: Wait for the GSI to become ACTIVE before querying.

aws dynamodb query `
  --table-name Orders `
  --index-name status-index `
  --key-condition-expression "#s = :status" `
  --expression-attribute-names '{\"#s\": \"status\"}' `
  --expression-attribute-values '{\":status\": {\"S\": \"SHIPPED\"}}' `
  --region us-east-1


DynamoDB Cleanup

aws dynamodb delete-table --table-name Orders --region us-east-1


Part 2 — Amazon Aurora PostgreSQL

Relational Database Provisioning, Networking, and ACID Transactions

Project Schema Overview

I designed a realistic e-commerce schema to practice complex JOINs, subqueries, and atomic transactions.

Table

Description

Primary Key

customers

Registered customer accounts

customer_id (UUID)

products

Product catalogue with inventory

product_id (UUID)

orders

Order header — one row per order

order_id (UUID)

order_items

Line items linking orders to products

item_id (UUID)

payments

Payment records per order

payment_id (UUID)

Step 4: Provision the Aurora Cluster

1. Create the networking infrastructure

# Create Subnet Group
aws rds create-db-subnet-group `
  --db-subnet-group-name aurora-lab-subnet-group `
  --db-subnet-group-description "Aurora lab subnet group" `
  --subnet-ids subnet-xxxxxxxx subnet-yyyyyyyy `
  --region us-east-1

# Create Security Group
aws ec2 create-security-group `
  --group-name aurora-lab-sg `
  --description "Aurora lab security group" `
  --region us-east-1

# Allow inbound PostgreSQL traffic (Port 5432)
aws ec2 authorize-security-group-ingress `
  --group-id sg-xxxxxxxxxx `
  --protocol tcp `
  --port 5432 `
  --cidr 0.0.0.0/0 `
  --region us-east-1


2. Spin up the cluster and instance

aws rds create-db-cluster `
  --db-cluster-identifier aurora-lab-cluster `
  --engine aurora-postgresql `
  --engine-version 15.4 `
  --master-username labadmin `
  --master-user-password LabPassword123! `
  --db-subnet-group-name aurora-lab-subnet-group `
  --vpc-security-group-ids sg-xxxxxxxxxx `
  --backup-retention-period 1 `
  --region us-east-1

aws rds create-db-instance `
  --db-instance-identifier aurora-lab-instance `
  --db-cluster-identifier aurora-lab-cluster `
  --db-instance-class db.t3.medium `
  --engine aurora-postgresql `
  --region us-east-1


3. Retrieve the connection endpoint

aws rds wait db-instance-available --db-instance-identifier aurora-lab-instance --region us-east-1

aws rds describe-db-clusters --db-cluster-identifier aurora-lab-cluster --query "DBClusters[0].Endpoint" --region us-east-1


Step 5: Database Schema & Query Execution

Connect to the database using psql:

psql -h <your-cluster-endpoint>.us-east-1.rds.amazonaws.com -U labadmin -d postgres -p 5432


1. Initialize the schema

CREATE SCHEMA ecommerce;
SET search_path TO ecommerce;

CREATE TABLE ecommerce.customers (
    customer_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    full_name VARCHAR(100) NOT NULL,
    city VARCHAR(100)
);

CREATE TABLE ecommerce.products (
    product_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sku VARCHAR(50) NOT NULL UNIQUE,
    price NUMERIC(10,2) NOT NULL,
    stock_qty INT NOT NULL DEFAULT 0
);

CREATE TABLE ecommerce.orders (
    order_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id UUID NOT NULL REFERENCES ecommerce.customers(customer_id),
    total_amount NUMERIC(10,2) NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- (Refer to the repository's raw SQL files for the complete schema and seed data)


2. Execute an ACID Transaction
Simulating an order placement by deducting stock, creating the order, generating line items, and recording the payment in one atomic operation:

BEGIN;
    -- Step 1: Deduct stock
    UPDATE ecommerce.products SET stock_qty = stock_qty - 1 WHERE sku = 'MONITOR-001' AND stock_qty >= 1;
    
    -- Step 2: Insert order header
    INSERT INTO ecommerce.orders (customer_id, total_amount)
    SELECT customer_id, 749.99 FROM ecommerce.customers WHERE email = 'david.lee@email.com';
    
    -- (Other steps omitted for brevity in README)
COMMIT;


3. Advanced Analytics with Window Functions
Calculating a running revenue total ordered by date:

SELECT
    c.full_name,
    o.created_at::DATE AS order_date,
    o.total_amount,
    SUM(o.total_amount) OVER (ORDER BY o.created_at ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM ecommerce.orders o
INNER JOIN ecommerce.customers c ON o.customer_id = c.customer_id
ORDER BY o.created_at;


Aurora PostgreSQL Cleanup

# Delete the DB instance first
aws rds delete-db-instance --db-instance-identifier aurora-lab-instance --skip-final-snapshot --region us-east-1

# Wait for instance to be deleted
aws rds wait db-instance-deleted --db-instance-identifier aurora-lab-instance --region us-east-1

# Delete the cluster
aws rds delete-db-cluster --db-cluster-identifier aurora-lab-cluster --skip-final-snapshot --region us-east-1

# Delete networking
aws rds delete-db-subnet-group --db-subnet-group-name aurora-lab-subnet-group --region us-east-1
aws ec2 delete-security-group --group-id sg-xxxxxxxxxx --region us-east-1


If you have any questions about this architecture or want to connect, feel free to reach out!
