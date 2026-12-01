# Lesson 4 Notes

## How I Put Each EC2 in a Different Public Subnet
To  put the EC2s into different subnets, first I had to make a launch template that could be versioned for each subnet. In the Network section of the launch instance from template page, we have the ability to pick which subnet you want the instance to launch in. I selected Homework-vpc-subnet-public1-us-east-1a for the first instance, Homework-vpc-subnet-public1-us-east-1b for the second, and Homework-vpc-subnet-public1-us-east-1c for the third. I also had to manually select the availability zone on the dropdown menu directly under the subnet selector. To make sure each instance got a Public IPv4 address, I opened the additional network settings and made sure that "Assign Public IP" was Enabled. Before port 80 could load, I had to make a security group on the new VPC that allowed access through my IP. The route table, Nat Gateway, DNS hostnames, and internet gateway were all made automatically during the proccess of making the VPC.  

## Evidence Table 
| Instance | Date (local) | Time zone        | AZ         | Public subnet (from my design) | Private IPv4 | VPC ID                | Instance ID         | Public IPv4 DNS                            | Screenshot                        | Terminated? |
| -------- | ------------ | ---------------- | ---------- | ------------------------------ | ------------ | --------------------- | ------------------- | ------------------------------------------ | --------------------------------- | ----------- |
| A        | 2026-12-1    | America/New York | us-east-1a | 10.198.1.0/24                  | 10.198.1.198 | vpc-0b3c960f50981cc06 | i-07fd26de734650a48 | ec2-44-215-121-118.compute-1.amazonaws.com | `screenshots/public_subnet_a.jpg` | Yes         |
| B        | 2026-12-1    | America/New York | us-east-1b | 10.198.2.0/24                  | 10.198.2.12  | vpc-0b3c960f50981cc06 | i-078679353bdd83ca3 | ec2-52-90-199-10.compute-1.amazonaws.com   | `screenshots/public_subnet_b.jpg` | Yes         |
| C        | 2026-12-1    | America/New York | us-east-1c | 10.198.13.0/24                 | 10.198.3.25  | vpc-0b3c960f50981cc06 | i-01999e275a4e6c6c8 | ec2-54-221-0-102.compute-1.amazonaws.com   | `screenshots/public_subnet_c.jpg` | Yes         |




