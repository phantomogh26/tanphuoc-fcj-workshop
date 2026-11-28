---
title: "Week 12 Worklog"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Period:** 30/11/2026 – 06/12/2026

### Learning Priorities

* Review the deployed Macket services and confirm how EC2, RDS PostgreSQL, and S3 connect.
* Improve private network access between the application host and S3.
* Inspect operating logs, ingestion outcomes, integration gaps, and cost-reduction opportunities.
* Bring the architecture diagram in line with the deployed environment.
* Capture the implementation status and prepare the closing internship report.

### Learning Activities Completed
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Check deployed resources and access controls<br>Verified connectivity among EC2, PostgreSQL on RDS, and S3, then reviewed Security Group rules and resource permissions. | 30/11/2026 | 30/11/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/) |
| 2 | Route S3 traffic through a VPC Gateway Endpoint<br>Configured an S3 Gateway VPC Endpoint for EC2-to-S3 access, checked the related route tables, and traced the network path for S3 requests. | 01/12/2026 | 01/12/2026 | [Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html) |
| 3 | Review application health and operating cost<br>Checked application logs and ingestion results, revisited the open AI Worker issue, and considered cost, reliability, and automation improvements. | 02/12/2026 | 02/12/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 4 | Update the cloud architecture diagram<br>Revised the diagram to show deployed services, subnet layout, and connections among the components. | 03/12/2026 | 03/12/2026 | — |
| 5 | Summarize implementation and prepare handover documentation<br>Recorded project outcomes, technical limitations, and next improvements, then prepared the final internship report. | 04/12/2026 | 05/12/2026 | — |

### Key Takeaways

* Reviewed the running state of Macket and its AWS environment.
* Set up an S3 Gateway VPC Endpoint for private access from VPC resources.
* Rechecked network rules, resource permissions, and infrastructure spending.
* Recorded outstanding integration concerns and potential ways to address them.
* Updated the architecture diagram to match the deployed setup.
* Summarized project work and prepared the final technical documentation.
