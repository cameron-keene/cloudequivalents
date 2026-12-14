---
title: "This week in cloud equivalents: Dec 7 – Dec 13, 2026"
date: 2026-12-14
description: "AWS STS lets your OIDC provider limit which roles a token can assume, Aurora DSQL adds PITR, Bigtable gets an in-memory tier, and long-audio TTS APIs retire."
tags: [weekly, aws, azure, gcp, certification]
compares: [external-workload-federation, distributed-sql, nosql-cache, text-to-speech, app-platform, multi-account-organization, access-review, cdn, dedicated-connection, privileged-access]
sources:
  - title: "AWS STS now supports additional controls for OIDC federation via AssumeRoleWithWebIdentity (AWS What's New, Dec 8, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/sts-oidc-federation-controls/
  - title: "AssumeRoleWithWebIdentity (AWS STS API Reference)"
    url: https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html
  - title: "Workload identity federation (Microsoft Entra Workload ID, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation
  - title: "Flexible federated identity credentials (preview) (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-flexible-federated-identity-credentials
  - title: "Workload Identity Federation (Google Cloud IAM documentation)"
    url: https://docs.cloud.google.com/iam/docs/workload-identity-federation
  - title: "Amazon Aurora DSQL now supports point-in-time recovery (AWS What's New, Dec 10, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-point-in-time-recovery/
  - title: "Point-in-time recovery (Amazon Aurora DSQL User Guide)"
    url: https://docs.aws.amazon.com/aurora-dsql/latest/userguide/point-in-time-recovery.html
  - title: "Amazon Aurora DSQL pricing (AWS)"
    url: https://aws.amazon.com/rds/aurora/dsql/pricing/
  - title: "Amazon Aurora DSQL previews always-online upgrade to MVR 2026.1 (AWS What's New, Dec 8, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-major-version-upgrades-preview/
  - title: "Amazon Aurora DSQL now supports AWS CloudFormation for CDC streams (AWS What's New, Dec 11, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/
  - title: "Point-in-time recovery (PITR) overview (Spanner documentation)"
    url: https://docs.cloud.google.com/spanner/docs/pitr
  - title: "Continuous backup with point-in-time restore in Azure Cosmos DB (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/cosmos-db/continuous-backup-restore-introduction
  - title: "Bigtable release notes, Dec 11, 2026"
    url: https://docs.cloud.google.com/bigtable/docs/release-notes
  - title: "In-memory tier overview (Bigtable documentation)"
    url: https://docs.cloud.google.com/bigtable/docs/in-memory-overview
  - title: "DAX and DynamoDB consistency models (Amazon DynamoDB Developer Guide)"
    url: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.consistency.html
  - title: "Amazon DynamoDB caching is now available with Amazon ElastiCache Serverless for Valkey (AWS What's New, Nov 17, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/dynamodb-caching-elasticache/
  - title: "How DynamoDB caching works (Amazon ElastiCache Developer Guide)"
    url: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/ddb-caching-how-it-works.html
  - title: "Azure Cosmos DB integrated cache (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/cosmos-db/integrated-cache
  - title: "Google Cloud release notes, Dec 9, 2026 (Text-to-Speech Long Audio Synthesis deprecation)"
    url: https://docs.cloud.google.com/release-notes#December_09_2026
  - title: "Create long-form audio (Cloud Text-to-Speech documentation)"
    url: https://docs.cloud.google.com/text-to-speech/docs/create-audio-text-long-audio-synthesis
  - title: "Batch synthesis API for text to speech (Azure Speech, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/batch-synthesis
  - title: "Creating long audio files (Amazon Polly Developer Guide)"
    url: https://docs.aws.amazon.com/polly/latest/dg/asynchronous.html
  - title: "Model retirement schedule (Microsoft Foundry, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule
  - title: "Generally Available: Post-quantum TLS key exchange for Azure App Service and Azure Functions (Azure Updates, Dec 7, 2026)"
    url: https://azure.microsoft.com/updates?id=582748
  - title: "Post-quantum TLS for Azure App Service and Azure Functions (Azure App Service team blog)"
    url: https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html
  - title: "AWS Support for Post-Quantum Confidentiality (AWS)"
    url: https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/
  - title: "AWS Organizations introduces one-time passcode verification for accepting account invitations (AWS What's New, Dec 8, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-orgs-one-time-passcode-verification/
  - title: "AWS IAM extends the no-cost unused access analyzer to all accounts that disable role manager (AWS What's New, Dec 11, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/iam-extends-no-cost-analyzer/
  - title: "Amazon CloudFront VPC origins now support NLBs with TLS listeners (AWS What's New, Dec 10, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-cloudfront-vpc-origins-nlb-tls/
  - title: "AWS Direct Connect announces maintenance signaling BGP communities (AWS What's New, Dec 9, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/direct-connect-maintenance-bgp/
  - title: "Google Cloud release notes, Dec 8, 2026 (Privileged Access Manager)"
    url: https://docs.cloud.google.com/release-notes#December_08_2026
  - title: "Cloud Load Balancing release notes, Dec 8, 2026 (HTTP/2 cookie header limit)"
    url: https://docs.cloud.google.com/load-balancing/docs/release-notes#December_08_2026
  - title: "Generally Available: Microsoft Azure now available from new cloud region in Taiwan (Azure Updates, Dec 8, 2026)"
    url: https://azure.microsoft.com/updates?id=582662
  - title: "Generally Available: Terraform support for Azure HorizonDB (Azure Updates, Dec 7, 2026)"
    url: https://azure.microsoft.com/updates?id=578291
  - title: "What's new in Azure Catalyst (formerly Azure Migrate) (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/migrate/whats-new?view=migrate
  - title: "Azure Storage innovations: Built to evolve for AI, cloud-native, and mission-critical applications (Azure Blog, Dec 9, 2026)"
    url: https://azure.microsoft.com/en-us/blog/azure-storage-innovations-built-to-evolve-for-ai-cloud-native-and-mission-critical-applications/
  - title: "AWS Certified Advanced Networking – Specialty (AWS Certification)"
    url: https://aws.amazon.com/certification/certified-advanced-networking-specialty/
---

With re:Invent and Ignite behind us, the official feeds slowed down. Azure Updates posted five items all week, and most AWS launches added features to existing services. A few changes still shift how the three clouds compare. AWS STS can now enforce a list of allowed roles that your identity provider puts in the token. Aurora DSQL gained point-in-time recovery. Bigtable now has an in-memory tier that does a job similar to DAX. And Google and Microsoft are both retiring their long-audio text-to-speech APIs. A follow-up to [last week's post-quantum story](/blog/this-week-in-cloud-equivalents-nov-30-dec-6/), smaller items, and certifications are at the end.

## AWS STS lets your OIDC provider limit which roles a token can assume

On Dec 8, AWS added [optional controls to `AssumeRoleWithWebIdentity`](https://aws.amazon.com/about-aws/whats-new/2026/12/sts-oidc-federation-controls/) that come from the identity provider rather than from IAM. The provider adds AWS-namespaced claims to the OIDC tokens it issues, and STS checks them. The [API reference](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html) describes three of them. Each claim name is the AWS namespace ` https://aws.amazon.com/ ` followed by the short name below.

- **`roles`** is an allow list of role ARNs. The caller still picks the role with `RoleArn`, and the role's trust policy still has to allow the call, but if that ARN is missing from the list, STS fails the request with `InvalidIdentityToken`. A match sets the `sts:RoleAuthorizedByIdp` condition key to true. Require that key in a trust policy or a resource control policy and tokens without a matching list entry are shut out of the role.
- **`role_session_name`** sets the session name. If the caller also passes `RoleSessionName`, the two must match exactly.
- **`session_duration`** (a whole number from 900 to 43,200) sets a maximum: STS uses the lower of the claim and the requested duration, so the claim only ever makes sessions shorter. Because the default request is one hour, a claim above 3,600 only matters if the caller asks for longer.

Tokens without these claims work as before. Here's how the other two clouds decide which identity an external token can become:

| | AWS STS | Microsoft Entra workload identity federation | Google Cloud Workload Identity Federation |
|---|---|---|---|
| Where the trust lives | IAM OIDC provider plus the role's trust policy | A [federated identity credential](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation) on a user-assigned managed identity or app registration. Issuer, subject and audience must match the token exactly, including case | A [workload identity pool provider](https://docs.cloud.google.com/iam/docs/workload-identity-federation), with attribute mappings and a CEL attribute condition |
| Matching beyond fixed values | Condition keys in the trust policy | [Flexible federated identity credentials](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-flexible-federated-identity-credentials) (preview) add an expression language, only for tokens issued by GitHub, GitLab and Terraform Cloud | Attribute conditions can test claims in the incoming token and the attributes you mapped from them |
| Provider-issued allow list of targets | New: the `roles` claim | No equivalent claim in Microsoft's docs | No standard claim. Map a custom claim to an attribute and grant each service account or resource to `principalSet://…/attribute.NAME/VALUE` |

What this means: on Azure and Google Cloud, the rule for which workload becomes which identity is still written on the cloud side. AWS still keeps that rule in the role's trust policy, but the token can now narrow it further. If you run your own token service or a CI system that federates into all three clouds, you can enforce, from the issuer, which AWS roles each workload may assume, on top of the trust policy. On the other two clouds you'll still keep per-identity federated credentials or pool conditions. Read it the other way too: if you're moving from AWS to Azure, any controls you put in these claims have to be rebuilt as federated credentials. For security exam study (SCS-C03, SC-300), the takeaway is that the provider's token can now narrow AWS role assumption. Compare: [IAM OIDC federation and Roles Anywhere vs Entra workload identity federation](/compare/aws-iam-roles-anywhere-vs-azure-workload-identity-federation/) and [AWS vs Google Cloud Workload Identity Federation](/compare/aws-iam-roles-anywhere-vs-gcp-workload-identity-federation/).

## Aurora DSQL gets point-in-time recovery

Aurora DSQL, AWS's serverless active-active distributed SQL database, could previously recover only from periodic backups. On Dec 10 AWS added [point-in-time recovery](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-point-in-time-recovery/). From the [user guide](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/point-in-time-recovery.html):

- It's **off by default**. You set a recovery period of 1 to 35 days per cluster, and each Region of a multi-Region cluster has its own.
- A restore **always creates a new cluster** with a new endpoint. With a `timespec` target it's precise to the nanosecond.
- A **deleted cluster** stays restorable until the deletion time plus the recovery period.
- It's separate from AWS Backup, which still takes scheduled full backups. You can use both.
- Billing model: storage based on average cluster size plus the journal writes kept within the window, and a charge per restore. See the [DSQL pricing page](https://aws.amazon.com/rds/aurora/dsql/pricing/) for rates.

The same week, AWS previewed [always-online major version upgrades](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-major-version-upgrades-preview/) to MVR 2026.1, which is based on PostgreSQL 18. The old and new versions share storage while you test, and rollback stays possible until you decommission the old one. In the preview it only works on ephemeral clusters, which are single-Region and deleted after at most 7 days. DSQL CDC streams also gained a [CloudFormation resource](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/), `AWS::DSQL::Stream`.

| | Aurora DSQL | Spanner | Azure Cosmos DB (closest multi-region-write option) |
|---|---|---|---|
| Window | 1 to 35 days, off by default | [One hour by default, up to seven days](https://docs.cloud.google.com/spanner/docs/pitr) via `version_retention_period` | [7, 30 or 35 days](https://learn.microsoft.com/en-us/azure/cosmos-db/continuous-backup-restore-introduction), depending on the continuous backup tier |
| How you recover | Restore the whole cluster to a new cluster | Stale-read rows back into the live database, export and reimport a table, or back up or export at a past timestamp and restore into a new database | Restore to a new account, or restore deleted databases and containers into the existing account |
| Deleted database | Restorable within the recovery period | PITR doesn't cover a dropped database. Google points to deletion protection | Restorable within the retention period |

What this means: Spanner's recovery window is shorter, but it can fix individual rows in place. DSQL now has a longer window and covers deleted clusters, but recovery is always to a new cluster. If you're moving between them, adjust your runbooks to match. Azure still has no relational equivalent of DSQL. See [Aurora DSQL vs Spanner](/compare/aws-aurora-dsql-vs-gcp-spanner/) and [Aurora DSQL on Azure](/compare/aws-aurora-dsql-vs-azure/).

## Bigtable's in-memory tier: Google's answer to DAX

Google made the [Bigtable in-memory tier](https://docs.cloud.google.com/bigtable/docs/release-notes) generally available on Dec 11, in the Enterprise Plus edition only. Until now, Google Cloud users typically put a cache they manage, such as Memorystore, in front of Bigtable, and handled invalidation in their own code. According to the [overview](https://docs.cloud.google.com/bigtable/docs/in-memory-overview), you turn the tier on at the cluster level and route reads through an app profile configured for it. It uses the regular Bigtable client, but only Java (2.77.0+) and Go (1.52.0+) are supported so far.

| | DynamoDB Accelerator (DAX) | DynamoDB caching with ElastiCache Serverless for Valkey | Cosmos DB integrated cache | Bigtable in-memory tier |
|---|---|---|---|---|
| What you deploy | A DAX cluster and the DAX client | A serverless Valkey 9+ cache with caching turned on at creation, plus an integration client ([GA Nov 17](https://aws.amazon.com/about-aws/whats-new/2026/11/dynamodb-caching-elasticache/)) | Dedicated gateway nodes, with the SDK in gateway mode | A cluster setting and an app profile. Takes up to 30 minutes to provision |
| Which reads it serves | Eventually consistent. [Strongly consistent reads](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.consistency.html) go to DynamoDB and aren't cached | Eventually consistent. [Strong reads](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/ddb-caching-how-it-works.html) go to DynamoDB and refresh the cache | Point reads and queries with [session or eventual consistency](https://learn.microsoft.com/en-us/azure/cosmos-db/integrated-cache) | Single-row point reads of the latest version only. No scans, no SQL |
| Notable limits | Strongly consistent and transactional reads pass through. Cluster sized in nodes | Can't be turned on for an existing cache | Each gateway node has its own cache | Java/Go clients only, single-cluster routing only, 1 MiB rows, not available with CMEK |
| Billing model | DAX nodes | ElastiCache Serverless and DynamoDB usage, with no extra charge for the feature | Gateway nodes. Cache hits cost zero RUs | Bigtable nodes. Reads above each node's base capacity are billed with a multiplier on the node's hourly cost |

What this means: all three clouds now offer a managed read cache for their NoSQL database, but they differ in which reads they serve: DAX and ElastiCache cover eventually consistent reads including queries and scans, Cosmos covers session and eventual reads, and Bigtable covers only single-row point reads. Teams moving from DynamoDB to Bigtable no longer have to add their own cache for hot keys, if they use Java or Go and don't need CMEK. Scans and SQL still hit storage. See [DAX vs Cosmos DB integrated cache](/compare/aws-dynamodb-dax-vs-azure-cosmos-db-integrated-cache/).

## Long-form text to speech: Google and Azure retire their long-audio APIs

Google's Dec 9 [release notes](https://docs.cloud.google.com/release-notes#December_09_2026) announced that Text-to-Speech Long Audio Synthesis (`synthesizeLongAudio`, v1 and v1beta1) was deprecated on Nov 25. The shutdown date is **Jan 28, 2027**; after that the method returns 404. Google's guidance is to do the chunking yourself (each request is capped at 5,000 bytes), synthesize the pieces with the standard or streaming API, and stitch the audio, or try Gemini-TTS ([details](https://docs.cloud.google.com/text-to-speech/docs/create-audio-text-long-audio-synthesis)).

Azure is also retiring its older Long Audio API (Apr 1, 2027), but it already has a GA replacement, the [batch synthesis API](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/batch-synthesis).

| | Amazon Polly | Azure Speech | Google Cloud Text-to-Speech |
|---|---|---|---|
| Server-side long-form job | [`StartSpeechSynthesisTask`](https://docs.aws.amazon.com/polly/latest/dg/asynchronous.html): up to 100,000 billable (200,000 total) characters, output to your S3 bucket, optional SNS notification | Batch synthesis API (GA): submit text or SSML, poll, download, including audio longer than 10 minutes | None after Jan 28, 2027 |
| What's retiring | — | Long Audio API, Apr 1, 2027 | Long Audio Synthesis, Jan 28, 2027 |
| What you build | Nothing extra | Move from Long Audio to batch synthesis | Your own chunking, synthesis and audio stitching |

What this means: if you're moving an audiobook or document-narration pipeline from Polly to Google Cloud, plan to write the orchestration that Polly's async task handled for you. Moving to Azure maps more cleanly, as long as you target batch synthesis and not the retiring API. One more Azure date for speech workloads: the Foundry [model retirement schedule](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule) currently lists the Azure OpenAI `tts` 001, `tts-hd` 001 and `gpt-4o-mini-tts` 2025-03-20 models retiring on Jan 20, 2027, and `whisper` 001 on Feb 26, 2027. See [Polly vs Azure Speech](/compare/aws-polly-vs-azure-speech/) and [Polly vs Cloud Text-to-Speech](/compare/aws-polly-vs-gcp-text-to-speech/).

## Follow-up: post-quantum TLS reaches Azure App Service and Functions

In our [Nov 2–8 post](/blog/this-week-in-cloud-equivalents-nov-2-nov-8/) we compared post-quantum TLS at the CDN edge, and [last week](/blog/this-week-in-cloud-equivalents-nov-30-dec-6/) we looked at where each provider stands overall. On Dec 7 Azure posted that [App Service and Functions](https://azure.microsoft.com/updates?id=582748) now negotiate hybrid X25519MLKEM768 key exchange with compatible TLS 1.3 clients (GA, rolling out). According to the [App Service team's post](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html), it's opportunistic and managed by the platform. You can't switch it on or off, and raising the minimum TLS version to 1.3 still lets clients connect without it. It covers the client-to-front-end connection only, not front end to worker, and Functions on Azure Container Apps aren't included.

The AWS counterparts work differently. AWS's [post-quantum readiness page](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/) lists ALB and NLB as opt-in: you choose a TLS policy that prefers hybrid key exchange on the listener. CloudFront has it on by default for viewer connections. On Azure's PaaS front end it's automatic, with no setting to change it. On AWS load balancers you opt in by choosing a TLS policy that prefers hybrid key exchange. See [Elastic Beanstalk vs App Service](/compare/aws-elastic-beanstalk-vs-azure-app-service/).

## Also this week

- **AWS Organizations invitation passcodes.** An invitation can now [require a one-time passcode](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-orgs-one-time-passcode-verification/) sent to the invited account's root email. With that turned on, someone holding only IAM permissions can't move the account into another organization. Available in US East (N. Virginia). Compare: [Organizations vs management groups](/compare/aws-organizations-vs-azure-management-groups/).
- **Free unused-access analyzer, longer.** IAM now gives [every account that disables role manager](https://aws.amazon.com/about-aws/whats-new/2026/12/iam-extends-no-cost-analyzer/) a no-cost unused access analyzer for 120 days, up from 90, once per account. After that it's removed, and you can create one at standard Access Analyzer pricing. Compare: [Access Analyzer vs Policy Intelligence](/compare/aws-iam-access-analyzer-vs-gcp-policy-intelligence/).
- **CloudFront VPC origins with TLS NLBs.** NLBs with [TLS listeners can now be private VPC origins](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-cloudfront-vpc-origins-nlb-tls/), so TLS can end at a load balancer in a private subnet, at no extra cost. Compare: [CloudFront vs Front Door](/compare/aws-cloudfront-vs-azure-front-door/).
- **Direct Connect maintenance signals.** Before planned maintenance, AWS now [tags routes with BGP communities](https://aws.amazon.com/about-aws/whats-new/2026/12/direct-connect-maintenance-bgp/) (7224:2200 and RFC 8326 GRACEFUL_SHUTDOWN). Your routers can match them and move traffic before routes are withdrawn. This applies to private and transit virtual interfaces. Compare: [Direct Connect vs ExpressRoute](/compare/aws-direct-connect-vs-azure-expressroute/).
- **Google Cloud Privileged Access Manager.** Multi-level and multi-party approvals and scope customization (all preview) [no longer require](https://docs.cloud.google.com/release-notes#December_08_2026) the Security Command Center Premium or Enterprise tier. Compare: [Identity Center vs Privileged Access Manager](/compare/aws-iam-identity-center-vs-gcp-privileged-access-manager/).
- **HTTP/2 cookie limit on Google Cloud load balancers.** Regional external and internal, and cross-region internal, Application Load Balancers, plus Secure Web Proxy, [now reject HTTP/2 requests](https://docs.cloud.google.com/load-balancing/docs/release-notes#December_08_2026) whose combined cookie headers exceed 180 KiB. Global external and classic Application Load Balancers aren't affected. Check apps with large SSO or token cookies.
- **Azure Taiwan North.** Microsoft [opened the Taiwan North region](https://azure.microsoft.com/updates?id=582662).
- **HorizonDB in Terraform.** The `azurerm` provider [now supports Azure HorizonDB](https://azure.microsoft.com/updates?id=578291) (GA), which matters if you're moving Aurora PostgreSQL workloads to HorizonDB and manage them with Terraform. Compare: [Aurora PostgreSQL vs Azure HorizonDB](/compare/aws-aurora-postgresql-vs-azure-horizondb/). Background in our [HorizonDB GA write-up](/blog/this-week-in-cloud-equivalents-nov-16-nov-22/).
- **Azure Migrate is now Azure Catalyst.** This rename happened in [November](https://learn.microsoft.com/en-us/azure/migrate/whats-new?view=migrate) and existing projects keep working. Microsoft's Dec 9 [storage roundup](https://azure.microsoft.com/en-us/blog/azure-storage-innovations-built-to-evolve-for-ai-cloud-native-and-mission-critical-applications/) already uses the new name. Expect to see both names in docs and study material for a while.

## Certifications

The deadline to know about is Dec 31, 2026, the [last day to take ANS-C01](https://aws.amazon.com/certification/certified-advanced-networking-specialty/), AWS Certified Advanced Networking – Specialty. If you already hold it, it's valid for its usual three-year term; once the exam retires, nobody new can earn it. If you're studying for AZ-305, you'll see the migration service called both Azure Migrate and Azure Catalyst. For Azure exams that build on AWS experience, see our [exam guides for AWS engineers](/exams/).
