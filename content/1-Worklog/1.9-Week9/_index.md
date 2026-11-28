---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Period:** 09/11/2026 – 15/11/2026

### Learning Priorities

* Set the scope for the Macket project, a service for finding second-hand electronics listings collected from Facebook.
* Translate product needs into an AWS design that considers growth and infrastructure cost.
* Prepare the core network, application host, database, and media storage services.
* Bring up the FastAPI environment and check communication among cloud components.
* Make the application reachable through its domain using HTTPS.

### Learning Activities Completed
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Scope the Macket project<br>Mapped the main product components and outlined how Facebook listings would be gathered and processed. | 09/11/2026 | 09/11/2026 | — |
| 2 | Plan the AWS foundation<br>Compared service options for the proposed cloud design, including EC2, RDS, S3, and Lambda, then reviewed infrastructure costs. | 10/11/2026 | 10/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 3 | Set up the VPC and application host<br>Created subnets, route tables, and Security Groups, launched Ubuntu on EC2, and enabled SSH administration. | 11/11/2026 | 11/11/2026 | [Amazon VPC](https://docs.aws.amazon.com/vpc/) |
| 4 | Connect the database tier<br>Provisioned PostgreSQL on RDS, limited database access, and established encrypted communication between EC2 and RDS. | 12/11/2026 | 12/11/2026 | [Amazon RDS](https://docs.aws.amazon.com/rds/) |
| 5 | Bootstrap the FastAPI service<br>Set up SQLAlchemy and PostgreSQL drivers, added health checks, and troubleshot database integration and embedding test failures. | 13/11/2026 | 13/11/2026 | [FastAPI Documentation](https://fastapi.tiangolo.com/) |
| 6 | Prepare media storage and web serving<br>Configured S3 for media, placed Nginx in front of the backend, and registered the application as a systemd service. | 14/11/2026 | 14/11/2026 | [Amazon S3](https://docs.aws.amazon.com/s3/) |
| 7 | Enable secure domain access<br>Pointed macket.io.vn to the server and issued an HTTPS certificate through Certbot. | 14/11/2026 | 14/11/2026 | [Certbot](https://certbot.eff.org/) |

### Key Takeaways

* Defined the initial product scope and AWS architecture for Macket.
* Put the baseline network, compute, database, and storage resources in place.
* Configured EC2 and verified its connection to PostgreSQL on RDS.
* Started the FastAPI backend and confirmed the application and database health checks.
* Fixed early database integration problems and tested vector embedding storage.
* Set up the domain, Nginx reverse proxy, and HTTPS access.
* Made the initial Macket interface reachable at macket.io.vn, providing a cloud base for continued development.
