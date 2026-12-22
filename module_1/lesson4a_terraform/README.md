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