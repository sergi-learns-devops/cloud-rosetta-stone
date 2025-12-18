# ☁️ Cloud Rosetta Stone: AWS vs GCP

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![Last Updated](https://img.shields.io/badge/Updated-December_2025-blue?style=for-the-badge)

<div align="center">

[Español](README.md) • [English](README.en.md) • [Català](README.ca.md)

</div>

> **Your definitive guide to navigate between the two cloud computing giants**

---

## 📖 Introduction

If you're navigating the cloud world and find yourself migrating between platforms or simply want to understand the differences between the two cloud computing giants, you've come to the right place. This document is designed to be your quick reference guide when you need to find the equivalent of a service between **Amazon Web Services (AWS)** and **Google Cloud Platform (GCP)**.

Whether you're making a complete transition from one platform to another, evaluating options for a new project, or simply need to understand how things are named in each ecosystem, this comparison table will help you get oriented. We've compiled the most commonly used services and their equivalents, along with clear descriptions that will allow you to quickly understand what each one does.

It doesn't matter if you're an experienced developer or someone taking their first steps in the cloud: this document is designed to be accessible and useful. So, without further ado, let's dive into the fascinating world of cloud services! 🚀

---

## 📑 Table of Contents

- [💻 Compute](#-compute)
- [💾 Storage](#-storage)
- [🗄️ Databases](#️-databases)
- [🌐 Networking and Content](#-networking-and-content)
- [🔒 Security and Identity](#-security-and-identity)
- [📊 Analytics and Big Data](#-analytics-and-big-data)
- [🤖 Machine Learning and Artificial Intelligence](#-machine-learning-and-artificial-intelligence)
- [📡 Internet of Things (IoT)](#-internet-of-things-iot)
- [⚙️ DevOps and CI/CD](#️-devops-and-cicd)
- [📈 Monitoring and Observability](#-monitoring-and-observability)
- [💬 Messaging and Queues](#-messaging-and-queues)
- [📱 Mobile Applications and Services](#-mobile-applications-and-services)
- [🎬 Content and Media](#-content-and-media)
- [⛓️ Blockchain](#️-blockchain)
- [💰 Financial Services](#-financial-services)
- [🔧 Additional Services](#-additional-services)

---

## 💻 Compute

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **🖥️ Virtual Machines** | `EC2` (Elastic Compute Cloud) | `Compute Engine` | On-demand virtual machine service that allows running applications in the cloud with full control over the operating system and configuration. |
| **⚡ Serverless Functions** | `Lambda` | `Cloud Functions` | Serverless computing services that execute code in response to events, automatically scaling based on demand. |
| **🌱 Platform as a Service** | `Elastic Beanstalk` | `App Engine` | Managed platforms that simplify the deployment and scaling of web applications without needing to manage the underlying infrastructure. |
| **🐳 Orchestrated Containers** | `ECS` / `EKS` | `GKE` (Google Kubernetes Engine) | Orchestrated platforms for running and managing containerized applications. ECS/EKS for AWS and GKE for GCP, both based on Kubernetes. |
| **🚀 Serverless Containers** | `Fargate` | `Cloud Run` | Serverless services for running containers without needing to manage servers or clusters. |
| **📦 Batch Processing** | `AWS Batch` | `Cloud Batch` | Services for executing large-scale batch processing jobs without managing computing infrastructure. |
| **💡 Simplified VPS** | `Lightsail` | - | Simplified virtual machine service with fixed pricing and preset configuration (AWS only). |
| **🔄 VMware in the Cloud** | `VMware Cloud on AWS` | `VMware Engine` | Services that allow running VMware environments in the cloud with native integration. |
| **💻 Workstations** | `WorkSpaces` | `Cloud Workstations` | Managed virtual workstation services in the cloud for developers and teams. |

---

## 💾 Storage

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **📦 Object Storage** | `S3` (Simple Storage Service) | `Cloud Storage` | Scalable object storage for storing and retrieving any amount of data from anywhere, ideal for backups, static files, and big data. |
| **💿 Block Storage** | `EBS` (Elastic Block Store) | `Persistent Disk` | High-performance block storage for virtual machine instances with adjustable performance characteristics. |
| **📁 Shared File System** | `EFS` (Elastic File System) | `Filestore` | Shared and managed file systems that provide file storage accessible from multiple instances with NFS support. |
| **🪟 Windows File System** | `FSx for Windows File Server` | `Filestore` (SMB mode) | Shared file systems compatible with Windows Server Message Block (SMB) for Windows applications. |
| **⚡ Lustre File System** | `FSx for Lustre` | - | High-performance file system optimized for high-performance computing (HPC) and machine learning workloads (AWS only). |
| **🏢 NetApp File Storage** | `FSx for NetApp ONTAP` | - | Enterprise file system based on NetApp ONTAP for complex enterprise workloads (AWS only). |
| **🔧 OpenZFS File Storage** | `FSx for OpenZFS` | - | File system based on OpenZFS for workloads requiring ZFS compatibility (AWS only). |
| **🧊 Cold Storage** | `S3 Glacier` / `S3 Glacier Deep Archive` | `Cloud Storage` (Nearline / Coldline / Archive) | Low-cost storage services optimized for archive data and long-term backup with variable recovery times. |
| **💾 Backup and Recovery** | `AWS Backup` | `Cloud Backup` | Managed services to automate and centralize backup and data recovery across multiple services. |
| **📤 Data Transfer** | `DataSync` / `Snow Family` | `Transfer Service` / `Transfer Appliance` | Services for efficiently transferring large volumes of data to and from the cloud. |

---

## 🗄️ Databases

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **🗃️ Relational Databases** | `RDS` (Relational Database Service) | `Cloud SQL` | Managed relational database services that support MySQL, PostgreSQL, SQL Server, and other engines, eliminating the need for manual administration. |
| **📄 Document NoSQL Databases** | `DocumentDB` | `Firestore` | Managed document NoSQL databases for applications requiring schema flexibility and horizontal scalability. |
| **🔑 Key-Value NoSQL Databases** | `DynamoDB` | `Firestore` / `Bigtable` | Managed NoSQL databases for applications requiring low latency and high scalability with a key-value model. |
| **📊 Wide-Column NoSQL Databases** | `DynamoDB` | `Bigtable` | Wide-column NoSQL databases for applications requiring high scalability and performance for large data volumes. |
| **⚡ In-Memory Databases** | `ElastiCache` (Redis/Memcached) | `Memorystore` (Redis/Memcached) | High-performance in-memory caching services to improve application performance by reducing data access latency. |
| **🕸️ Graph Databases** | `Neptune` | - | Fully managed graph database for applications requiring work with complex relationships between data (AWS only). |
| **⏱️ Time Series Databases** | `Timestream` | - | Managed time series database for IoT and telemetry analysis (AWS only). |
| **📈 Data Warehouse** | `Redshift` | `BigQuery` | Fully managed data warehouses designed for analyzing large volumes of information with fast and scalable SQL queries. |
| **🔄 Multi-Model Databases** | `DynamoDB` | `Firestore` | Databases that support multiple data models (documents, key-value, graphs) on a single platform. |
| **🔄 Database Migration** | `Database Migration Service` (DMS) | `Database Migration Service` | Services for migrating databases to the cloud with minimal disruption and downtime. |
| **🗄️ Oracle Databases** | `RDS for Oracle` | `Bare Metal Solution` (Oracle) | Services for running Oracle databases in the cloud with managed or bare metal options. |

---

## 🌐 Networking and Content

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **🌍 Virtual Networks** | `VPC` (Virtual Private Cloud) | `VPC` (Virtual Private Cloud) | Isolated private networks in the cloud that allow creating a custom network environment with control over IPs, subnets, and routing tables. |
| **⚖️ Load Balancers** | `ELB` (Elastic Load Balancing) | `Cloud Load Balancing` | Services that distribute application traffic across multiple instances to improve availability and scalability. |
| **🌍 CDN** | `CloudFront` | `Cloud CDN` | Content delivery networks that deliver static and dynamic content from locations close to end users to reduce latency. |
| **🔗 DNS** | `Route 53` | `Cloud DNS` | Scalable and highly available DNS services that translate domain names to IP addresses and manage DNS records. |
| **🔌 Dedicated Connection** | `Direct Connect` | `Cloud Interconnect` | Services that provide dedicated network connections between on-premises data centers and the cloud for greater bandwidth and lower latency. |
| **🔐 VPN** | `VPN` (Site-to-Site / Client) | `Cloud VPN` | Virtual private network services to securely connect on-premises networks with cloud resources. |
| **🔗 Peering** | `VPC Peering` | `VPC Peering` | Services that allow connecting two VPCs to enable traffic between them using private IP addresses. |
| **🌐 NAT Gateway** | `NAT Gateway` | `Cloud NAT` | Network address translation services that allow instances in private subnets to connect to the Internet. |
| **🔥 Firewall** | `Network Firewall` | `Cloud Firewall` | Managed firewall services to protect applications and resources in the cloud with network security rules. |
| **🛡️ DDoS Protection** | `Shield` | `Cloud Armor` | Services for protection against distributed denial of service (DDoS) attacks for web applications. |
| **🛡️ WAF** | `WAF` (Web Application Firewall) | `Cloud Armor` | Web application firewalls that protect applications against common vulnerabilities and malicious attacks. |
| **🚪 API Gateway** | `API Gateway` | `API Gateway` / `Apigee` | Services that act as a single entry point for APIs, managing authentication, rate limiting, and request routing. |
| **🕸️ Service Mesh** | `App Mesh` | `Anthos Service Mesh` | Service mesh services for managing communication between microservices with integrated observability and security. |
| **🎯 Traffic Director** | `Global Accelerator` | `Traffic Director` | Services that improve the availability and performance of global applications through intelligent traffic routing. |

---

## 🔒 Security and Identity

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **👤 Identity Management** | `IAM` (Identity and Access Management) | `IAM` (Identity and Access Management) | Services that control access to resources by managing users, roles, and permissions securely and granularly. |
| **🔑 Key Management** | `KMS` (Key Management Service) | `Cloud KMS` | Services for creating and managing encryption keys used to protect data and applications. |
| **🔐 Secrets Management** | `Secrets Manager` | `Secret Manager` | Services that store and manage secrets such as passwords, API tokens, and certificates securely with automatic rotation. |
| **📜 SSL/TLS Certificates** | `Certificate Manager` (ACM) | `Certificate Manager` | Services for provisioning, managing, and deploying SSL/TLS certificates for applications and services. |
| **🏢 Active Directory** | `Directory Service` | `Managed Service for Microsoft Active Directory` | Managed directory services compatible with Microsoft Active Directory for enterprise authentication and authorization. |
| **🔓 Single Sign-On** | `SSO` (Single Sign-On) | `Identity Platform` | Single sign-on services that allow users to access multiple applications with a single set of credentials. |
| **🔍 Security Analysis** | `Security Hub` | `Security Command Center` | Centralized services for managing and analyzing security posture across multiple services and accounts. |
| **🕵️ Threat Detection** | `GuardDuty` | `Security Command Center` | Threat detection services that continuously analyze events and logs to identify malicious activity. |
| **🔎 Vulnerability Inspection** | `Inspector` | `Security Command Center` | Services that automatically evaluate applications and resources to detect security vulnerabilities. |
| **📋 Configuration Analysis** | `Config` | `Security Command Center` | Services that evaluate and audit resource configuration to ensure compliance with security policies. |
| **📦 Artifact Registry** | `Artifact` | `Artifact Registry` | Centralized repositories for storing and managing software artifacts, container images, and packages. |
| **🔐 Hardware Security Module** | `CloudHSM` | `Cloud HSM` | Dedicated hardware security modules for cryptographic operations with keys under customer control. |
| **🔒 Data Encryption** | `CloudHSM` / `KMS` | `Cloud HSM` / `Cloud KMS` | Services for encrypting data at rest and in transit with granular control over encryption keys. |

---

## 📊 Analytics and Big Data

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **📈 Data Warehouse** | `Redshift` | `BigQuery` | Fully managed data warehouses designed for analyzing large volumes of information with fast SQL queries. |
| **⚙️ Data Processing** | `EMR` (Elastic MapReduce) | `Dataproc` | Managed services for processing large volumes of data using frameworks like Hadoop and Spark quickly and efficiently. |
| **🌊 Data Streaming** | `Kinesis Data Streams` / `Kinesis Data Firehose` | `Pub/Sub` / `Dataflow` | Services for processing and analyzing real-time data streams for analytics and machine learning applications. |
| **🔄 ETL** | `Glue` | `Dataflow` / `Dataprep` | Extraction, transformation, and load (ETL) services for preparing and transforming data for analysis. |
| **🔍 Data Analytics** | `Athena` | `BigQuery` | Interactive query services that allow analyzing data directly from object storage using standard SQL. |
| **🏞️ Data Lake** | `S3` + `Lake Formation` | `BigLake` | Services and tools for building, managing, and protecting scalable data lakes. |
| **📝 Log Analytics** | `CloudWatch Logs Insights` | `Cloud Logging` | Services for querying and analyzing application and service logs for troubleshooting and analysis. |
| **📊 Business Intelligence** | `QuickSight` | `Looker` | Business intelligence services for creating interactive visualizations and dashboards from data. |
| **📚 Data Catalog** | `Glue Data Catalog` | `Data Catalog` | Centralized data catalogs for discovering, understanding, and managing data metadata in the organization. |
| **⚡ Real-Time Data Analytics** | `Kinesis Data Analytics` | `Dataflow` | Services for processing and analyzing real-time data streams with SQL queries or custom code. |
| **🧹 Data Preparation** | `Glue DataBrew` | `Dataprep` | Visual services for cleaning, normalizing, and preparing data without needing to write code. |
| **🔍 NoSQL Data Analytics** | `DocumentDB` (with analytics integration) | `BigQuery` (with Firestore) | Services for analyzing data stored in NoSQL databases using standard analytics tools. |

---

## 🤖 Machine Learning and Artificial Intelligence

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **🧠 ML Platform** | `SageMaker` | `Vertex AI` | Complete platforms for building, training, and deploying machine learning models at scale. |
| **🤖 AutoML** | `SageMaker Autopilot` | `AutoML` | Services that automate the machine learning model building process without requiring deep ML expertise. |
| **👁️ Computer Vision** | `Rekognition` | `Vision AI` | Image and video analysis services that can detect objects, scenes, text, and faces in visual content. |
| **💬 Natural Language Processing** | `Comprehend` | `Natural Language AI` | Natural language processing services that can analyze text, extract information, and understand sentiment. |
| **💭 Conversation and Chatbots** | `Lex` | `Dialogflow` | Services for building conversational interfaces and intelligent chatbots with natural language processing. |
| **🌍 Translation** | `Translate` | `Translation AI` | Automatic translation services that can translate text between multiple languages with high accuracy. |
| **🔊 Speech Synthesis** | `Polly` | `Text-to-Speech` | Services that convert text to natural speech with multiple voices and languages available. |
| **🎤 Speech Recognition** | `Transcribe` | `Speech-to-Text` | Services that convert audio to transcribed text with support for multiple languages and accents. |
| **⭐ Recommendations** | `Personalize` | `Recommendations AI` | Services that use machine learning to provide personalized recommendations to users. |
| **⚠️ Anomaly Detection** | `Lookout for Metrics` | `Anomaly Detection` | Services that use machine learning to detect anomalies in metrics and time series data. |
| **📈 Forecasting** | `Forecast` | - | Time series forecasting service that uses machine learning to predict future trends (AWS only). |
| **📄 Textract** | `Textract` | `Document AI` | Services that extract text and structured data from scanned documents using OCR and machine learning. |
| **🧬 Deep Learning Containers** | `Deep Learning Containers` | `Deep Learning VM` | Preconfigured images with deep learning frameworks for training models quickly and efficiently. |
| **🔄 ML Ops** | `SageMaker MLOps` | `Vertex AI Pipelines` | Tools and services for managing the complete lifecycle of machine learning models in production. |
| **📦 Feature Store** | `SageMaker Feature Store` | `Vertex AI Feature Store` | Centralized stores for storing, sharing, and managing machine learning features. |

---

## 📡 Internet of Things (IoT)

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **📡 IoT Platform** | `IoT Core` | `Pub/Sub` | Platforms for connecting, managing, and communicating with IoT devices securely and scalably. Note: Cloud IoT Core was deprecated in August 2023; GCP recommends using Pub/Sub directly. |
| **📊 IoT Analytics** | `IoT Analytics` | - | Service for analyzing IoT device data and obtaining insights (AWS only). |
| **🌐 Edge Computing** | `IoT Greengrass v2` | `Edge TPU` | Services that allow running computation and analysis on edge devices near where data is generated. Note: AWS IoT Greengrass v1 is being phased out; v2 is recommended. |
| **📱 Device Management** | `IoT Device Management` | `Pub/Sub` + `Cloud Functions` | Services for registering, organizing, and managing large fleets of IoT devices centrally. |
| **📈 Telemetry** | `IoT SiteWise` | - | Service for collecting, organizing, and analyzing industrial equipment data (AWS only). |
| **⚡ IoT Events** | `IoT Events` | - | Service for detecting and responding to IoT device events in real time (AWS only). |

---

## ⚙️ DevOps and CI/CD

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **🔄 CI/CD** | `CodePipeline` | `Cloud Build` | Continuous integration and deployment services that automate the process of building, testing, and deploying applications. |
| **🔨 Build** | `CodeBuild` | `Cloud Build` | Services for compiling source code, running tests, and creating production-ready artifacts. |
| **🚀 Deploy** | `CodeDeploy` | `Cloud Deploy` | Services for automating application deployment on EC2 instances, containers, or serverless functions. |
| **📦 Code Repository** | `CodeCommit` | `Cloud Source Repositories` | Managed Git-based source code repositories for storing and versioning code securely. |
| **🐳 Container Registry** | `ECR` (Elastic Container Registry) | `Container Registry` / `Artifact Registry` | Private registries for storing and managing Docker container images securely and scalably. |
| **⚙️ Configuration Management** | `Systems Manager` | `Cloud Deployment Manager` | Services for managing and automating the configuration of resources and applications in the cloud. |
| **🏗️ Infrastructure Orchestration** | `CloudFormation` | `Deployment Manager` / `Terraform` | Infrastructure as code services for defining, provisioning, and managing resources declaratively. |
| **🔧 Patch Management** | `Systems Manager Patch Manager` | `OS Config` | Services for automating the application of patches and updates on instances and operating systems. |
| **📝 Parameter Management** | `Systems Manager Parameter Store` | `Secret Manager` | Services for storing and managing configuration parameters and secrets centrally. |

---

## 📈 Monitoring and Observability

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **📊 Monitoring** | `CloudWatch` | `Cloud Monitoring` | Monitoring and observability services that collect metrics, logs, and events to help maintain application health and performance. |
| **📝 Logging** | `CloudWatch Logs` | `Cloud Logging` | Services for collecting, storing, and analyzing application and service logs for troubleshooting and auditing. |
| **🔍 Tracing** | `X-Ray` | `Cloud Trace` | Distributed tracing services for analyzing and debugging distributed applications and microservices. |
| **📊 Dashboards** | `CloudWatch Dashboards` | `Cloud Monitoring Dashboards` | Services for creating custom dashboards that visualize metrics and logs from applications and services. |
| **🚨 Alerts** | `CloudWatch Alarms` | `Cloud Monitoring Alerts` | Services for configuring alerts based on metrics and notifications when defined thresholds are reached. |
| **🤖 Synthetic Monitoring** | `Synthetics` | `Cloud Monitoring Uptime Checks` | Services for monitoring application availability and performance through automated synthetic tests. |
| **🗺️ Service Map** | `X-Ray Service Map` | `Cloud Trace` | Service map visualizations that show relationships and dependencies between application components. |
| **⚡ APM** | `X-Ray` | `Cloud Trace` / `APM` | Application Performance Monitoring services for analyzing application performance in real time. |

---

## 💬 Messaging and Queues

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **📬 Message Queues** | `SQS` (Simple Queue Service) | `Cloud Tasks` / `Cloud Pub/Sub` | Messaging services that allow decoupling application components through message queues. |
| **📢 Pub/Sub** | `SNS` (Simple Notification Service) | `Cloud Pub/Sub` | Publish/subscribe services for sending messages to multiple subscribers in a decoupled manner. |
| **🚌 Event Bus** | `EventBridge` | `Eventarc` | Event bus services for connecting applications using events in a decoupled and scalable manner. |
| **🔍 Message Filtering** | `SQS` / `SNS` | `Cloud Pub/Sub` | Services that allow filtering and routing messages based on attributes and content. |

---

## 📱 Mobile Applications and Services

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **📱 Mobile Backend** | `Amplify` | `Firebase` | Complete platforms for developing and deploying mobile and web applications with managed backend. |
| **🔐 Mobile Authentication** | `Cognito` | `Firebase Authentication` | Authentication and authorization services for mobile and web applications with support for multiple identity providers. |
| **🔔 Push Notifications** | `SNS` | `Firebase Cloud Messaging` | Services for sending push notifications to mobile devices in a scalable and reliable manner. |
| **💾 Mobile Storage** | `Amplify Storage` | `Firebase Storage` | Storage services for mobile applications with automatic synchronization and offline access. |
| **📊 Mobile Analytics** | `Pinpoint` | `Firebase Analytics` | Analytics services for mobile applications that provide insights into user behavior. |

---

## 🎬 Content and Media

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **🎥 Video Streaming** | `MediaLive` / `MediaPackage` | - | Services for processing, packaging, and distributing video content in streaming (AWS only). |
| **🎞️ Video Transcoding** | `Elemental MediaConvert` | - | Service for converting video files between different formats and resolutions (AWS only). |
| **💿 Video Storage** | `MediaStore` | - | Storage optimized for video content with low latency (AWS only). |
| **👁️ Video Analytics** | `Rekognition Video` | `Video Intelligence API` | Video analysis services that can detect objects, scenes, text, and activity in videos. |
| **📺 Live Streaming** | `IVS` (Interactive Video Service) | - | Service for interactive low-latency video streaming (AWS only). |

---

## ⛓️ Blockchain

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **⛓️ Managed Blockchain** | `Managed Blockchain` | - | Service for creating and managing blockchain networks using Hyperledger Fabric or Ethereum (AWS only). |
| **📒 Quantum Ledger Database** | `QLDB` (Quantum Ledger Database) | - | Cryptographically verifiable immutable ledger database (AWS only). |

---

## 💰 Financial Services

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **💳 Payments** | - | `Payment Gateway API` | Service for processing payments in applications (GCP only). |
| **🧾 Billing** | `Billing and Cost Management` | `Cloud Billing` | Services for managing billing, costs, and resource budgets in the cloud. |
| **💵 Cost Optimization** | `Cost Explorer` | `Recommender` | Services for analyzing and optimizing infrastructure costs in the cloud. |

---

## 🔧 Additional Services

| Service | AWS | GCP | Description |
|---------|-----|-----|-------------|
| **🔍 Search** | `CloudSearch` / `OpenSearch` | - | Managed search services for adding search capabilities to applications (AWS only). |
| **📧 Email** | `SES` (Simple Email Service) | `SendGrid` (partner) | Services for sending transactional and marketing emails reliably and scalably. |
| **🔄 Workflow** | `Step Functions` | `Workflows` | Services for orchestrating distributed application components through visual or code-based workflows. |
| **🔗 App Integration** | `AppSync` | - | Service for creating managed GraphQL APIs with real-time data synchronization (AWS only). |
| **🎮 Game Tech** | `GameLift` | - | Service for deploying, operating, and scaling multiplayer game servers (AWS only). |
| **🤖 Robotics** | `RoboMaker` | - | Service for developing, testing, and deploying robotic applications (AWS only). |
| **🛰️ Ground Station** | `Ground Station` | - | Service for controlling satellites and processing satellite data (AWS only). |
| **🚚 Migration Hub** | `Migration Hub` | - | Centralized service for tracking the progress of application migrations to AWS (AWS only). Note: In maintenance since November 2025. |
| **🔍 Application Discovery** | `Application Discovery Service` | - | Service for discovering and mapping on-premises applications before migrating to the cloud (AWS only). Note: In maintenance since November 2025. |
| **🖥️ Mainframe Modernization** | `Mainframe Modernization` | - | Service for modernizing and migrating mainframe applications to the cloud (AWS only). Note: In maintenance since November 2025. |
| **🔌 Cloud Endpoints** | - | `Cloud Endpoints` | Service for developing, deploying, and managing APIs (GCP only). |
| **⏰ Cloud Scheduler** | `EventBridge Scheduler` | `Cloud Scheduler` | Services for scheduling jobs and recurring tasks reliably. |
| **📋 Cloud Tasks** | - | `Cloud Tasks` | Service for managing distributed asynchronous tasks (GCP only). |
| **🌪️ Cloud Composer** | - | `Cloud Composer` | Managed Apache Airflow service for orchestrating data workflows (GCP only). |
| **🔀 Cloud Data Fusion** | - | `Cloud Data Fusion` | Visual service for building and managing ETL/ELT data pipelines (GCP only). |
| **🌊 Cloud Datastream** | `DMS` | `Datastream` | Services for replicating data in real time from relational databases. |
| **🌍 Cloud Spanner** | - | `Cloud Spanner` | Globally distributed relational database with strong transactional consistency (GCP only). |
| **⚡ Cloud Memorystore** | - | `Memorystore` | Managed in-memory cache service (GCP only, already included in databases section). |
| **📁 Cloud Filestore** | - | `Filestore` | Managed shared file system (GCP only, already included in storage section). |
| **☸️ Anthos** | - | `Anthos` | Platform for managing applications across multiple clouds and environments (GCP only). |
| **🚀 Cloud Run** | - | `Cloud Run` | Serverless platform for running containers (GCP only, already included in containers). |
| **🌱 App Engine** | - | `App Engine` | Platform as a service for web applications (GCP only, already included in compute). |
| **⚡ Cloud Functions** | - | `Cloud Functions` | Serverless functions (GCP only, already included in compute). |
| **🔨 Cloud Build** | - | `Cloud Build` | CI/CD service (GCP only, already included in DevOps). |
| **🚀 Cloud Deploy** | - | `Cloud Deploy` | Continuous deployment service (GCP only, already included in DevOps). |
| **📦 Cloud Source Repositories** | - | `Cloud Source Repositories` | Git code repositories (GCP only, already included in DevOps). |
| **📦 Artifact Registry** | - | `Artifact Registry` | Artifact registry (GCP only, already included in DevOps). |
| **📝 Cloud Logging** | - | `Cloud Logging` | Logging service (GCP only, already included in monitoring). |
| **📊 Cloud Monitoring** | - | `Cloud Monitoring` | Monitoring service (GCP only, already included in monitoring). |
| **🔍 Cloud Trace** | - | `Cloud Trace` | Tracing service (GCP only, already included in monitoring). |
| **📈 Cloud Profiler** | - | `Cloud Profiler` | Service for analyzing application performance in production (GCP only). |
| **🐛 Cloud Debugger** | - | `Cloud Debugger` | Service for debugging applications in production without affecting performance (GCP only). |
| **❌ Cloud Error Reporting** | - | `Error Reporting` | Service for tracking and analyzing errors in applications (GCP only). |
| **📋 Cloud Asset Inventory** | - | `Cloud Asset Inventory` | Service for discovering, monitoring, and analyzing all resources in GCP (GCP only). |
| **🗂️ Cloud Resource Manager** | - | `Cloud Resource Manager` | Service for organizing resources into projects, folders, and organizations (GCP only). |
| **💳 Cloud Billing API** | - | `Cloud Billing API` | API for managing billing and costs programmatically (GCP only). |
| **💡 Cloud Recommender** | - | `Recommender` | Service that provides recommendations for optimizing costs, security, and performance (GCP only). |
| **🛠️ Cloud Operations Suite** | - | `Cloud Operations` (formerly Stackdriver) | Complete suite of monitoring, logging, tracing, and debugging tools (GCP only). |

---

## 📝 Final Notes

**Cloud Rosetta Stone** is a quick and comprehensive reference guide that covers most of the main services available in AWS and GCP. Both providers offer hundreds of additional services with unique features that are constantly evolving. We recommend consulting the official documentation of each platform for detailed information on specific functionalities, pricing, and best practices.

Do you have suggestions to improve this comparison or want to add more services? Contributions are welcome! 🎉

---

<div align="center">

**Cloud Rosetta Stone** 🗿

**Last updated: December 2025** 📅

*Maintained with ❤️ for the cloud community*

</div>
