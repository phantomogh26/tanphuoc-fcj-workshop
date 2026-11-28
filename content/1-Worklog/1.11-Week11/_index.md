---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Period:** 23/11/2026 – 29/11/2026

### Learning Priorities

* Design a classification flow that separates relevant electronics offers from commercial advertising and other posts.
* Process scraped records through an AI Worker and track each record through defined states.
* Expose collected listings through FastAPI and support browsing by product.
* Build a marketplace-style Macket interface organized around electronics categories and MacBook models.
* Check how collection, processing, persistence, and presentation work together.

### Learning Activities Completed
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Define post classification rules<br>Outlined the AI processing stages and reviewed sample Facebook posts to distinguish relevant listings, commercial promotions, and signals of individual sellers. | 23/11/2026 | 23/11/2026 | — |
| 2 | Build the AI Worker<br>Set up the post-processing worker and its classification states; revisited vector embedding integration and how it could help match similar products. | 24/11/2026 | 24/11/2026 | [PostgreSQL](https://www.postgresql.org/docs/) |
| 3 | Expose listings through backend APIs<br>Added FastAPI routes for retrieving scraped posts and browsing by product, connected PostgreSQL queries, and reviewed the S3 media flow. | 25/11/2026 | 25/11/2026 | [FastAPI Documentation](https://fastapi.tiangolo.com/) |
| 4 | Develop the Macket storefront<br>Built a marketplace-style frontend, grouped listings into electronics categories and MacBook models, and connected the interface to backend APIs. | 26/11/2026 | 26/11/2026 | — |
| 5 | Test the integrated application flow<br>Tested Apify, ingestion, PostgreSQL on RDS, the AI Worker, and the web app together; logs showed that new records stayed pending because ingestion did not automatically start the worker. | 27/11/2026 | 27/11/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/) |

### Key Takeaways

* Set up the AI-based workflow for categorizing collected posts.
* Defined signals for relevant electronics listings and commercial sellers.
* Connected the backend APIs to Facebook data stored in PostgreSQL.
* Created the marketplace browsing interface with product-based categories.
* Verified the manual collection and ingestion path across the application components.
* Found an automation gap: ingestion did not trigger the AI Worker, leaving new records pending.
