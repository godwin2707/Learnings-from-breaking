# Terraform: Detecting and Fixing Configuration Drift on EC2

A small hands-on experiment to understand how Terraform handles drift, where infrastructure changed outside of Terraform.

## What I built

A single `t3.micro` EC2 instance in `ap-south-2` (Hyderabad), defined in `main.tf`:

- Pinned the `hashicorp/aws` provider to `~> 6.0`
- Configured the AWS provider for region `ap-south-2`
- Referenced the default VPC (`aws_default_vpc.default`) and used it as a dependency
- Defined the instance `aws_instance.terraform_ec2` with the tag `Name = "EC2ByTerraform"`

## Steps

1. **Wrote `main.tf`** with the provider, region, default VPC, and EC2 instance.
2. **Ran `terraform init`** to install the provider (`hashicorp/aws v6.75.0`) and create `.terraform.lock.hcl`.
3. **Applied the configuration** so the instance `EC2ByTerraform` was created and recorded in Terraform state.
4. **Created drift on purpose:** changed the instance's Name tag by hand in the AWS console from `EC2ByTerraform` to `ManuallyChangedEC2`. Terraform's state no longer matched the live resource.
5. **Ran `terraform plan`:** Terraform detected the change and reported that `aws_instance.terraform_ec2` would be updated in place, changing the tag back to `EC2ByTerraform`. The plan summary was `0 to add, 1 to change, 0 to destroy`.
6. **Ran `terraform apply`** and typed `yes`. The modification completed in about 1 second with the same instance ID (`i-09f9cd15c0d7b8946`).

## Screenshots

| Step | Image |
|------|-------|
| EC2 instance running in the console | ![EC2 instance in console](images/01-ec2-instance-console.png) |
| `terraform init` output | ![terraform init](images/02-terraform-init.png) |
| `main.tf` configuration | ![main.tf](images/03-main-tf.png) |
| Drift plan and apply | ![plan and apply](images/04-drift-plan-and-apply.png) |

## Takeaways

- **State is what Terraform compares against.** Manual changes don't update state on their own, so they show up as drift on the next `terraform plan`.
- **Plan before apply.** The plan shows exactly what will change before anything is touched.
- **Not all drift forces replacement.** A tag change is an in-place update. Some attributes would require destroying and recreating the instance, which is worth testing next.

## Next

- Try drift on an attribute that forces replacement (for example, the AMI or instance type) and compare the plan output.
- Write configuration that catches unwanted manual changes earlier.

## Cleanup

Run `terraform destroy` when finished to avoid ongoing charges.

#Terraform #AWS #EC2 #InfrastructureAsCode #DevOps
