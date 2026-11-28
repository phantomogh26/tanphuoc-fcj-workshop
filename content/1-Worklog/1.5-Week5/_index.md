---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Period:** 12/10/2026 – 18/10/2026

### Learning Priorities

* Translate the e-commerce scenario into backend requirements and service choices.
* Examine Lambda and API Gateway as building blocks for request-driven serverless applications.
* Relate DynamoDB data modeling to the ways an application reads and writes information.
* Compare SNS and SQS in a loosely coupled, event-driven design.
* Review the proposed architecture and its performance and cost trade-offs.

### Learning Activities Completed
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Analyze the Customer Use Case and Backend Requirements<br>I reviewed the e-commerce scenario; identified the backend service to migrate; broke down request handling, data storage, asynchronous work, architecture components, and constraints. | 12/10/2026 | 12/10/2026 | Customer #1: Use Case and Requirements<br>Customer #1: Requirements Breakdown<br>Course Module 1 |
| 2 | Select a Serverless Compute Service with AWS Lambda<br>I reviewed serverless computing and Lambda Function, Runtime, Handler, Trigger, and Execution Role; traced how API Gateway invokes Lambda; identified suitable web-backend use cases. | 13/10/2026 | 13/10/2026 | Selecting a Serverless Compute Service<br>AWS Lambda Exploration<br>Compute on AWS |
| 3 | Choose a Database Service with Amazon DynamoDB<br>I reviewed scenario data needs; studied DynamoDB tables, items, attributes, partition keys, and sort keys; related access patterns to database design and service selection. | 14/10/2026 | 14/10/2026 | Choosing an AWS Database Service<br>DynamoDB Exploration<br>Databases on AWS |
| 4 | Design Event-Driven and Decoupled Application Components<br>I studied event-driven and asynchronous communication; reviewed SNS topics, publishers, and subscribers; studied SQS queues, buffering, SNS versus SQS use cases, and benefits of decoupling. | 15/10/2026 | 15/10/2026 | Building Event-Driven Architectures<br>SNS Exploration<br>Decoupling Solutions on AWS |
| 5 | Review the Serverless Backend Solution and Architecture Optimizations<br>I traced API Gateway, Lambda, DynamoDB, SNS, and SQS; reviewed performance and cost recommendations, Exercise 1, the proof-of-concept challenge, and the assessment in relation to the MacBook deal discovery application. | 16/10/2026 | 16/10/2026 | Customer #1: Solution Overview<br>Exercise 1 Walkthrough<br>Architecture Optimizations for Week 1 |

### Key Takeaways

* Mapped customer requirements to a serverless backend design.
* Can explain how API Gateway, Lambda, and DynamoDB support a web backend.
* Can distinguish SNS notifications from SQS-based buffering and background processing.
* Reviewed performance and cost factors in the proposed design for the MacBook deal discovery application.
