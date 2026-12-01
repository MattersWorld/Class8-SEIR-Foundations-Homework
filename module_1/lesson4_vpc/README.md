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

Subnetting practice: How many I got right on the first try (out of 20), and the one that took me longest: I got 14 right on my first try. The ones that are taking me the longest are 18-20.

My VPC CIDR and region: **10.198.0.0/16 us-east-1**

The hardest part of the design, in 2–3 sentences: Because I was able to use a premade format to do this design, there was not anything hard about it. Question 18 of the subnet questions is basically asking for the same thing but with no premade format. That is actually difficult. I tend to work through problems easier with some type of visual.
