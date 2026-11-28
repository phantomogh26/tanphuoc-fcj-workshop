---
title: "Self-Assessment"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During the **First Cloud AI Journey (FCAJ)** internship, I applied what I learned about AWS to **Macket**, an application for browsing second-hand electronics listings. The project gave me a concrete way to assess my progress in architecture, implementation, and troubleshooting.

### What I accomplished

- **Cloud architecture.** I compared Amazon EC2, Amazon RDS, Amazon S3, and AWS Lambda against the application's needs. I learned to explain service choices in terms of access, operating cost, and maintenance.
- **Application development.** I worked on importing listings into PostgreSQL, classifying them with an AI Worker, exposing them through FastAPI, and displaying them by product category in Macket.
- **Troubleshooting.** During an integration check, new records stayed pending because ingestion did not trigger the AI Worker. I learned to check the handoff between services and trace a single record through the system.
- **Technical communication.** The weekly worklog and workshop helped me document decisions, explain how to reproduce the setup, and record what each check actually verified.

### What I want to improve

1. **Test the complete flow earlier.** As soon as two stages are connected, I want to trace one sample listing from ingestion through processing to the storefront. I also want to check what happens when processing fails or a record arrives twice.
2. **Make failures easier to investigate.** I want to use a shared record identifier in the logs and define a clear way to spot listings that have stayed pending too long.
3. **Explain decisions with evidence.** When presenting a design, I want to state the requirement, the trade-off I accepted, and the result I can demonstrate.

My next goal is to make a working integration easier for another person to run, verify, and troubleshoot.

[Weekly worklog](../1-worklog/) · [Macket workshop](../5-workshop/)
