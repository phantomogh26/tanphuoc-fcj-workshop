---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Period:** 16/11/2026 – 22/11/2026

### Learning Priorities

* Compare options for collecting posts from Facebook groups and choose an approach for ongoing use.
* Build an automated pipeline for gathering listings of used electronics.
* Control collection expense and filter out irrelevant commercial-seller content.
* Move normalized scraping results into PostgreSQL in a repeatable way.
* Prepare the collector to run in a container and on a recurring schedule.

### Learning Activities Completed
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Test open-source Facebook crawlers<br>Tried an initial crawler built on public libraries, then investigated installation dependencies and JSON parsing failures before looking at alternatives. | 16/11/2026 | 16/11/2026 | [GitHub](https://github.com/) |
| 2 | Compare Apify Facebook scraping Actors<br>Ran an initial Actor and assessed its cost profile and the large share of posts coming from commercial sellers. | 17/11/2026 | 17/11/2026 | [Apify Store](https://apify.com/store) |
| 3 | Refine the collection setup<br>Switched to a lower-cost Actor, shortlisted active groups, and tuned sorting, post recency, collection settings, and seller-exclusion rules. | 18/11/2026 | 18/11/2026 | [Apify Documentation](https://docs.apify.com/) |
| 4 | Build the Python ingestion module<br>Added run initiation and dataset retrieval, normalized posts and author, image, and metadata fields, and implemented deduplication and database insertion. | 19/11/2026 | 19/11/2026 | [Apify API](https://docs.apify.com/api/v2) |
| 5 | Prepare container and scheduled execution<br>Set up Docker for development and prepared an AWS Lambda execution flow targeting a ten-minute collection interval; reviewed logs and error handling. | 20/11/2026 | 20/11/2026 | [Docker](https://docs.docker.com/), [AWS Lambda](https://docs.aws.amazon.com/lambda/) |

### Key Takeaways

* Compared several Facebook collection approaches and noted the drawbacks of the first open-source crawler.
* Selected an external scraping option that better matched reliability and budget needs.
* Lowered the estimated scraping charge from about $5 to $0.20 per 1,000 posts by changing Apify Actors.
* Compiled active groups relevant to second-hand electronics.
* Implemented the collector, structured ingestion, duplicate checks, and commercial-seller filtering.
* Prepared the pipeline for container packaging and recurring execution.
