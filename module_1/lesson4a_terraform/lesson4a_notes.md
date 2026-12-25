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


---
## 8.7 Notes

**Remote state and the network**

```
The s3 bucket needs to be created before the terraform can initialize the backend. The backend does not recognize terraform resource if its made in the same directory.

The terraform init -migrate-state copied the terraform state file to the s3 bucket I made. The head-object command asked for information of the state file inside the bucket, and the exit code 0 means that the terraform infrastructure matches on both ends. 

The internet gateway is meant to connect the **public** subnets to the internet the public route tables route the traffic to 0.0.0.0. The nat gateway allows private subnets to access the internet, therefore it is connected to the private route table.

The private subnets lose access to the internet if the public subnet goes down. With a multi-AZ deployment, if public subnet 1a fails, there would still be  multiple nat gateways for the private subnets 1c and 1b to route to.

I destroyed the network at the end because when a nat gateway and Elastic IPs are made, they are charged hourly. I kept the state file because it is being stored in my s3 bucket. Because the s3 bucket was set up in the bootstrap folder which cannot be accessed by the terraform destroy from the class 5/ folder.
 ```

 ## 10.6 Notes
 **21 Runs**

 ```
 Run 1 might have taken 10-15 minutes and run 21 took around 5-7 minutes. The *Destroy* step got faster. Knowing that the EIP and Nat gateway charges my account has lead to me being very attentive to the destroy step.

 At first the nat file had a problem with the vpc argument. It was looked at as an error and I wasn't sure what to do to change it. I knew it was not an incorrect code block so I fixed it by running 'terraform init', and 'terraform fmt'. The folder was not initialized for Terraform so the formatting was not recognized by VSCode. Another thing tat gave me an issue along the way was that when I would type out the commands, I would forget to add the "$" symbol and it would ruin the command.

 When you change the name of the resource, terraform will see a new VPC and that the first VPC that was made is no longer apart of the plan, signaling for it to delete the existing vpc and create a new one by the name it was switched to.
 ```

