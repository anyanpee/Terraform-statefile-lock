# Terraform S3 Backend with State Locking

This project demonstrates how to configure Terraform to use AWS S3 as a remote backend for state storage with DynamoDB for state locking.

## Prerequisites

- AWS CLI configured
- Terraform >= 1.0
- AWS credentials with appropriate permissions for S3 and DynamoDB

## Step-by-Step Implementation

### Step 1: Create Project Structure and Files

Create the following files in your project directory:
- `main.tf` - Terraform configuration and provider setup
- `backend.tf` - S3 bucket and DynamoDB table resources
- `variables.tf` - Input variables
- `outputs.tf` - Output values

![Project Structure](screenshots/Structure%20of%20folders%20&%20backend.tf%20-%20Screenshot%20.png)

### Step 2: Initialize Terraform

Run the following command to initialize Terraform and download required providers:

```bash
terraform init
```

### Step 3: Plan the Infrastructure

Review what resources will be created:

```bash
terraform plan
```

![Terraform Plan](screenshots/Terraform%20plan%20Screenshot%20.png)

### Step 4: Apply Configuration to Create Resources

Create the S3 bucket and DynamoDB table:

```bash
terraform apply
```

![Terraform Apply](screenshots/Terraform%20Apply%20Screenshot%20.png)
### Step 5: Verify S3 Bucket Creation

Check AWS S3 console to confirm the bucket `dev-terraform-state-cpd0es3l` was created:

![S3 Bucket](screenshots/Dev%20terraform%20bucket%20in%20s3%20Screenshot%20.png)

### Step 6: Verify DynamoDB Table Creation

Check AWS DynamoDB console to confirm the `terraform-locks` table was created:

![DynamoDB Table](screenshots/Dynamodb%20Table%20Screenshot%20.png)

### Step 7: Configure S3 Backend in main.tf

Add the backend configuration to `main.tf` to use the created S3 bucket and DynamoDB table.

### Step 8: Re-initialize Terraform with S3 Backend

Run terraform init again to migrate state to S3:

```bash
terraform init
```

When prompted, type `yes` to migrate your state to the S3 backend.

![Backend Configuration](screenshots/Terraform%20configured%20backend%20success%20Screenshot%20.png)

### Step 9: Verify State File in S3

Check the S3 bucket to confirm the terraform.tfstate file is now stored remotely:

![S3 State File](screenshots/Terraform%20statefile%20successfull%20deployment%20in%20s3%20Screenshot%20.png)

## Architecture Overview

- **S3 Bucket**: `dev-terraform-state-cpd0es3l` - Stores terraform.tfstate file
- **DynamoDB Table**: `terraform-locks` - Handles state locking
- **Encryption**: AES256 server-side encryption enabled
- **Versioning**: S3 bucket versioning enabled for state history

## Key Benefits

- **Remote State Storage**: State stored in S3 instead of locally
- **State Locking**: DynamoDB prevents concurrent state modifications
- **Team Collaboration**: Multiple team members can work with shared state
- **Encryption**: State files encrypted at rest in S3
- **Versioning**: Full revision history of state files