# WordPress AWS Architecture

[Wersja polska](README.pl.md)

This project deploys a multi-tier WordPress architecture on AWS with Terraform. The infrastructure includes public and private subnets, two NAT instances, an Application Load Balancer, an Auto Scaling Group, Amazon Aurora MySQL, Amazon EFS and two bastion hosts.

## Architecture

```mermaid
flowchart LR
    user["User"] -->|HTTP :80| alb["Application Load Balancer"]
    admin["Administrator"] -->|SSH :22| nlb["Network Load Balancer"]

    subgraph vpc["VPC 10.1.0.0/16"]
        subgraph public["Public subnets"]
            igw["Internet Gateway"]
            natA["NAT A"]
            natB["NAT B"]
            alb
            nlb
        end

        subgraph private["Private subnets"]
            bastionA["Bastion A"]
            bastionB["Bastion B"]
            asg["WordPress Auto Scaling Group"]
            efs["Amazon EFS"]
            aurora["Amazon Aurora MySQL"]
        end
    end

    nlb --> bastionA
    nlb --> bastionB
    alb --> asg
    asg -->|MySQL :3306| aurora
    asg -->|EFS TLS :2049| efs
    asg --> natA
    asg --> natB
    igw --> alb
    igw --> nlb
```

## Resources

- VPC `10.1.0.0/16` with two public and two private subnets.
- Internet Gateway and two EC2 instances acting as NAT.
- Application Load Balancer routing HTTP traffic to the WordPress group.
- Auto Scaling Group for WordPress instances with a CPU-based scaling policy.
- Network Load Balancer for SSH access to the bastion hosts.
- Amazon Aurora MySQL 8.0 in private subnets.
- Encrypted Amazon EFS for shared WordPress files.
- Security groups restricting traffic between tiers.

## Requirements

- Terraform >= 1.0
- AWS CLI configured with permissions to create AWS resources
- An AWS account that can create EC2, EFS, RDS/Aurora, ELB and VPC resources
- An EC2 key pair named `vockey` in the deployment region
- An existing WordPress AMI set as `wp_ami_id`

## Deployment

### 1. Configure variables

Default settings are in `terraform/terraform.tfvars`:

```hcl
aws_region  = "us-east-1"
environment = "TEST"
wp_ami_id   = "ami-0f44c6a5268938774"
```

Available environments:

| Environment | Application EC2 type | Aurora Multi-AZ | Min / max instances |
| --- | --- | --- | --- |
| `TEST` | `t3.micro` | No | 1 / 3 |
| `DEVELOPER` | `t3.small` | No | 2 / 3 |
| `PRODUCTION` | `t3.medium` | Yes | 2 / 6 |

The database password has no default value and is not stored in the repository. Set it as an environment variable before deploying:

```bash
export TF_VAR_db_password='<your-password>'
```

In PowerShell: `$env:TF_VAR_db_password = '<your-password>'`. If the variable is not set, Terraform prompts for the password during `plan` and `apply`.

### 2. Deploy

```bash
cd terraform
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

After `apply` finishes, check that the site responds:

```bash
curl -I http://<application-load-balancer-dns-name>
```

The project does not define any `output` values yet, so read the ALB and NLB addresses from the AWS console or add your own Terraform outputs.

## Administrative access

The bastion hosts are in private subnets and are registered with the public Network Load Balancer on TCP port `22`. With the `vockey` key pair in place, connect through the NLB DNS name:

```bash
ssh -i labsuser.pem ec2-user@<network-load-balancer-dns-name>
```

Direct SSH to the WordPress instances is limited to traffic from the bastion security group.

## Project structure

```text
terraform/
├── providers.tf       # AWS provider and Terraform configuration
├── variables.tf       # Variables and per-environment settings
├── terraform.tfvars   # Deployment values
├── vpc.tf             # VPC, subnets, NAT, routing and EIPs
├── security.tf        # Security groups
├── data.tf            # Aurora and EFS
├── compute.tf         # ALB, ASG, bastion hosts and NLB
└── mount_efs.sh       # WordPress installation and EFS mount
```

## WordPress setup

The `mount_efs.sh` script runs when an instance is created. It:

1. updates Amazon Linux,
2. installs Apache, PHP and `amazon-efs-utils`,
3. mounts EFS at `/var/www/html`,
4. downloads and unpacks WordPress if the EFS directory is empty,
5. gives ownership of the files to the `apache` user,
6. starts and enables the `httpd` service.

Once the infrastructure is running, complete the WordPress configuration with the Aurora endpoint, the `wordpress` database name, the `admin` user and the password passed to Terraform.

## Removing the infrastructure

```bash
cd terraform
terraform destroy
```

This can take a while, because Terraform removes the dependent network, database and compute resources in order.

## Known limitations

- The variable defaults and `terraform.tfvars` must point to the same region and to existing AMI IDs.
- The `vockey` key pair and the AMI IDs depend on a specific AWS lab environment.
- The Application Load Balancer has no HTTPS and SSH is not restricted by source address. Both need to be addressed before production use.
