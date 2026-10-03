# Emil Popov

NOC Analyst II at NoaNet, a nonprofit open-access fiber network in Washington State. I work the 24/7 operations side of a statewide network that carries 911 circuits: monitoring in Zabbix, configuring Cisco, Juniper, and Nokia equipment, and troubleshooting MPLS, DWDM, and fiber. I'm taking that operations background into AWS, working toward cloud security and cloud operations roles.

Spokane area, Washington. Open to remote.

---

## What I'm building

| Repo | What it is | Built with |
|---|---|---|
| **[aws-platform](https://github.com/Snowblind019/aws-platform)** | A multi-account AWS platform in Terraform, one stack per account with separate state, each deployable and destroyable on its own. Project 1 of 10, the foundation, is in progress: the AWS Organization under code, SCPs for region lock and access key denial (both tested), an organization-wide CloudTrail trail, and SSO-only access through Identity Center with MFA | Terraform, AWS Organizations, SCPs, IAM Identity Center, CloudTrail |
| **[AWS-Security-Projects](https://github.com/Snowblind019/AWS-Security-Projects)** | Three serverless security auditors I wrote: S3 misconfiguration scanning, security group exposure detection, and CloudTrail analysis with Athena SQL | Python, boto3, SAM, Athena |
| **[Cloud-Tools](https://github.com/Snowblind019/Cloud-Tools)** | AWS Kit, seven small Linux tools for my own AWS and Terraform work: redacting output before sharing, finding leftover lab resources, exposure checks, CloudTrail lookups, Terraform plan and IAM policy checks, and switching profiles. Built with AI: I picked the problems and decided what each tool does, Claude wrote most of the code | Python, boto3, GTK 4, moto |

The plan for `aws-platform`, in build order: account foundation (in progress), multi-VPC networking with Transit Gateway and Network Firewall, a CI/CD pipeline with OIDC federation, a containerized service on ECS Fargate, IAM least privilege, secrets management, observability and auto-remediation, posture and compliance, Kubernetes (k3s at home, then EKS), and a disaster recovery drill.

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

## Working with

AWS (IAM, Organizations, IAM Identity Center, S3, VPC, Lambda, CloudTrail, Athena, SNS, SQS, Glue, EMR), Terraform, Python and boto3, Bash, SQL, SAM and CloudFormation, Git, Linux (Fedora), Zabbix, MPLS, DWDM.

---

## Contact

[LinkedIn](https://linkedin.com/in/emilp-profile)
