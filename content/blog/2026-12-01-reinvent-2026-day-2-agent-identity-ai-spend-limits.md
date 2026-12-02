---
title: "re:Invent 2026 day 2: agents get their own IAM identities, and Bedrock gets a spending brake"
date: 2026-12-01
description: "re:Invent day 2: IAM adds SPIFFE identities for agents and workloads, AWS can now stop Bedrock spend at a budget, and AWS Assurance is GA for audit evidence."
tags: [reinvent, daily, aws, azure, gcp, security, ai]
compares: [workload-identity, pod-identity, agent-identity-governance, private-ca, spend-caps, audit-evidence]
sources:
  - title: "AWS Identity and Access Management (IAM) announces support for agent and workload identity (preview) (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/
  - title: "Amazon EKS announces support for agent and workload identity (Preview) (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/
  - title: "Service-affiliated operating mode is now generally available for AWS Private CA (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/private-ca-service-affiliated-mode/
  - title: "AWS announces preview of AWS Credential Daemon for on-host credentials management (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-credential-daemon/
  - title: "Managed workload identities overview (Google Cloud IAM documentation)"
    url: https://docs.cloud.google.com/iam/docs/managed-workload-identity
  - title: "What are agent identities (Microsoft Entra Agent ID, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/what-is-agent-id
  - title: "Agent identities in Microsoft Entra Agent ID (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/agent-identities
  - title: "What are workload identities? (Microsoft Entra Workload ID, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-overview
  - title: "Use Microsoft Entra Workload ID with Azure Kubernetes Service (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview
  - title: "AWS announces AI cost governance in AWS Billing and Cost Management (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/
  - title: "Amazon Bedrock Gateway and smart routing are now available in gated preview (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/
  - title: "Manage spend cap budgets (Cloud Billing documentation)"
    url: https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps
  - title: "Tutorial: Create and manage budgets (Microsoft Cost Management, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets
  - title: "AI gateway in Azure API Management (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/api-management/genai-gateway-capabilities
  - title: "Limit large language model API token usage (Azure API Management, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/api-management/llm-token-limit-policy
  - title: "What is model router? (Microsoft Foundry, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router
  - title: "Announcing AWS Assurance, an AI-powered compliance service for continuous monitoring and audit readiness (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/
  - title: "Announcing the general availability of AWS Assurance (AWS Security Blog, Dec 1, 2026)"
    url: https://aws.amazon.com/blogs/security/announcing-the-general-availability-of-aws-assurance/
  - title: "AWS Audit Manager availability change (AWS Audit Manager User Guide)"
    url: https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html
  - title: "Microsoft Purview Compliance Manager (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/purview/compliance-manager
  - title: "Regulatory compliance dashboard in Microsoft Defender for Cloud (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/defender-for-cloud/regulatory-compliance-dashboard
  - title: "Compliance Manager overview (Security Command Center documentation)"
    url: https://docs.cloud.google.com/security-command-center/docs/compliance-manager-overview
  - title: "Amazon Athena powered by DuckDB, now available in preview (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb
  - title: "Amazon Redshift Serverless now lets you run SQL within seconds with no setup (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-serverless-express-configuration/
  - title: "Amazon Redshift extension for DuckDB brings warehouse scale to local SQL (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-redshift-duckdb-extension/
  - title: "Introducing memory-optimized Amazon EC2 X9g and X9gd instances (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/memory-optimized-ec2-x9g-x9gd-instances/
  - title: "Introducing storage-optimized Amazon EC2 I9g and I9ge instances (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-i9g-and-i9ge-instances/
  - title: "Amazon EC2 C9gn instances powered by AWS Graviton5 now in preview (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-c9gn-instances-preview/
  - title: "Amazon EC2 P7-VeraRubin UltraServers and P7-Rubin instances are now generally available (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/
  - title: "Amazon Ergo open weight foundation model is now available on Amazon Bedrock (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/
  - title: "AWS Greenlight (Preview) (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview
  - title: "2026 AWS re:Invent News Briefing (Amazon)"
    url: https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates
---

Tuesday, the second day of re:Invent, was mostly about agents. Underneath the agent framing, three launches change how AWS compares with Azure and Google Cloud: IAM can now give every workload its own verifiable identity, AWS can now stop Amazon Bedrock spend when a budget is hit, and a new compliance-evidence service arrives months after Audit Manager closed to new customers. This post covers Tuesday, Dec 1 only. Billing models are described, not priced.

## IAM agent and workload identity: one identity per workload, SPIFFE-compliant

On AWS, a workload gets its permissions by using an IAM role. The new [IAM agent and workload identity](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/) (preview) keeps roles for permissions but gives each agent or workload its own identity on top:

- The role defines what the caller can do. The identity records which agent or workload made each request, and you can reference it in IAM policies and audit it in CloudTrail.
- Identities are SPIFFE-compliant and use names you choose. AWS issues one only after the service running the workload proves what it is.
- Credentials are short-lived JSON Web Tokens and X.509 certificates that renew automatically and work with AWS, your own APIs and third-party services.
- At launch it works with Amazon EKS, Bedrock AgentCore Runtime and AgentCore Gateway, in all commercial Regions.

On EKS, [Pod Identity now hands each pod that verifiable identity](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/) in addition to its role. The identity stays with the workload whichever role it uses, and AWS says workloads can use it for mutual authentication with other workloads. It's at no additional charge in all commercial Regions except Middle East (Bahrain) and Middle East (UAE). You can issue the X.509 credentials from a CA you own. [AWS Private CA's new service-affiliated mode](https://aws.amazon.com/about-aws/whats-new/2026/12/private-ca-service-affiliated-mode/) (GA) creates a CA that only one AWS service can issue from. A CA affiliated with IAM for agents can't issue code-signing or document-signing certificates, and it can't be deleted while it's in use.

How this lines up:

| | AWS (preview) | Google Cloud | Azure |
|---|---|---|---|
| Per-workload identity | Agent and workload identity on top of an IAM role | [Managed workload identities](https://docs.cloud.google.com/iam/docs/managed-workload-identity) for GKE (preview) and Compute Engine, plus agent identities | Workload identities are [applications, service principals and managed identities](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-overview). Agents get [Entra agent identities](https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/what-is-agent-id) |
| Standard | SPIFFE | SPIFFE IDs | Entra tokens. The Agent ID and AKS Workload ID docs don't describe SPIFFE IDs |
| Credentials | Short-lived JWTs and X.509 certificates | X.509 credentials and trust anchors issued from Certificate Authority Service, for mTLS | Entra access tokens. On AKS, [Workload ID](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview) exchanges a Kubernetes token through OIDC federation |

Google is the closest match. Its managed workload identities also use SPIFFE and X.509 certificates for workload-to-workload mTLS, from a CA service, with attestation before a credential is issued. Azure's model is different. An [agent identity](https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/agent-identities) is a special service principal in Entra ID that requests tokens to access services. Microsoft's Agent ID and Workload ID docs don't describe workload certificates or SPIFFE IDs.

What this means: if you run a service mesh or zero-trust design that uses SPIFFE across clouds, AWS and Google Cloud now both issue SPIFFE identities natively, while the Azure identity docs above don't describe a native SPIFFE issuer. If what you care about is agents calling APIs under their own identity, all three clouds now have an answer. For SCS-C03, note that this is preview, and that exams trail launches. Compare: [IAM roles vs Azure managed identities](/compare/aws-iam-roles-vs-azure-managed-identities/), [IAM roles vs Google service accounts](/compare/aws-iam-roles-vs-gcp-service-accounts/), [EKS Pod Identity vs AKS Workload ID](/compare/aws-eks-pod-identity-vs-azure-workload-identity/), [EKS Pod Identity vs GKE Workload Identity](/compare/aws-eks-pod-identity-vs-gcp-gke-workload-identity/), [AgentCore Identity vs Entra Agent ID](/compare/aws-agentcore-identity-vs-azure-entra-agent-id/) and [Private CA vs Certificate Authority Service](/compare/aws-private-ca-vs-gcp-certificate-authority-service/).

Related, for developer machines: [AWS Credential Daemon](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-credential-daemon/) (`credsd`, preview) is an open-source local credential manager for macOS and Linux. It seals AWS credentials and third-party secrets under a hardware-backed key in the machine's keystore instead of plaintext files, and hands out short-lived, scoped-down credentials to the CLI, local tools and agents, with a local audit log.

## AWS can now stop AI spend at a budget, for Bedrock

In the [Oct 26 – Nov 1 post](/blog/this-week-in-cloud-equivalents-oct-26-nov-1/) we compared Google Cloud's new spend caps with AWS and Azure, and AWS had no built-in hard stop. That changed in part on Tuesday. [AI cost governance in AWS Billing and Cost Management](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/) adds:

- An AI Cost Dashboard that shows spend on Amazon Bedrock, AWS Quick and Kiro within minutes of usage, by account, Region, service, model and IAM principal, and by IAM Identity Center user and group.
- Daily, weekly or monthly AI budgets for the whole organization or selected accounts, plus user and group budgets in preview, with alerts at thresholds you choose.
- Budgets that can **stop new spend**, but at launch only for Bedrock and only at the account level.

It's at no additional cost in commercial Regions, but not in GovCloud (US) or the China Regions.

Separately, [Amazon Bedrock Gateway and smart routing](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/) are in gated preview, for select customers. The gateway sits in front of Bedrock and supported external model providers. It signs users in through your identity provider (Okta, Microsoft Entra ID or IAM), controls which models each user and group can use, enforces daily, weekly or monthly **dollar** limits, and logs each request to your S3 bucket with the caller, model and cost. Smart routing sends simple tasks to cheaper models and complex ones to frontier models, and you can run a router in shadow mode first to see its choices before switching.

How the spend controls compare for AI services:

| | AWS | Google Cloud | Azure |
|---|---|---|---|
| Built-in hard stop at a budget | Bedrock only, per account (new) | [Spend caps](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps) for Gemini API, Agent Platform (formerly Vertex AI), Cloud Run and Cloud Run functions, one project and one service per cap, monthly | [Budgets notify only](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets); resources aren't affected and usage isn't stopped |
| Per-user or per-app limits at a gateway | Bedrock Gateway: dollar limits per user and group (gated preview) | Not covered by spend caps, which are per project and service | [API Management AI gateway](https://learn.microsoft.com/en-us/azure/api-management/genai-gateway-capabilities): [token rate limits and quotas](https://learn.microsoft.com/en-us/azure/api-management/llm-token-limit-policy) per key |
| Automatic model routing | Smart routing (gated preview) | Not covered in this post | [Foundry model router](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router) |

Azure's gateway counts tokens, while Bedrock Gateway's limits are in dollars. Microsoft also made Azure AI Gateway a standalone GA service in November, as covered in our [Nov 16 – Nov 22 post](/blog/this-week-in-cloud-equivalents-nov-16-nov-22/).

What this means: "set an AI budget that actually stops usage" now works on AWS for Bedrock and on Google Cloud for its AI services, while Azure still needs your own automation or gateway quotas. The scopes differ, though: an AWS account versus a Google project and service. If you're picking a platform for teams experimenting with models, check which control matches how you split teams. For CLF-C02 and AZ-104, the budget basics haven't changed. See [AWS Budgets vs Azure budgets](/compare/aws-budgets-vs-azure-cost-management-budgets/) and [AWS Budgets vs Google spend caps](/compare/aws-budgets-vs-gcp-spend-cap-budgets/).

## AWS Assurance is GA: compliance evidence after Audit Manager

Since April 30, 2026, [Audit Manager](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html) can't be set up in new accounts and is in maintenance mode. AWS pointed customers to Config conformance packs, which its own page says don't cover every Audit Manager framework, SOC 2 among them. On Tuesday, AWS made [AWS Assurance](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/) generally available:

- It continuously discovers resources, collects evidence and maps it to more than 15 frameworks, including SOC 2, PCI DSS, NIST 800-53 and FedRAMP, across more than 4,000 controls. You can add custom frameworks.
- It handles non-technical controls too. You upload documents such as policies and training records once, and Assurance links them to every control they satisfy.
- Each finding is priority-ranked with remediation steps naming the resource, account and Region. There's an MCP server for querying results from assistants and other tools.
- The [AWS Security Blog](https://aws.amazon.com/blogs/security/announcing-the-general-availability-of-aws-assurance/) says evidence comes from CloudTrail, Config, IAM and Organizations, and that you can keep it in an AWS-managed immutable store or your own S3 bucket. It also scans agents built on AgentCore.
- It works with AWS Organizations and is in five Regions at launch: US East (N. Virginia), US West (Oregon), Asia Pacific (Sydney), Asia Pacific (Tokyo) and Europe (Ireland). There's a 60-day free trial.

AWS's announcement doesn't describe Assurance as Audit Manager's replacement, so if you're on Audit Manager today, read both pages before planning a move. On the other clouds, the closest options are [Microsoft Purview Compliance Manager](https://learn.microsoft.com/en-us/purview/compliance-manager) with the [regulatory compliance dashboard in Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/regulatory-compliance-dashboard), and [Compliance Manager in Security Command Center](https://docs.cloud.google.com/security-command-center/docs/compliance-manager-overview) on Google Cloud. What AWS emphasizes is linking uploaded documents to controls across frameworks, and AI-ranked remediation. For SCS-C03 and [SC-500](/exams/sc-500-for-aws-engineers/), keep checking resource configuration against rules (Config conformance packs, Defender for Cloud) separate from collecting audit evidence (Assurance, Purview Compliance Manager). Compare: [Audit Manager vs Purview Compliance Manager](/compare/aws-audit-manager-vs-azure-compliance-manager/) and [Audit Manager vs Google Compliance Manager](/compare/aws-audit-manager-vs-gcp-compliance-manager/).

## Also announced on Tuesday

These are AWS launches we aren't mapping to Azure or Google Cloud equivalents in this post:

- **Analytics on DuckDB.** [Athena powered by DuckDB](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb) is in preview in five Regions, with Iceberg v3 support, Apache Arrow streaming and an open-source DuckDB extension for running local SQL on Athena. [Redshift Serverless express configuration](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-serverless-express-configuration/) runs SQL through a service-managed endpoint with no compute or networking setup. You pay only while queries run, with the same pricing as Redshift Serverless. A [Redshift extension for DuckDB](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-redshift-duckdb-extension/) lets a local DuckDB session run Redshift queries.
- **Graviton5 instances.** [X9g and X9gd](https://aws.amazon.com/about-aws/whats-new/2026/12/memory-optimized-ec2-x9g-x9gd-instances/) (memory-optimized) and [I9g and I9ge](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-i9g-and-i9ge-instances/) (storage-optimized) are GA. [C9gn](https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-c9gn-instances-preview/) (network-optimized, the first with Nitro v7) is in preview, along with high-frequency X9gdz and M6 and M5 Pro Mac instances.
- **NVIDIA Vera Rubin.** [P7-VeraRubin UltraServers and P7-Rubin instances](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/) are GA.
- **Models and agent tooling.** [Amazon Ergo](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/), an open-weight model for software engineering and agent workflows, is on Bedrock. [AWS Greenlight](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview) (preview) uses automated reasoning to draft and enforce rules for what an agent may do. Amazon's [news briefing](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) lists the rest of the keynote launches.

## Certifications

No new AWS, Microsoft or Google Cloud exam announcements appeared in the official certification feeds on Tuesday. Everything above is new, and much of it is in preview, so treat it as reading beyond the current exam guides.
