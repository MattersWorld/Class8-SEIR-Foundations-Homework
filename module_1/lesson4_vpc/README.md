# Lab 4 Week 7 Homework

# Instance Evidence Table

| Instance | Date (local) | Time zone        | AZ         | Public subnet (from my design) | Private IPv4 | VPC ID                | Instance ID         | Public IPv4 DNS                            | Screenshot                        | Terminated? |
| -------- | ------------ | ---------------- | ---------- | ------------------------------ | ------------ | --------------------- | ------------------- | ------------------------------------------ | --------------------------------- | ----------- |
| A        | 2026-12-1    | America/New York | us-east-1a | 10.198.1.0/24                  | 10.198.1.198 | vpc-0b3c960f50981cc06 | i-07fd26de734650a48 | ec2-44-215-121-118.compute-1.amazonaws.com | `screenshots/public_subnet_a.jpg` | Yes         |
| B        | 2026-12-1    | America/New York | us-east-1b | 10.198.2.0/24                  | 10.198.2.12  | vpc-0b3c960f50981cc06 | i-078679353bdd83ca3 | ec2-52-90-199-10.compute-1.amazonaws.com   | `screenshots/public_subnet_b.jpg` | Yes         |
| C        | 2026-12-1    | America/New York | us-east-1c | 10.198.13.0/24                 | 10.198.3.25  | vpc-0b3c960f50981cc06 | i-01999e275a4e6c6c8 | ec2-54-221-0-102.compute-1.amazonaws.com   | `screenshots/public_subnet_c.jpg` | Yes         |

---

# Evidence Table

| Item                                                    | File                                                                            | Done? |
| ------------------------------------------------------- | ------------------------------------------------------------------------------- | ----- |
| Bahga section 2.6                                       | —                                                                               | Yes   |
| `RFC_1918_Explanation.md`                               | —                                                                               | Yes   |
| Maarek SAA Section 27                                   | `screenshots/Maarek_Section27_quiz.jpg`                                         | Yes   |
| Subnet Mask - Explained video                           | —                                                                               | Yes   |
| Professor Messer Network+ 1.6 and 1.7                   | —                                                                               | Yes   |
| Network architecture                                    | `network_architecture_YourNameHere.txt`                                         | Yes   |
| Class EC2 lab in my VPC: port 80, one per public subnet | `screenshots/public_subnet_a.jpg`, `public_subnet_b.jpg`, `public_subnet_c.jpg` | Yes   |
| EC2 instance table (Section 5.4)                        | in this README                                                                  | Yes   |
| Notes: how I put each EC2 in a different subnet         | `lesson4_notes.md`                                                              | Yes   |
| Cisco Binary Game                                       | `screenshots/binary_game_high_score.jpg`                                        | Yes   |
| Subnetting practice (20 questions)                      | `subnetting_practice_YourNameHere.txt`                                          | Yes   |


My binary game high score: **15200**

Subnetting practice: how many I got right on the first try (out of 20), and the one that took me longest: I got 14 right on my first try. The ones that are taking me the longest are 18-20.

My VPC CIDR and region: **10.198.0.0/16 us-east-1**

The hardest part of the design, in 2–3 sentences: Because I was able to use a premade format to do this design, there was not anything hard about it. Question 18 of the subnet questions is basically asking for the same thing but with no premade format. That is actually difficult. I tend to work through problems easier with some type of visual.


## Extra credit Evidence Table

| Item    | Requirement                                                                                     | Screenshot                                             | Done?    |
| ------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------ | -------- |
| BAM_7.1 | `check_my_vpc.py` prints `PLAN OK` for your plan; overlap test in notes                         | `screenshots/BAM_7.1.jpg`                              | **Yes ** |
| BAM_7.2 | Jira backlog: 1 epic, 1 story per tier, 1 task per resource, all with story points              | `screenshots/BAM_7.2a.jpg`, `screenshots/BAM_7.2b.jpg` | **Yes**  |
| BAM_7.3 | Change request with seven headings, reviewed and approved by a classmate                        | `screenshots/BAM_7.3a.jpg`, `screenshots/BAM_7.3b.jpg` | **Yes**  |
| BAM_7.4 | Private tiers added to your Section 5 VPC; Resource map shows all 9 subnets; deleted afterwards | `screenshots/BAM_7.4.jpg`                              | **Yes**  |
| BAM_7.5 | Teardown ticket due 12/1, account checked, ticket Done                                          | `screenshots/BAM_7.5.jpg`                              | **Yes**  |
| BAM_7.6 | `vpc_to_jira.py` creates your epic + tasks in `SEIR-NetCode_YourNameHere`, run once             | `screenshots/BAM_7.6.jpg`                              | **Yes**  |
| BAM_7.7 | `readme.md` Steps 0–3: tools checked, `bash -n` passes                                          | `screenshots/BAM_7.7.jpg`                              | **Yes**  |
