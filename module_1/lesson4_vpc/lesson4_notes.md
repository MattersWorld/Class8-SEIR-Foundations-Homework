# Lesson 4 Notes

## How I Put Each EC2 in a Different Public Subnet
To  put the EC2s into different subnets, first I had to make a launch template that could be versioned for each subnet. In the Network section of the launch instance from template page, we have the ability to pick which subnet you want the instance to launch in. I selected Homework-vpc-subnet-public1-us-east-1a for the first instance, Homework-vpc-subnet-public1-us-east-1b for the second, and Homework-vpc-subnet-public1-us-east-1c for the third. I also had to manually select the availability zone on the dropdown menu directly under the subnet selector. To make sure each instance got a Public IPv4 address, I opened the additional network settings and made sure that "Assign Public IP" was Enabled. Before port 80 could load, I had to make a security group on the new VPC that allowed access through my IP. The route table, Nat Gateway, DNS hostnames, and internet gateway were all made automatically during the proccess of making the VPC.  

## Evidence Table 
| Instance | Date (local) | Time zone        | AZ         | Public subnet (from my design) | Private IPv4 | VPC ID                | Instance ID         | Public IPv4 DNS                            | Screenshot                        | Terminated? |
| -------- | ------------ | ---------------- | ---------- | ------------------------------ | ------------ | --------------------- | ------------------- | ------------------------------------------ | --------------------------------- | ----------- |
| A        | 2026-12-1    | America/New York | us-east-1a | 10.198.1.0/24                  | 10.198.1.198 | vpc-0b3c960f50981cc06 | i-07fd26de734650a48 | ec2-44-215-121-118.compute-1.amazonaws.com | `screenshots/public_subnet_a.jpg` | Yes         |
| B        | 2026-12-1    | America/New York | us-east-1b | 10.198.2.0/24                  | 10.198.2.12  | vpc-0b3c960f50981cc06 | i-078679353bdd83ca3 | ec2-52-90-199-10.compute-1.amazonaws.com   | `screenshots/public_subnet_b.jpg` | Yes         |
| C        | 2026-12-1    | America/New York | us-east-1c | 10.198.13.0/24                 | 10.198.3.25  | vpc-0b3c960f50981cc06 | i-01999e275a4e6c6c8 | ec2-54-221-0-102.compute-1.amazonaws.com   | `screenshots/public_subnet_c.jpg` | Yes         |

## B.A.M_7.1
Public 1a: 10.198.1.0/24
Mask- 11111111.11111111.11111111.00000000
Usable addresses- 10.198.1.4 to 10.198.1.255
**Fixed:10.198.1.4 to 10.198.1.254**

Private 2b: 10.198.22.0/24
Mask- 11111111.11111111.11111111.00000000
Usable addresses- 10.198.22.4- 10.198.22.255
**Fixed: 10.198.22.4- 10.198.22.254**

I was wrong about the last available address. I said 255 because I know that AWS uses the last address and that the last octet technically has 256 addresses. I forgot that subnet masks actually stop at 255, meaning that 254 would be the actual last address available.

---

PLAN FAILED:
  - public-a 10.198.2.0/24 OVERLAPS public-b 10.198.2.0/24



## B.A.M_7.3
**CR key & Reviewers Name**  : SNM-18, Darian

**Reviewers Questions & My Answers**: None

**CR I Reviewed**: Darian , NETDG-18 , "In the validation plan you mention that you will "confirm" that the VPC and other parts of it were made correctly. Where exactly are you going to confirm this information?"


## B.A.M_7.4
**What I Double-Checked**: I double-checked the internet gateway route to make sure both my Jira task and the routes matched. I also double-checked all the subnet CIDRs to make sure there was no overlap and that it aligned with my build plan.

**My VPC ID**: vpc-0dbcf9a6a6befa365

**How I Deleted It**: Because I had no instances running or a NAT gateway, I was able to delete the VPC via the My VPC page. From there, I clicked the checkbox by the VPC and went to Actions -> Delete.


## B.A.M_7.6
**Compare BAM_7.2 to matching task**: These tasks are virtually the same. They both specify the CIDR, the subnet masks, the range, total addresses, usable addresses, and more. The task I made was more thorough explaining what a the requirements are to consider the job complete. It also has story points.

**The script doesn't know your *AZs* or *story points*. Where in the code would you add AZs?**:  I would add AZs in the function "build items". They had the arguments of region, CIDR, and subnets. Adding the AZs there would make it possible to add the proper AZ to each iteration.

**Why does the script save `vpc-jira-import.json` *after every ticket*, not once at the end?**: 
It saves after each ticket so that if anything fails or an error occurs, the successful tickets will be acknowledged instead of the whole process being seen as a failure. Additionally, the tasks that were run properly would have duplicates if they were not accounted for.


## B.A.M_7.7
Gitbash
AWS-CLI 2.43.7, GNU bash 5.3.12(2)
SYNTAX OK
I did not have any problems with this.