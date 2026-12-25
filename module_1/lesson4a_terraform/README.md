# Evidence Table

| Date (local) | Time zone        | Region    | VPC ID                | CIDR         | Terraform version | AWS provider version | `apply` result                                              | Screenshots                                        |
| ------------ | ---------------- | --------- | --------------------- | ------------ | ----------------- | -------------------- | ----------------------------------------------------------- | -------------------------------------------------- |
| 2026-12-11   | America/New York | eu-west-1 | vpc-09bb2c23ff63175ae | 10.32.0.0/16 | 1.17.2            | 3.76.1               | Apply complete! Resources: 1 added, 0 changed, 0 destroyed. | [tf_apply.jpg], [screenshots/tf_vpc_console.jpg] |

---

# Evidence Table

| Item                                               | File                                        | Done?    |
| -------------------------------------------------- | ------------------------------------------- | -------- |
| Week 7 — everything, including BAM_7.1–7.7         | `../lesson4_vpc/` (every file in Section 3) | **Yes**      |
| Terraform prerequisite check — every check passing | [tf_prereq_check.jpg](screenshots/tf_prereq_check.jpg)           | **Yes**      |
| Terraform build — apply, state list, state show    | [tf_apply.jpg](screenshots/tf_apply.jpg)                  | **Yes**      |
| VPC `app1` in the console, `eu-west-1`             | [tf_vpc_console.jpg](screenshots/tf_vpc_console.jpg)            | **Yes**      |
| Terraform build evidence table (Section 6.4)       | in this README                              | **Yes**      |
| Notes: What Terraform did                          | [lesson4a_notes.md](lesson4a_terraform/README.md)                         | **Yes**      |

---

## Week 7 items I finished this week:
12/6 - 12-12: subnetting_practice, B.A.M._7.1, B.A.M._7.2
12/13- 12/19: B.A.M_7.3 - 7.7

## Did the prerequisite script pass on the first try? If not, what did you fix?
Yes!

## My VPC ID from Terraform:
vpc-09bb2c23ff63175ae

---

## Extra credit evidence table
| Item    | Requirement                                                                     | Screenshot                | Done? |
| ------- | ------------------------------------------------------------------------------- | ------------------------- | ----- |
| BAM_8.1 | Your own VPC built, checked, and destroyed with Terraform, in a separate folder | [BAM_8.1.jpg](screenshots/B.A.M_8.1) | Yes   |


---
## 8.6 Evidence table 
| Date (local) | Time zone        | Bucket name (account number blurred) | State key                | VPC ID                | NAT gateway ID        | Resources added (8.4) | Resources destroyed (8.5) | Screenshots                                                                                              |
| ------------ | ---------------- | ------------------------------------ | ------------------------ | --------------------- | --------------------- | --------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------- |
| 2026-12-21   | America/New York | seir-tfstate-XXXXXXXXXXXX-mattb16    | class5/terraform.tfstate | vpc-09bb2c23ff63175ae | nat-01753cc5cfeb3e173 | 10                    | 18                        | [tf_bootstrap.jpg](screenshots/tf_bootstrap.jpg), [tf_migrate.jpg](screenshots/tf_migrate.jpg), [tf_network_apply.jpg](screenshots/tf_network_apply.jpg), [tf_network_console.jpg](screenshots/tf_network_console.jpg), [tf_destroy.jpg](screenshots/tf_destroy.jpg) |


---

## Deploy the class lab 21 times

### Evidence table 
| Run | Date (local) | Terraform resource | `Name` tag | VPC CIDR      | Plan file                                             | Plan says | Destroyed?         | Screenshot                                                  |
| --- | ------------ | ------------------ | ---------- | ------------- | ----------------------------------------------------- | --------- | ------------------ | ----------------------------------------------------------- |
| 01  | 2026-12-23   | `aws_vpc.run01`    | run01      | 10.198.0.0/16 | [tfplan-1798052204](runs/run01/tfplan-1798052204.txt) | 18 to add | Yes — 18 destroyed | [run01_resource_map.jpg](runs/run01/run01_resource_map.jpg) |
| 02  | 2026-12-23   | `aws_vpc.run02`    | run02      | 10.199.0.0/16 | [tfplan-1798052769](runs/run02/tfplan-1798052769.txt) | 18 to add | Yes — 18 destroyed | [run02_resource_map.jpg](runs/run02/run02_resource_map.jpg) |
| 03  | 2026-12-23   | `aws_vpc.run03`    | run03      | 10.200.0.0/16 | [tfplan-1798053387](runs/run03/tfplan-1798053387.txt) | 18 to add | Yes — 18 destroyed | [run03_resource_map.jpg](runs/run03/run03_resource_map.jpg) |
| 04  | 2026-12-23   | `aws_vpc.run04`    | run04      | 10.201.0.0/16 | [tfplan-1798053929](runs/run04/tfplan-1798053929.txt) | 18 to add | Yes — 18 destroyed | [run04_resource_map.jpg](runs/run04/run04_resource_map.jpg) |
| 05  | 2026-12-23   | `aws_vpc.run05`    | run05      | 10.202.0.0/16 | [tfplan-1798054609](runs/run05/tfplan-1798054609.txt) | 18 to add | Yes — 18 destroyed | [run05_resource_map.jpg](runs/run05/run05_resource_map.jpg) |
| 06  | 2026-12-23   | `aws_vpc.run06`    | run06      | 10.203.0.0/16 | [tfplan-1798055571](runs/run06/tfplan-1798055571.txt) | 18 to add | Yes — 18 destroyed | [run06_resource_map.jpg](runs/run06/run06_resource_map.jpg) |
| 07  | 2026-12-23   | `aws_vpc.run07`    | run07      | 10.204.0.0/16 | [tfplan-1798056011](runs/run07/tfplan-1798056011.txt) | 18 to add | Yes — 18 destroyed | [run07_resource_map.jpg](runs/run07/run07_resource_map.jpg) |
| 08  | 2026-12-24   | `aws_vpc.run08`    | run08      | 10.205.0.0/16 | [tfplan-1798088838](runs/run08/tfplan-1798088838.txt) | 18 to add | Yes — 18 destroyed | [run08_resource_map.jpg](runs/run08/run08_resource_map.jpg) |
| 09  | 2026-12-24   | `aws_vpc.run09`    | run09      | 10.206.0.0/16 | [tfplan-1798089623](runs/sun09/tfplan-1798089623.txt) | 18 to add | Yes — 18 destroyed | [run09_resource_map.jpg](runs/run09/run09_resource_map.jpg) |
| 10  | 2026-12-24   | `aws_vpc.run10`    | run10      | 10.207.0.0/16 | [tfplan-1798090265](runs/run10/tfplan-1798090265.txt) | 18 to add | Yes — 18 destroyed | [run10_resource_map.jpg](runs/run10/run10_resource_map.jpg) |
| 11  | 2026-12-24   | `aws_vpc.run11`    | run11      | 10.208.0.0/16 | [tfplan-1798138310](runs/run11/tfplan-1798138310.txt) | 18 to add | Yes — 18 destroyed | [run11_resource_map.jpg](runs/run11/run11_resource_map.jpg) |
| 12  | 2026-12-24   | `aws_vpc.run12`    | run12      | 10.209.0.0/16 | [tfplan-1798138847](runs/run12/tfplan-1798138847.txt) | 18 to add | Yes — 18 destroyed | [run12_resource_map.jpg](runs/run12/run12_resource_map.jpg) |
| 13  | 2026-12-24   | `aws_vpc.run13`    | run13      | 10.210.0.0/16 | [tfplan-1798139340](runs/run13/tfplan-1798139340.txt) | 18 to add | Yes — 18 destroyed | [run13_resource_map.jpg](runs/run13/run13_resource_map.jpg) |
| 14  | 2026-12-24   | `aws_vpc.run14`    | run14      | 10.211.0.0/16 | [tfplan-1798139792](runs/run14/tfplan-1798139792.txt) | 18 to add | Yes — 18 destroyed | [run14_resource_map.jpg](runs/run14/run14_resource_map.jpg) |
| 15  | 2026-12-25   | `aws_vpc.run15`    | run15      | 10.212.0.0/16 | [tfplan-1798179521](runs/run15/tfplan-1798179521.txt) | 18 to add | Yes — 18 destroyed | [run15_resource_map.jpg](runs/run15/run15_resource_map.jpg) |
| 16  | 2026-12-25   | `aws_vpc.run16`    | run16      | 10.213.0.0/16 | [tfplan-1798180102](runs/run16/tfplan-1798180102.txt) | 18 to add | Yes — 18 destroyed | [run16_resource_map.jpg](runs/run16/run16_resource_map.jpg) |
| 17  | 2026-12-25   | `aws_vpc.run17`    | run17      | 10.214.0.0/16 | [tfplan-1798180823](runs/run17/tfplan-1798180823.txt) | 18 to add | Yes — 18 destroyed | [run17_resource_map.jpg](runs/run17/run17_resource_map.jpg) |
| 18  | 2026-12-25   | `aws_vpc.run18`    | run18      | 10.215.0.0/16 | [tfplan-1798181332](runs/run18/tfplan-1798181332.txt) | 18 to add | Yes — 18 destroyed | [run18_resource_map.jpg](runs/run18/run18_resource_map.jpg) |
| 19  | 2026-12-25   | `aws_vpc.run19`    | run19      | 10.216.0.0/16 | [tfplan-1798181954](runs/run19/tfplan-1798181954.txt) | 18 to add | Yes — 18 destroyed | [run19_resource_map.jpg](runs/run19/run19_resource_map.jpg) |
| 20  | 2026-12-25   | `aws_vpc.run20`    | run20      | 10.217.0.0/16 | [tfplan-1798182664](runs/run20/tfplan-1798182664.txt) | 18 to add | Yes — 18 destroyed | [run20_resource_map.jpg](runs/run20/run20_resource_map.jpg) |
| 21  | 2026-12-25   | `aws_vpc.run21`    | run21      | 10.218.0.0/16 | [tfplan-1798183111](runs/run21/tfplan-1798183111.txt) | 18 to add | Yes — 18 destroyed | [run21_resource_map.jpg](runs/run21/run21_resource_map.jpg) |