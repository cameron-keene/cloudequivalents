---
title: "re:Invent 2026 day 3: Aurora gets database branches, and DevOps Agent becomes Ops Agent"
date: 2026-12-02
description: "re:Invent day 3: Aurora PostgreSQL gets branches and Iceberg replication, DevOps Agent is now Ops Agent, and AI Factories add Claude and OpenAI."
tags: [reinvent, daily, aws, azure, gcp, databases, ai]
compares: [cloud-native-postgresql, managed-postgresql, operational-analytics, lake-tables, sharded-postgresql, aurora-mysql-compatible, cloud-console-assistant, on-prem-cloud]
sources:
  - title: "AWS helps agents do more with your data (AWS News Blog, Dec 2, 2026)"
    url: https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/
  - title: "Announcing database branching for Amazon Aurora PostgreSQL (Preview) (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/
  - title: "Database branches for Aurora PostgreSQL (Amazon Aurora User Guide)"
    url: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching.html
  - title: "Backup and restore in Azure Database for PostgreSQL (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/postgresql/backup-restore/concepts-backup-restore
  - title: "What is Neon Serverless Postgres? (Azure Native Integrations, previous versions, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/previous-versions/azure/partner-solutions/neon/overview
  - title: "Create a cluster: clone an active cluster (AlloyDB for PostgreSQL documentation)"
    url: https://docs.cloud.google.com/alloydb/docs/cluster-create
  - title: "Aurora PostgreSQL now supports integration with Amazon S3 Tables (Preview) (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/
  - title: "Mirroring Azure Database for PostgreSQL flexible server (Microsoft Fabric, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/fabric/mirroring/azure-database-postgresql
  - title: "What is Azure HorizonDB? (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/horizondb/overview
  - title: "Configure Apache Iceberg tables in BigQuery (Datastream documentation)"
    url: https://docs.cloud.google.com/datastream/docs/destination-blmt
  - title: "Announcing database cluster groups for Amazon Aurora MySQL (Preview) (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/announcing-database-cluster-groups-amazon-aurora-mysql-preview/
  - title: "Announcing data groups to simplify multi-tenancy in Amazon Aurora (Preview) (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/
  - title: "Elastic clusters in Azure Database for PostgreSQL (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/postgresql/elastic-clusters/concepts-elastic-clusters
  - title: "PostgreSQL interface for Spanner (Spanner documentation)"
    url: https://docs.cloud.google.com/spanner/docs/postgresql-interface
  - title: "AWS Ops Agent code change risk analysis is now generally available (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/ops-agent-code-change-analysis/
  - title: "AWS Ops Agent (formerly DevOps Agent) pricing"
    url: https://aws.amazon.com/ops-agent/pricing/
  - title: "AWS Ops Agent adds expertise for networking, AI, FinOps, and architecture (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-adds-domain-expertise/
  - title: "AWS Ops Agent adds directed mitigation plans to speed up incident response (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-directed-mitigation-plans/
  - title: "AWS Ops Agent adds constellations for cross-team incident response (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-constellations/
  - title: "Simplify your network operations with AWS Ops Agent for networking, now available in preview (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/announcing-AWS-ops-agent-for-networking-preview/
  - title: "AWS Ops Agent for FinOps (Preview) now works across your AWS Organization (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/
  - title: "AWS Ops Agent integrates with Well-Architected optimization (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/well-architected-optimization/
  - title: "Overview of Azure SRE Agent (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/sre-agent/overview
  - title: "Pricing and billing for Azure SRE Agent (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/sre-agent/pricing-billing
  - title: "Troubleshoot issues with Gemini Cloud Assist investigations (Google Cloud documentation)"
    url: https://docs.cloud.google.com/cloud-assist/investigations
  - title: "AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/
  - title: "From sovereign datacenters to the factory floor: Azure on your terms at Microsoft Ignite 2026 (Azure Blog, Dec 2, 2026)"
    url: https://azure.microsoft.com/en-us/blog/from-sovereign-datacenters-to-the-factory-floor-azure-on-your-terms-at-microsoft-ignite-2026/
  - title: "What is Foundry Local? (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/foundry-local/what-is-foundry-local
  - title: "Run Gemini anywhere, including on-premises, with Google Distributed Cloud (Google Cloud Blog)"
    url: https://cloud.google.com/blog/topics/hybrid-cloud/gemini-is-now-available-anywhere
  - title: "Google Distributed Cloud air-gapped FAQ (Google Cloud documentation)"
    url: https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/resources/faq
  - title: "Amazon SES introduces Global Shared Delivery for improved deliverability across AWS Regions (AWS What's New, Dec 2, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-global-shared-delivery/
  - title: "AWS Context is now generally available (AWS What's New)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/
---

Wednesday, the third day of re:Invent, was a database and operations day. AWS's [data post on the News Blog](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/) framed it as making Aurora "agent-ready", but the launches are useful whether or not agents are involved: Aurora PostgreSQL gets Git-style database branches and continuous replication into Apache Iceberg tables, and Aurora gets two new ways to split data across or inside clusters. On the operations side, every AWS DevOps Agent announcement now uses a new name, AWS Ops Agent, and its pre-deployment code review is generally available with a billing change coming. This post covers Wednesday, Dec 2 only. Most of it is preview. Billing models are described, not priced.

## Aurora PostgreSQL gets database branches (preview)

[Database branching for Aurora PostgreSQL](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/) gives each developer, AI coding agent or pull request its own isolated branch of a production database for testing migrations:

- Each branch runs on its own serverless compute that scales to zero, on copy-on-write storage, so changes in a branch don't touch production data.
- Branches inherit the parent cluster's encryption, IAM controls, database users and roles, and dynamic data masking policies. Aurora deletes a branch when its time-to-live expires.
- There's no separate charge for branching. You pay for the serverless compute branches use and for the data changed within each branch, at existing Aurora serverless rates.
- Preview is for Aurora PostgreSQL 17 and higher in US East (Ohio), Europe (Frankfurt) and Asia Pacific (Mumbai). The [user guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching.html) says not to use it for production workloads yet.

How this lines up:

| | AWS (preview) | Azure | Google Cloud |
|---|---|---|---|
| Closest first-party option | Aurora database branches | Point-in-time restore of [Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/backup-restore/concepts-backup-restore), which creates a new server | [AlloyDB clone](https://docs.cloud.google.com/alloydb/docs/cluster-create) through point-in-time recovery into a new cluster |
| Storage | Copy-on-write from the parent | Full new server with the source's tier, compute and storage settings | Copies data only; you add instances and configuration afterward |
| Lifecycle | Time-to-live, deleted automatically | You delete the server | Independent cluster you manage |
| What carries over | Encryption, IAM controls, users and roles, masking policies | The source's pricing tier, compute, storage size and backup settings | Data only; CMEK must be specified again |

The practical difference is cost and speed for short-lived test copies. A restored server or cloned cluster is a full, separately sized database that you clean up yourself. Aurora branches are meant to be disposable, one per pull request. Azure users who wanted branches used to have Neon Serverless Postgres as an Azure Native Integration, but Microsoft's docs now say [that integration is retired](https://learn.microsoft.com/en-us/previous-versions/azure/partner-solutions/neon/overview). Existing customers can transfer their projects to a Neon-managed organization. Compare: [Aurora PostgreSQL vs Azure HorizonDB](/compare/aws-aurora-postgresql-vs-azure-horizondb/), [Aurora PostgreSQL vs AlloyDB](/compare/aws-aurora-postgresql-vs-gcp-alloydb/) and [RDS for PostgreSQL vs Azure Database for PostgreSQL](/compare/aws-rds-postgresql-vs-azure-database-for-postgresql/).

## Aurora PostgreSQL replicates into Iceberg tables in S3 Tables (preview)

AWS already had zero-ETL integrations from Aurora into Redshift. The new [Aurora PostgreSQL integration with Amazon S3 Tables](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/) (preview) lands operational data in your data lake as Apache Iceberg tables instead, within minutes of a change:

- You pick a cluster, a target S3 Tables bucket and the scope (database, schema or table), and you can filter out columns such as PII at the source.
- After the initial sync, inserts, updates, deletes and schema changes replicate automatically. Any Iceberg engine can query the tables, including Athena and EMR.
- It's for Aurora PostgreSQL 16.4+, 17.4+ and 18.3+, on provisioned and Aurora Serverless clusters, in all commercial Regions where both services are available.

The other clouds each have an answer, but with a different table format or write model:

| | AWS (preview) | Azure | Google Cloud |
|---|---|---|---|
| Path | Aurora PostgreSQL to S3 Tables | [Fabric mirroring](https://learn.microsoft.com/en-us/fabric/mirroring/azure-database-postgresql) from Azure Database for PostgreSQL flexible server (GA), and from [HorizonDB](https://learn.microsoft.com/en-us/azure/horizondb/overview) | [Datastream to Apache Iceberg tables in BigQuery](https://docs.cloud.google.com/datastream/docs/destination-blmt) |
| Landing format | Iceberg | Delta Lake tables in OneLake | Iceberg (Parquet) in your Cloud Storage bucket |
| Updates and deletes | Replicated to the Iceberg tables | Continuously replicated into the mirrored tables | Append-only write mode only, so change events are kept as history rather than merged |

If you have standardized on Iceberg, the AWS and Google paths keep you in it, but Datastream's append-only mode means you rebuild the current state yourself. Fabric gives you a maintained copy of the source tables, in Delta. Compare: [zero-ETL vs Fabric mirroring](/compare/aws-rds-zero-etl-vs-azure-fabric-mirroring/), [zero-ETL vs Datastream](/compare/aws-rds-zero-etl-vs-gcp-datastream/), [S3 Tables vs OneLake](/compare/aws-s3-tables-vs-azure-onelake/) and [S3 Tables vs BigLake Iceberg tables](/compare/aws-s3-tables-vs-gcp-biglake-iceberg/).

## Two new ways to split Aurora data (preview)

- **Cluster groups, for Aurora MySQL.** [Database cluster groups](https://aws.amazon.com/about-aws/whats-new/2026/12/announcing-database-cluster-groups-amazon-aurora-mysql-preview/) manage several independent Aurora MySQL 8.4 clusters as one: coordinated minor version upgrades, maintenance and backups that restore to a consistent point in time. For data partitioned across those clusters, a serverless routing layer gives one endpoint and routes each query by schema, hash, modulo, prefix or column function. Tables or databases can move between clusters while the source keeps serving traffic. There's no extra charge during preview, and enrolled clusters are billed at standard Aurora rates. AWS says Aurora PostgreSQL support is coming.
- **Data groups, for Aurora PostgreSQL.** [Data groups](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/) treat each tenant as a unit inside a shared cluster, with its own AWS KMS key, its own restore from backup, and a move to another cluster in seconds with no application changes. The preview runs on Aurora PostgreSQL 19 beta 4 in the RDS Database Preview environment in US East (Ohio), so it's for evaluation only.

Cluster groups are a MySQL story, while the closest managed scale-out options on the other clouds are PostgreSQL-based or Spanner. Microsoft's is [elastic clusters in Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/elastic-clusters/concepts-elastic-clusters) (managed Citus, with row-based and schema-based sharding). Google's is Spanner, including its [PostgreSQL interface](https://docs.cloud.google.com/spanner/docs/postgresql-interface). Both are a single distributed database. Cluster groups keep separate clusters you can still tune one by one, with a router in front. Schema-based sharding in elastic clusters is the nearest Azure match for one-tenant-per-schema designs like data groups. Compare: [Aurora MySQL vs Azure Database for MySQL](/compare/aws-aurora-mysql-vs-azure-database-for-mysql/), [Aurora MySQL vs Cloud SQL for MySQL](/compare/aws-aurora-mysql-vs-gcp-cloud-sql-mysql/), [Aurora Limitless vs elastic clusters](/compare/aws-aurora-limitless-vs-azure-postgresql-elastic-clusters/) and [Aurora Limitless vs Spanner](/compare/aws-aurora-limitless-vs-gcp-spanner/).

## AWS DevOps Agent is now AWS Ops Agent

Wednesday's Ops Agent announcements describe it as "formerly DevOps Agent", and the [pricing page](https://aws.amazon.com/ops-agent/pricing/) calls it the next evolution of DevOps Agent: it now reviews code before deployment as well as investigating incidents. If you're searching docs or the console for the old name, that's why. What changed on Wednesday:

- **Code change risk analysis is GA.** [It reviews code changes before deployment](https://aws.amazon.com/about-aws/whats-new/2026/12/ops-agent-code-change-analysis/) against what the agent has learned about your production environment: whether a change will break observability metrics and alarms, whether IAM or resource policies will block it, and whether data flows will fail. You set the review depth per branch in a `.aws-code-review.yaml` file: static analysis, or deeper verification testing. Preview customers' release readiness review becomes this feature, and release testing is no longer available as of Dec 2, 2026.
- **A billing change is scheduled.** Code change risk analysis is free through Feb 2, 2027. After that, static analysis and verification testing are separate line items at different rates. The rest of Ops Agent bills per second of the time the agent spends actively working, with no charge while it's idle, and paid AWS Support plans receive monthly Ops Agent credits.
- **Incident response.** [Directed mitigation plans](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-directed-mitigation-plans/) let you define which actions the agent may take and approve each one before it runs. [Constellations](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-constellations/) let a lead agent space act as incident commander and pull in other teams' agent spaces.
- **Specialists.** [Networking](https://aws.amazon.com/about-aws/whats-new/2026/12/announcing-AWS-ops-agent-for-networking-preview/) (preview, at no charge) uses automated reasoning to verify network paths across accounts and Regions. [FinOps](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/) (preview, formerly AWS FinOps Agent) can now be set up once for a whole AWS Organization. [Well-Architected optimization](https://aws.amazon.com/about-aws/whats-new/2026/12/well-architected-optimization/), a service from AWS Support, is included with Business+, Enterprise and Unified Operations support plans. There's also new [AI workload operations expertise](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-adds-domain-expertise/) for Bedrock, AgentCore and SageMaker.

How this lines up:

| | AWS Ops Agent | Azure SRE Agent | Google Cloud |
|---|---|---|---|
| Incident investigation | Yes, with directed mitigation plans | [Yes](https://learn.microsoft.com/en-us/azure/sre-agent/overview), with run modes that decide whether mitigations run automatically or wait for approval | [Gemini Cloud Assist investigations](https://docs.cloud.google.com/cloud-assist/investigations) (preview) |
| Pre-deployment code review | Code change risk analysis (GA) | Connects to GitHub or Azure DevOps repositories to link deployments to incidents | Not covered by the investigations docs |
| Billing model | Per second of active agent time; code review free until Feb 2, 2027, then two separate line items | [Azure Agent Units](https://learn.microsoft.com/en-us/azure/sre-agent/pricing-billing): a fixed always-on charge per agent-hour plus token-based active usage | Since Apr 10, 2026, running investigations requires a Premium Support contract or access through your account team |

The main differences are when you pay and what the agent looks at. Azure SRE Agent charges while an agent exists, even if it's idle. AWS charges only for active work. AWS is also pushing the agent earlier, to pull requests, while the Microsoft and Google docs describe these tools mainly for incident response. If you're comparing the console assistants rather than the operations agents, see [AWS assistant vs Azure Copilot](/compare/aws-q-developer-vs-azure-copilot/) and [AWS assistant vs Gemini Cloud Assist](/compare/aws-q-developer-vs-gcp-gemini-cloud-assist/).

## Claude and OpenAI models in your own data center

[AWS AI Factories](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/), which put dedicated, AWS-managed AI infrastructure and services in a customer's data center, now offer Claude models from Anthropic and models from OpenAI through Amazon Bedrock, with inference running on-premises. You use the usual Bedrock APIs. AWS says the Nitro System enforces zero operator access on Trainium and NVIDIA GPUs, so neither AWS operators nor model providers can reach customer data. Model availability varies by geography.

The other clouds approach this differently:

- **Google Cloud** [made Gemini generally available on Google Distributed Cloud air-gapped](https://cloud.google.com/blog/topics/hybrid-cloud/gemini-is-now-available-anywhere) in 2025, with Gemini on GDC connected in preview at that time. Google's own models run there, alongside Gemma and other open models.
- **Azure**: on Wednesday Microsoft recapped that [Foundry Local is generally available on Azure Local](https://azure.microsoft.com/en-us/blog/from-sovereign-datacenters-to-the-factory-floor-azure-on-your-terms-at-microsoft-ignite-2026/), running models from a catalog next to your data, including in supported disconnected environments, and that Azure Local is expanding support for multi-GPU inference, on Dell, HPE and Lenovo hardware as validated systems become available. Check the [Foundry Local](https://learn.microsoft.com/en-us/azure/foundry-local/what-is-foundry-local) model catalog for the specific models you need.

What matters for choosing: AI Factories are fully managed by AWS, and GDC air-gapped is a [converged hardware-and-software system](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag/resources/faq) rather than software for your own servers, while Azure Local runs on validated partner hardware you buy. That's the same split as on the general-purpose comparisons, [Outposts vs Azure Local](/compare/aws-outposts-vs-azure-local/) and [Outposts vs Distributed Cloud connected](/compare/aws-outposts-vs-gcp-distributed-cloud-connected/).

## Also announced on Wednesday

- **Amazon SES Global Shared Delivery.** [SES can now send from warmed shared IP addresses in other AWS Regions](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-global-shared-delivery/) when that improves deliverability, while your email is still accepted, processed and logged in the Region you send from. It's on by default for accounts that started using SES in a Region on or after Nov 19, 2026, opt-in for existing customers, and at no additional cost. If data residency rules cover where outbound mail leaves from, review this setting.
- **AWS Context.** Wednesday's News Blog post also featured AWS Context, a business-context graph for agents. AWS's [What's New post](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/) dates its general availability to Dec 1, and AWS is making it free to create and store context graphs across its database and analytics services.

## Certifications

No new AWS, Microsoft or Google Cloud exam announcements appeared in the official certification feeds on Wednesday. Nearly everything above is preview or days old, so it's background reading rather than exam material for now. The Ops Agent rename is the one to remember, because study material written before re:Invent will say DevOps Agent.
