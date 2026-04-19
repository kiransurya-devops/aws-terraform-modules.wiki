<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started — AWS Terraform Modules</h1>
<h2>Prerequisites</h2>
<p>Before using any module in this library, ensure you have:</p>

Tool | Minimum Version | Install
-- | -- | --
Terraform | 1.6.0+ | terraform.io
AWS CLI | 2.x | aws.amazon.com/cli
AWS credentials | — | IAM role or access keys with appropriate permissions


<h3>Required AWS Permissions</h3>
<p>For the complete EKS platform example, the deploying IAM entity needs:</p>
<pre><code class="language-json">{
  "Effect": "Allow",
  "Action": [
    "ec2:*",
    "eks:*",
    "rds:*",
    "s3:*",
    "iam:*",
    "kms:*",
    "elasticfilesystem:*",
    "elasticloadbalancing:*",
    "autoscaling:*",
    "cloudwatch:*",
    "logs:*"
  ],
  "Resource": "*"
}
</code></pre>
<p><strong>Production recommendation:</strong> Use a dedicated Terraform IAM role
with specific permissions per module used, not wildcard.</p>
<hr>
<h2>First Deployment — VPC Only (15 minutes)</h2>
<p>This is the recommended starting point. Deploy a VPC first to
understand the module pattern before adding complexity.</p>
<h3>Step 1: Create working directory</h3>
<pre><code class="language-bash">mkdir my-infra &amp;&amp; cd my-infra
</code></pre>
<h3>Step 2: Create provider configuration</h3>
<pre><code class="language-bash">cat &gt; provider.tf &lt;&lt; 'EOF'
terraform {
  required_version = "&gt;= 1.6.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~&gt; 5.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"  # Change to your region
}
EOF
</code></pre>
<h3>Step 3: Create main configuration</h3>
<pre><code class="language-bash">cat &gt; main.tf &lt;&lt; 'EOF'
module "vpc" {
  source = "github.com/kiransurya-devops/aws-terraform-modules//modules/vpc"

  name               = "production"
  cidr               = "10.0.0.0/16"
  availability_zones = ["ap-south-1a", "ap-south-1b", "ap-south-1c"]
  private_subnets    = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets     = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
  database_subnets   = ["10.0.201.0/24", "10.0.202.0/24", "10.0.203.0/24"]

  enable_nat_gateway       = true
  single_nat_gateway       = false  # One per AZ for HA
  enable_flow_logs         = true
  flow_logs_retention_days = 90

  tags = {
    Environment = "production"
    ManagedBy   = "terraform"
    Team        = "platform"
  }
}

output "vpc_id" {
  value = module.vpc.vpc_id
}

output "private_subnet_ids" {
  value = module.vpc.private_subnet_ids
}
EOF
</code></pre>
<h3>Step 4: Deploy</h3>
<pre><code class="language-bash"># Initialise (downloads module)
terraform init

# Review what will be created
terraform plan

# Apply (creates 20-25 AWS resources)
terraform apply
</code></pre>
<h3>Step 5: Verify</h3>
<pre><code class="language-bash"># See outputs
terraform output

# Verify in AWS
aws ec2 describe-vpcs   --filters "Name=tag:Environment,Values=production"   --query 'Vpcs[*].[VpcId,CidrBlock,Tags[?Key==`Name`].Value]'   --output table
</code></pre>
<hr>
<h2>Setting Up Remote State (Recommended)</h2>
<p>Before deploying production infrastructure, configure remote state:</p>
<pre><code class="language-bash"># 1. Create state bucket (run this once, locally)
cat &gt; bootstrap.tf &lt;&lt; 'EOF'
module "terraform_state" {
  source = "github.com/kiransurya-devops/aws-terraform-modules//modules/s3-secure"

  bucket_name       = "your-company-terraform-state"
  enable_versioning = true

  tags = { Purpose = "terraform-state" }
}

resource "aws_dynamodb_table" "state_lock" {
  name         = "terraform-state-lock"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
EOF

terraform init &amp;&amp; terraform apply

# 2. Configure backend in your main configuration
cat &gt; backend.tf &lt;&lt; 'EOF'
terraform {
  backend "s3" {
    bucket         = "your-company-terraform-state"
    key            = "production/vpc/terraform.tfstate"
    region         = "ap-south-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
EOF

terraform init -migrate-state
</code></pre>
<hr>
<h2>Module Version Pinning</h2>
<p>Always pin modules to a specific version tag (or commit SHA) in production:</p>
<pre><code class="language-hcl"># Development: use latest
source = "github.com/kiransurya-devops/aws-terraform-modules//modules/vpc"

# Production: pin to specific commit (immutable)
source = "github.com/kiransurya-devops/aws-terraform-modules//modules/vpc?ref=v1.2.0"
</code></pre>
<hr>
<h2>Common Issues</h2>
<h3>Error: Module source not found</h3>
<pre><code>Error: Failed to query available provider packages
</code></pre>
<p>Solution: Run <code>terraform init</code> first. Modules are not automatically downloaded.</p>
<h3>Error: AWS credentials not configured</h3>
<pre><code>Error: No valid credential sources found
</code></pre>
<p>Solution:</p>
<pre><code class="language-bash">aws configure
# OR
export AWS_ACCESS_KEY_ID=xxx
export AWS_SECRET_ACCESS_KEY=xxx
export AWS_REGION=ap-south-1
</code></pre>
<h3>Error: Insufficient permissions</h3>
<pre><code>Error: AccessDenied: User is not authorized to perform ec2:CreateVpc
</code></pre>
<p>Solution: Check your IAM permissions. The deploying role needs
the permissions listed in the Prerequisites section.</p></body></html><!--EndFragment-->
</body>
</html># Getting Started — AWS Terraform Modules

## Prerequisites

Before using any module in this library, ensure you have:

| Tool | Minimum Version | Install |
|------|----------------|---------|
| Terraform | 1.6.0+ | [[terraform.io](https://terraform.io/)](https://terraform.io) |
| AWS CLI | 2.x | [[aws.amazon.com/cli](https://aws.amazon.com/cli)](https://aws.amazon.com/cli) |
| AWS credentials | — | IAM role or access keys with appropriate permissions |

### Required AWS Permissions

For the complete EKS platform example, the deploying IAM entity needs:

```json
{
  "Effect": "Allow",
  "Action": [
    "ec2:*",
    "eks:*",
    "rds:*",
    "s3:*",
    "iam:*",
    "kms:*",
    "elasticfilesystem:*",
    "elasticloadbalancing:*",
    "autoscaling:*",
    "cloudwatch:*",
    "logs:*"
  ],
  "Resource": "*"
}
```

**Production recommendation:** Use a dedicated Terraform IAM role
with specific permissions per module used, not wildcard.

---

## First Deployment — VPC Only (15 minutes)

This is the recommended starting point. Deploy a VPC first to
understand the module pattern before adding complexity.

### Step 1: Create working directory

```bash
mkdir my-infra && cd my-infra
```

### Step 2: Create provider configuration

```bash
cat > provider.tf << 'EOF'
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"  # Change to your region
}
EOF
```

### Step 3: Create main configuration

```bash
cat > main.tf << 'EOF'
module "vpc" {
  source = "github.com/kiransurya-devops/aws-terraform-modules//modules/vpc"

  name               = "production"
  cidr               = "10.0.0.0/16"
  availability_zones = ["ap-south-1a", "ap-south-1b", "ap-south-1c"]
  private_subnets    = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets     = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
  database_subnets   = ["10.0.201.0/24", "10.0.202.0/24", "10.0.203.0/24"]

  enable_nat_gateway       = true
  single_nat_gateway       = false  # One per AZ for HA
  enable_flow_logs         = true
  flow_logs_retention_days = 90

  tags = {
    Environment = "production"
    ManagedBy   = "terraform"
    Team        = "platform"
  }
}

output "vpc_id" {
  value = module.vpc.vpc_id
}

output "private_subnet_ids" {
  value = module.vpc.private_subnet_ids
}
EOF
```

### Step 4: Deploy

```bash
# Initialise (downloads module)
terraform init

# Review what will be created
terraform plan

# Apply (creates 20-25 AWS resources)
terraform apply
```

### Step 5: Verify

```bash
# See outputs
terraform output

# Verify in AWS
aws ec2 describe-vpcs   --filters "Name=tag:Environment,Values=production"   --query 'Vpcs[*].[VpcId,CidrBlock,Tags[?Key==`Name`].Value]'   --output table
```

---

## Setting Up Remote State (Recommended)

Before deploying production infrastructure, configure remote state:

```bash
# 1. Create state bucket (run this once, locally)
cat > bootstrap.tf << 'EOF'
module "terraform_state" {
  source = "github.com/kiransurya-devops/aws-terraform-modules//modules/s3-secure"

  bucket_name       = "your-company-terraform-state"
  enable_versioning = true

  tags = { Purpose = "terraform-state" }
}

resource "aws_dynamodb_table" "state_lock" {
  name         = "terraform-state-lock"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
EOF

terraform init && terraform apply

# 2. Configure backend in your main configuration
cat > backend.tf << 'EOF'
terraform {
  backend "s3" {
    bucket         = "your-company-terraform-state"
    key            = "production/vpc/terraform.tfstate"
    region         = "ap-south-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
EOF

terraform init -migrate-state
```

---

## Module Version Pinning

Always pin modules to a specific version tag (or commit SHA) in production:

```hcl
# Development: use latest
source = "github.com/kiransurya-devops/aws-terraform-modules//modules/vpc"

# Production: pin to specific commit (immutable)
source = "github.com/kiransurya-devops/aws-terraform-modules//modules/vpc?ref=v1.2.0"
```

---

## Common Issues

### Error: Module source not found

```
Error: Failed to query available provider packages
```

Solution: Run `terraform init` first. Modules are not automatically downloaded.

### Error: AWS credentials not configured

```
Error: No valid credential sources found
```

Solution:
```bash
aws configure
# OR
export AWS_ACCESS_KEY_ID=xxx
export AWS_SECRET_ACCESS_KEY=xxx
export AWS_REGION=ap-south-1
```

### Error: Insufficient permissions

```
Error: AccessDenied: User is not authorized to perform ec2:CreateVpc
```

Solution: Check your IAM permissions. The deploying role needs
the permissions listed in the Prerequisites section.