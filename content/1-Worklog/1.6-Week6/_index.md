---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Period:** 19/10/2026 – 25/10/2026

### Learning Priorities

* Turn the clickstream scenario into requirements for collecting and analyzing data.
* Assess S3 as the storage layer and Kinesis Data Firehose as an ingestion option.
* Follow the path from incoming data to Athena queries and QuickSight visualizations.
* Relate the course architecture to the planned Apify-to-AWS data flow.

### Learning Activities Completed
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Analyze the Clickstream Data Analytics Use Case<br>I reviewed why the software company collects clickstream data; broke down source, ingestion, storage, query, and visualization requirements; reviewed AWS data service categories. | 19/10/2026 | 19/10/2026 | Customer #2: Use Case and Requirements<br>Customer #2: Requirements Breakdown<br>An Overview of Data Analytics on AWS |
| 2 | Select Amazon S3 as the Analytics Storage Layer<br>I studied S3 for analytics; reviewed buckets, objects, storage classes, and access patterns; studied Cross-Region Replication and object lifecycle for durability and storage management. | 20/10/2026 | 20/10/2026 | Why Amazon S3 for Storage?<br>Exploring Amazon S3<br>Amazon S3 Cross-Region Replication and Object Lifecycle |
| 3 | Choose a Data Ingestion Service with Amazon Kinesis<br>I distinguished batch and streaming ingestion; studied Kinesis Data Firehose delivery to storage; compared Kinesis options for the customer scenario. | 21/10/2026 | 21/10/2026 | Choosing a Service for Data Ingestion<br>Exploring Amazon Kinesis<br>Differences Between Amazon Kinesis Services |
| 4 | Query and Visualize Analytics Data<br>I reviewed how Athena queries S3 data and QuickSight visualizes results; traced the flow from Kinesis Data Firehose to S3, Athena, and QuickSight; considered how results support business decisions. | 22/10/2026 | 22/10/2026 | Accessing the Ingested Data<br>Exploring Amazon Athena<br>Visualizing the Data |
| 5 | Review the Data Analytics Architecture and Optimization Options<br>I summarized S3, Kinesis Data Firehose, Athena, and QuickSight; studied Week 2 optimizations, Exercise 2, proof-of-concept challenge, and assessment; compared with the proposed Apify-to-AWS project flow. | 23/10/2026 | 23/10/2026 | Customer #2: Solution Overview<br>Exercise 2 Walkthrough<br>Architecture Optimizations for Week 2 |

### Key Takeaways

* Outlined the stages of a serverless analytics pipeline for the customer scenario.
* Can describe how S3 and Kinesis Data Firehose support storage and ingestion.
* Can explain how Athena and QuickSight query and present analytics data.
* Connected the course pattern to the planned Apify-to-AWS flow.
