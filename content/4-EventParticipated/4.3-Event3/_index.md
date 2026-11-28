---
title: "Hear, Think, Speak"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “Hear, Think, Speak”

### Event Objectives

- Understand the concepts of **AI Agents**, Agentic AI, and Agentic Systems
- Explore AI-powered application security and automated security testing
- Learn how **AWS Resource Access Manager (AWS RAM)** enables secure resource sharing across multiple AWS accounts
- Understand multi-account architecture, resource permissions, and centralized governance
- Explore the architecture and implementation of **Voice AI Agents on AWS**
- Understand the trade-offs between different voice agent architectures and their practical applications

### Key Highlights

#### AI Agents and Automated Application Security

- Understand the concepts of **AI Agents**, Agentic AI, and Agentic Systems
- Explore the overview of Amazon Bedrock AgentCore, including Runtime and Memory
- Understand how autonomous AI agents can support application security throughout the development lifecycle
- Explore the **Frontier Agent** and its three main capabilities:
  - **Design Review:** Analyze architecture documents before code is written
  - **Code Review:** Automatically scan Pull Requests for vulnerabilities and exposed secrets
  - **Penetration Testing:** Autonomously test running applications for security vulnerabilities
- Understand how AI agents use autonomous reasoning to plan and execute security tasks
- Explore how AI-powered security agents verify vulnerabilities through actual exploitation rather than relying solely on theoretical findings

#### Securing Web Applications with AWS Security Agent

- Understand the limitations of traditional security testing:
  - Manual penetration testing is time-consuming
  - Specialized security experts are expensive
  - Testing coverage can vary depending on individual expertise
  - Third-party security audits can incur significant operational costs
- Explore how AWS Security Agent integrates into GitHub and GitLab Pull Requests
- Learn how automated code review provides comments directly on lines of code
- Understand how Auto-PR Fixes suggest valid code patches
- Examine the pricing model based on task-hours and the available free trial
- Recognize critical limitations of autonomous security agents:
  - **Auth Blocks:** MFA, biometrics, and mTLS can prevent agents from completing security tasks
  - **Logic Flaws:** Business-logic vulnerabilities are difficult to detect without sufficient context
  - **Task-Hour Accumulation:** Complex applications can consume task-hours quickly, making monitoring essential

#### AWS Resource Access Manager: Secure Resource Sharing Across AWS Accounts

- Understand how **AWS Resource Access Manager (AWS RAM)** enables secure sharing of AWS resources across accounts, Organizational Units (OUs), and entire AWS Organizations
- Explore the multi-account challenge and why sharing resources is preferable to duplicating them
- Understand the core components of a resource share:
  - **Resources:** AWS resources that are shared
  - **Principals:** AWS accounts, OUs, organizations, IAM roles, and users
  - **Managed Permissions:** Define the allowed actions and access conditions
  - **Resource Shares:** Regional containers that connect resources, principals, and permissions
- Learn the end-to-end resource-sharing workflow:
  - Enable sharing with AWS Organizations
  - Create a resource share
  - Add resources
  - Add principals
  - Attach managed permissions
- Explore the different categories of shareable AWS resources, including:
  - **Compute and Capacity:** EC2 Capacity Reservations, Capacity Blocks for ML, Dedicated Hosts
  - **Data, AI, and Operations:** Glue Data Catalog, databases, Amazon Bedrock custom models, SageMaker AI resources
  - **Networking:** VPC subnets, Transit Gateways, Route 53 Resolver rules, Cloud WAN
  - **Security and Resilience:** AWS Private CA, CloudHSM backups, Network Firewall policies
- Understand the differences between resource ownership and consumer access
- Explore how consumers access shared resources through native AWS service consoles, CLI, and APIs

#### Deep Dive: AWS RAM Permissions, Organizations, Regions, and Availability Zones

- Understand how **AWS RAM Managed Permissions** control access to shared resources
- Explore default and customer-managed permissions
- Learn how permissions define allowed actions, resource ARNs, principals, and additional conditions
- Understand how consumer IAM policies and Service Control Policies (SCPs) provide additional access restrictions
- Explore how AWS Organizations enables OU-targeted, invitation-free, membership-driven resource sharing
- Understand regional resource-sharing limitations and the handling of global resources
- Learn why Availability Zone IDs (AZ IDs) should be used instead of relying on AZ names when sharing subnets across accounts
- Explore how AZ names can map differently between accounts while AZ IDs remain consistent

#### Enterprise Architecture: AWS RAM in Multi-Account Environments

- Understand how AWS RAM supports centralized infrastructure management in enterprise landing zones
- Explore the **Shared VPC** architecture, allowing multiple accounts to use centrally managed network infrastructure
- Learn how shared subnets enable workload accounts to launch resources without duplicating VPC infrastructure
- Understand how centralized networking improves resource utilization and reduces unnecessary duplication
- Explore enterprise use cases involving shared services, security tooling, DNS, logging, and data platforms
- Understand how AWS RAM supports hub-and-spoke architectures and centralized resource management
- Learn operational best practices involving:
  - **AWS CloudTrail:** Audit resource-sharing activities
  - **Amazon EventBridge:** Monitor resource-sharing state changes
  - **AWS CloudFormation:** Manage resource shares through Infrastructure as Code
- Recognize the importance of quotas, AZ IDs, permission management, and ongoing resource monitoring

#### Voice AI on AWS: Building Enterprise-Ready Voice Agents

- Understand the architecture of a Voice AI system deployed within a customer's AWS account
- Explore the integration of web applications, softphones, phone calls, LLMs, and backend APIs
- Learn how **Amazon Bedrock** provides LLM capabilities through PrivateLink
- Understand the roles of AWS services in the architecture:
  - **AWS WAF and Application Load Balancer:** Handle web traffic and application access
  - **Amazon EC2:** Support SIP server infrastructure
  - **Amazon EKS:** Run voice agent workers
  - **Amazon S3:** Store call recordings and related outputs
  - **Amazon RDS and ElastiCache:** Support application data and caching
- Explore the anatomy of a voice call:
  - **Media Server:** Manage WebRTC communication
  - **Noise Cancellation:** Improve audio quality using Krisp
  - **Voice Activity Detection (VAD):** Detect speech and manage conversation turns using Silero and Smart Turn
  - **Speech-to-Text (STT):** Convert incoming speech into text
  - **LLM and Flow Engine:** Process user requests, execute tools, and retrieve information
  - **Text-to-Speech (TTS):** Convert generated responses into speech
- Understand latency considerations during voice interactions, including end-of-turn waiting time, LLM first-token latency, and interruption handling
- Explore post-call processing, including recording storage in S3, transcription, summarization, quality-control scorecards, and webhook integration

#### Real-World Voice AI Implementation: Vietnamese Banking Use Case

- Explore a proof of concept involving a top-tier Vietnamese bank
- Understand how voice agents support inbound and outbound banking interactions
- Examine practical use cases:
  - **Inbound Calls:** Handle card locking and transaction lookup requests
  - **Identity Verification:** Verify citizen ID and date of birth, with escalation to human agents after unsuccessful attempts
  - **Outbound Calls:** Conduct credit-card offer calls using scripted conversations
  - **Core Banking Integration:** Interact with banking systems through published APIs
- Review the reported implementation results:
  - 799 test calls within one month
  - 93% intent match across 871 labeled conversation turns
  - 35/35 outbound outcomes classified correctly
- Understand how human spot-checking and labeled data help evaluate system performance

#### Three Ways to Build a Voice Agent

- Understand three different approaches to voice agent architecture:
  - **Cascade Architecture:** ASR → LLM → TTS, separating speech recognition, language processing, and speech generation
  - **Speech-to-Speech (S2S):** A single speech model processes audio input and generates audio output
  - **Full-Duplex S2S:** Supports simultaneous listening and speaking through separate audio streams
- Compare the approaches in terms of latency, naturalness, control, cost, and language support
- Understand the advantages of cascade architecture, particularly its ability to provide checkpoints and greater control over generated responses
- Explore the potential of S2S models to preserve tone and emotional characteristics
- Recognize the challenges of full-duplex voice systems, including operational complexity and infrastructure costs
- Understand the current trade-offs between managed AWS services and self-hosted components

### Key Takeaways

#### AI Agent Development and Security

- Understand how autonomous AI agents can support design reviews, code reviews, and penetration testing
- Recognize the potential of AI agents to reduce the time and operational costs associated with traditional security testing
- Understand that automated security testing still faces challenges involving authentication, business logic, and resource consumption
- Recognize the importance of integrating security testing throughout the software development lifecycle

#### AWS Architecture and Resource Management

- Understand how **AWS RAM** enables resource sharing without duplicating infrastructure across AWS accounts
- Distinguish between resources, principals, managed permissions, and resource shares
- Understand how AWS Organizations and SCPs support centralized governance and least-privilege access
- Recognize the importance of Regions and AZ IDs when designing multi-account architectures
- Learn how shared VPCs and centralized networking can improve infrastructure utilization and consistency
- Understand the role of CloudTrail, EventBridge, and CloudFormation in resource-sharing operations

#### Voice AI and Enterprise Applications

- Understand the main components involved in building an end-to-end Voice AI system
- Recognize how Amazon Bedrock can be integrated with voice processing pipelines
- Understand the importance of latency, interruption handling, and conversation-turn detection
- Compare cascade, speech-to-speech, and full-duplex architectures
- Recognize the importance of integrating voice agents with existing enterprise APIs and backend systems
- Understand how real-world performance metrics can be used to evaluate AI-powered customer interactions

### Applying to Work

- Consider AI agents for automating design reviews, code reviews, and security testing in software development workflows
- Evaluate authentication requirements and business-logic limitations before relying on autonomous security agents
- Use **AWS RAM** when designing multi-account architectures that require centralized resource sharing
- Apply managed permissions, IAM policies, and SCP guardrails to enforce least-privilege access
- Consider shared VPC architectures when multiple workload accounts need to use common networking infrastructure
- Use CloudTrail and EventBridge to monitor and audit resource-sharing activities
- Consider Amazon Bedrock when integrating LLM capabilities into voice-based applications
- Evaluate latency, accuracy, language support, and operational costs when choosing a Voice AI architecture
- Design post-call processing workflows to store recordings, generate transcripts, summarize conversations, and evaluate interaction quality

### Event Experience

Attending **Hear, Think, Speak** provided an opportunity to explore several practical applications of AI and AWS technologies, ranging from autonomous security agents to enterprise resource management and voice-based AI systems.

The sessions on AI agents introduced how autonomous systems can support different stages of application security, including design reviews, code reviews, and penetration testing. The AWS RAM presentation provided a deeper understanding of multi-account architectures, centralized resource sharing, and access governance, particularly through practical enterprise scenarios.

The Voice AI session was especially valuable because it demonstrated how different technologies can work together to build an end-to-end conversational system. The Vietnamese banking use case provided a practical perspective on integrating AI agents with existing enterprise infrastructure while considering latency, accuracy, and operational requirements.

> Hear, Think, Speak expanded my understanding of AI agents, AWS multi-account architecture, and Voice AI systems while providing practical insights into the challenges of deploying secure, scalable, and reliable AI solutions in enterprise environments.

![Hear, Think, Speak event](/images/4-EventParticipated/4.3-Hear-Think-Speak/event-image.jpg)
