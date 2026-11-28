---
title: "Guidance for Social Media Insights on AWS"
date: 2026-11-15
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

**Published:** 15 November 2026

[View the original post on Facebook](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2338745343557091)

A business may receive thousands of posts, comments, and reviews every day on Facebook, Instagram, or X. Reading and classifying them manually takes time, especially when the business needs to find out quickly what customers are complaining about or which products are attracting attention.

Guidance for Social Media Insights on AWS describes an architecture that automatically collects social media data, analyzes the content with Amazon Bedrock, and turns the results into information a business can act on.

## 1. Architecture overview

The pipeline uses a large language model (LLM) to extract structured information from each post:

- **Sentiment:** Whether the post is positive, negative, or neutral.
- **Topics:** The main subjects discussed.
- **Entities:** Names of products, brands, or organizations.
- **Locations:** Places mentioned in the post.

For example, a customer might write, “Product A is good, but delivery took too long in Hanoi.” The pipeline can identify the overall sentiment, the product, the delivery issue, and the location.

## 2. How the pipeline works

### Step 1. Collect social media data

Amazon ECS runs containers on AWS Fargate to maintain connections with the integrated social platforms. AWS Systems Manager Parameter Store holds credentials and access tokens, and Amazon ECR stores container images.

### Step 2. Receive new posts

New posts go into Amazon SQS. The queue separates collection from processing so the system can keep accepting posts during spikes in volume.

### Step 3. Coordinate processing

AWS Lambda runs individual processing tasks and AWS Step Functions coordinates the order in which they run. Smaller steps make the workflow easier to monitor and troubleshoot.

### Step 4. Analyze posts with Amazon Bedrock

The pipeline sends the post text to a foundation model through Amazon Bedrock. The LLM extracts sentiment, topics, entities, and locations, turning unstructured text into data that can be analyzed.

### Step 5. Process and store the results

Amazon Location Service can convert extracted place names into geographic coordinates. The pipeline then stores the original content and the extracted metadata in Amazon S3 for later queries and analysis.

### Step 6. Query and visualize the data

Amazon Athena runs SQL queries against the data in S3 without requiring a separate database. Amazon QuickSight can use the results to build dashboards for tracking customer sentiment, prominent topics, and discussion trends.

## 3. What each AWS service does

- **Amazon ECS and AWS Fargate:** Run the data collector.
- **Amazon ECR:** Stores container images.
- **AWS Systems Manager Parameter Store:** Stores access tokens.
- **Amazon SQS:** Receives and queues incoming data.
- **AWS Lambda:** Runs processing tasks.
- **AWS Step Functions:** Coordinates the workflow.
- **Amazon Bedrock:** Analyzes content with an LLM.
- **Amazon Location Service:** Converts place names into coordinates.
- **Amazon S3:** Stores data and analysis results.
- **Amazon Athena:** Queries data with SQL.
- **Amazon QuickSight:** Builds dashboards.

## 4. System design considerations

### Separate ingestion from processing

An SQS queue lets collection continue even when processing is delayed. It reduces dependencies between components and helps the pipeline absorb spikes in traffic.

### Use an LLM for multiple language tasks

Traditional approaches often require separate rules or models for different types of information. Bedrock lets one workflow handle several language tasks. Validate and normalize the model's output before storing it or using it in reports.

### Manage processing costs

If the system can tolerate some delay, it can collect posts into batches and process them on a schedule. This can reduce the number of model calls and lower operating costs.

## 5. System design takeaways

The guidance shows how an event-driven architecture can work with generative AI to handle a practical data problem. A complete pipeline can turn collected posts into information for analysis:

Social media → Data ingestion → Processing → AI analysis → Data storage → Analytics

Amazon Bedrock handles language analysis. SQS, Lambda, Step Functions, and S3 handle ingestion, orchestration, and storage.

The original reference architecture used Amazon Lookout for Metrics for anomaly detection. AWS ended support for that service on 10 October 2025. For a new deployment, consider an alternative such as Amazon OpenSearch anomaly detection or another option currently recommended by AWS.

## AWS references

- [Guidance for Social Media Insights on AWS](https://docs.aws.amazon.com/solutions/social-media-insights-on-aws/)
- [Architecture diagram (PDF)](https://d1.awsstatic.com/solutions/guidance/architecture-diagrams/social-media-insights-on-aws.pdf)
- [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/)
- [Amazon SQS](https://docs.aws.amazon.com/sqs/)
- [AWS Step Functions](https://docs.aws.amazon.com/step-functions/)
- [Amazon Athena](https://docs.aws.amazon.com/athena/)
- [Amazon QuickSight](https://docs.aws.amazon.com/quicksight/)

![Architecture illustration for social media insights on AWS](/images/3-BlogsPosted/3.1-Blog1/blogimage1.jpg)
