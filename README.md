# Emil Popov

NOC Analyst II at NoaNet, a nonprofit open-access fiber network in Washington State. I work the 24/7 operations side of a statewide network that carries 911 circuits: monitoring in Zabbix, configuring Cisco, Juniper, and Nokia equipment, and troubleshooting MPLS, DWDM, and fiber. I'm taking that operations background into AWS, working toward cloud security and cloud operations roles.

Spokane area, Washington. Open to remote.

---

## What I'm building

| Repo | What it is | Built with |
|---|---|---|
| **[aws-platform](https://github.com/Snowblind019/aws-platform)** | A multi-account AWS platform in Terraform, one stack per account with separate state, each deployable and destroyable on its own. Project 1 of 10, the foundation, is in progress: the hand-built Organization and `lab` account imported into Terraform, centralized root access so `lab` has no root credentials, SSO-only access through Identity Center with MFA and no long-lived keys anywhere, an S3 state backend with locking, three SCPs (region lock and access key denial both tested), an organization-wide CloudTrail trail, budgets and cost allocation tags, and GitHub Actions trust through OIDC with a scheduled check for leftover billable resources | Terraform, AWS Organizations, SCPs, IAM Identity Center, CloudTrail, GitHub Actions |
| **[container-platform](https://github.com/Snowblind019/container-platform)** | A small API and a Postgres database in containers, started with one command, with a pipeline around them. The app runs as a non-root user with a read-only filesystem, and the database sits on an internal network with no internet access. GitHub Actions builds the image, checks that it runs, scans it with Trivy, and publishes it to GHCR tagged with the commit, and a High or Critical vulnerability that has a fix stops it before it's published. Four failures are written up with how I found each one: three I caused on purpose and one real one. The API is a small stand-in so the containers have something real to run | Docker, Docker Compose, PostgreSQL, GitHub Actions, Trivy, GHCR |
| **[AWS-Security-Projects](https://github.com/Snowblind019/AWS-Security-Projects)** | Three serverless security auditors I wrote: S3 misconfiguration scanning, security group exposure detection, and CloudTrail analysis with Athena SQL | Python, boto3, SAM, Athena |
| **[Cloud-Tools](https://github.com/Snowblind019/Cloud-Tools)** | AWS Kit, fourteen tools in one app for my own AWS and Terraform work, on Linux and Windows: redacting text and screenshots before sharing, catching secrets before a commit, finding leftover lab resources, exposure and credential audits, CloudTrail lookups, drafting least-privilege policies, Terraform plan and drift checks, IAM policy and SCP checks, switching profiles, and drawing account and network maps. Built with AI: I picked the problems and decided what each tool does, Claude wrote most of the code | Python, boto3, GTK 4, moto |

The plan for `aws-platform`, in build order: account foundation (in progress), multi-VPC networking with Transit Gateway and Network Firewall, a CI/CD pipeline with OIDC federation, a containerized service on ECS Fargate, IAM least privilege, secrets management, observability and auto-remediation, posture and compliance with Security Hub, GuardDuty, Config, and Prowler, Kubernetes (k3s at home, then EKS), and a failover drill to a second region.

---

## Study journey

The CCNA was a work requirement, and it gave me the method I use for everything since: take one subdomain at a time, build it by hand, break it, and only then move on.

The AWS Security Specialty took four attempts. The first time I studied for the test, the second I had theory without build skills, and the third I had breadth without depth. What passed it in August 2026 was rebuilding every subdomain of the blueprint by hand in AWS, then drilling practice tests to find the gaps. The Terraform Associate followed in September 2026.

| Repo | What it is |
|---|---|
| **[AWS-SCS-Journal](https://github.com/Snowblind019/AWS-SCS-Journal)** | Where it started: my first lab notebook for the Security Specialty, from the SCS-C02 attempts |
| **[AWS-Security-Specialty-The-Long-Road](https://github.com/Snowblind019/AWS-Security-Specialty-The-Long-Road)** | The full record, from zero AWS knowledge to passing SCS-C03: the method, the labs, and the tools |
| **[AWS-Journeys-Edge](https://github.com/Snowblind019/AWS-Journeys-Edge)** | Hands-on labs for every subdomain of the SCS-C03 blueprint: diagrams, CLI walkthroughs, deployment gotchas, and checkpoint questions |
| **[Terraform-Foundry](https://github.com/Snowblind019/Terraform-Foundry)** | Labs and notes from studying for the Terraform Associate (004) |

**Next:** AWS Certified CloudOps Engineer Associate (SOA-C03), after the first stretch of `aws-platform`.

---

## Certifications

| Certification | Earned |
|---|---|
| HashiCorp Certified: Terraform Associate (004) | September 2026 |
| AWS Certified Security Specialty (SCS-C03) | August 2026 |
| Cisco Certified Network Associate (CCNA) | June 2026 |
| CompTIA CySA+ | January 2025 |
| CompTIA Security+ | December 2024 |
| CompTIA Network+ | December 2024 |

---

## Education

AAS, Network Design and Administration, Community Colleges of Spokane, 2023.

---

## Homelab

A TrueNAS build on an LSI HBA in IT mode with ZFS, KVM/QEMU virtualization, a Synology NAS reached remotely over Tailscale, and a Fedora desktop running a GPU passthrough VM.

---

## Outside of cloud

**[Mikra](https://github.com/Snowblind019/Mikra)** is an app for learning Biblical Hebrew by reading the Hebrew Old Testament next to the KJV or the Romanian Cornilescu Bible. Hovering a word lights up its match on the other side, and clicking a Hebrew word shows its meaning, pronunciation, root, and every verse it appears in. It also has flashcards, a grammar course, and alphabet and typing practice, works in English or Romanian, and runs on desktop and Android.

**[Shell-Hub](https://github.com/Snowblind019/Shell-Hub)** switches between Hyprland desktop shells and dotfiles on Fedora without logging out. One installer sets them up, and one settings window changes their options, keybinds, and wallpapers. It covers about 60 shells, dotfiles, and tools made by other people, all credited, and it downloads the shells from their authors' own repositories at a fixed commit, then patches them locally to run on Fedora. It can also add Niri features to any shell, like per-monitor workspaces and an overview with live windows. It's a work in progress, for Fedora 45 and Hyprland 0.57 only. Built with AI, the same way as Cloud-Tools.

---

## Working with

AWS (IAM, Organizations, IAM Identity Center, S3, VPC, Lambda, CloudTrail, Athena, SNS, SQS, Glue, EMR, Budgets), Terraform, GitHub Actions, Python and boto3, Bash, SQL, SAM and CloudFormation, Git, Linux (Fedora), Zabbix, MPLS, DWDM.

---

## Contact

[LinkedIn](https://linkedin.com/in/emilp-profile)
