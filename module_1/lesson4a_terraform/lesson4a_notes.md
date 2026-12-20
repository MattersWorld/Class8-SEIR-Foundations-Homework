# Notes

Terraform init downloads a directory that contains configuration files into the folder, and a terraform.lock.hcl file. This is necessary to run because without these configurations, the other terraform commands would not work. The directory is then prepared to be a workspace for terraform to interact with. The lock file stores the version of the provider chosen.

Terraform plan told me that it was going to create my vpc based on the configuration done in the 1-VPC file.

aws_vpc.app1 refers to the VPC ID. The first part "aws_vpc" is the title of the resource. We are making a VPC in AWS. .app1 refers to the name that will be used throughout the infrastructure when referring to the specific VPC. app1 is also the Name tag for the vpc.

My state currently lives in my local machine. It contains my configuration data and if deleted, Terraform will not be able to manage the infrastructure. It wouldn't be able manage any changes and would assume the environment was empty.

Nothing has gone wrong so far. I had some commands that wouldn't run due to misspelling errors, but those were easily remedied.

## Mistakes I made
*None so far...*

## Commands I know by heart
terraform init
terraform validate
terraform plan
terraform apply
terraform state list
terrafrom state show <resource>



---

## B.A.M_8.1
**VPC ID / CIDR**: vpc-08bbf41d4a4065b20 / 10.198.0.0/16

**Where does Terraform show that your `Owner` tag came from `default_tags`, not from `1-VPC.tf`**  : Under the "tags_all" list that can be seen on the plan, apply, and destroy output. The resource above it is from the 1-VPC file. The Owner tag us not inside the resource.

**Why does keeping this in a 'separate folder' keep the class VPC safe?**: Terraform is very sensitive to folder structure. Using separate folders for different terraform projects protects other projects from being altered or ruined by changes. If we did this in the same folder as the class vpc, when we ran terraform destroy it would have destroyed **everything** that was running. This directly puts the class vpc in danger. 
