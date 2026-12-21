---
title: "This week in cloud equivalents: Dec 14 – Dec 20, 2026"
date: 2026-12-21
description: "AWS IAM Identity Center adds multiple IdPs, IAM CODA answers Azure Lighthouse, Security Hub adds a free core tier, and Aurora DSQL gets three-active peering."
tags: [weekly, aws, azure, gcp, certification]
compares: [workforce-sso, security-posture, distributed-sql, managed-postgresql, cloud-native-postgresql, private-endpoints]
sources:
  - title: "AWS IAM Identity Center now supports multiple external identity providers (AWS What's New, Dec 16, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-center-multiple-idps/
  - title: "Add federation with SAML/WS-Fed identity providers (Microsoft Entra External ID, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/entra/external-id/direct-federation
  - title: "Workforce Identity Federation (Google Cloud IAM documentation)"
    url: https://docs.cloud.google.com/iam/docs/workforce-identity-federation
  - title: "AWS Identity and Access Management launches Cross Organization Delegation and Access (AWS What's New, Dec 16, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-crossorgdelegationaccess/
  - title: "Manage time-bound access to customer accounts with AWS IAM Cross Organization Delegation and Access (AWS Security Blog, Dec 17, 2026)"
    url: https://aws.amazon.com/blogs/security/manage-time-bound-access-to-customer-accounts-with-aws-iam-cross-organization-delegation-and-access/
  - title: "What is Azure Lighthouse? (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/lighthouse/overview
  - title: "IAM overview (Google Cloud documentation)"
    url: https://docs.cloud.google.com/iam/docs/overview
  - title: "Overview of IAM Conditions (Google Cloud documentation)"
    url: https://docs.cloud.google.com/iam/docs/conditions-overview
  - title: "Cloud Audit Logs overview (Google Cloud documentation)"
    url: https://docs.cloud.google.com/logging/docs/audit
  - title: "AWS Security Hub now includes core capabilities at no additional charge (AWS What's New, Dec 16, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/security-hub-core-capabilities-no-cost/
  - title: "AWS Security Hub Pricing (AWS)"
    url: https://aws.amazon.com/security-hub/pricing/
  - title: "What is Cloud Security Posture Management (CSPM) (Microsoft Defender for Cloud, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management
  - title: "Security Command Center service tiers (Google Cloud documentation)"
    url: https://cloud.google.com/security-command-center/docs/service-tiers
  - title: "Amazon Aurora DSQL now supports three-active multi-Region cluster peering (AWS What's New, Dec 18, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-three-active-multi-region-cluster-peering/
  - title: "Amazon Aurora DSQL now supports PostgreSQL triggers (AWS What's New, Dec 18, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-triggers/
  - title: "Amazon Aurora DSQL now supports savepoints (AWS What's New, Dec 16, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/
  - title: "Regional, dual-region, and multi-region configurations (Spanner documentation)"
    url: https://docs.cloud.google.com/spanner/docs/instance-configurations
  - title: "Consistency levels in Azure Cosmos DB (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels
  - title: "Generally Available: Service Tags for Inbound Access Rules in network security perimeter (Azure Updates, Dec 17, 2026)"
    url: https://azure.microsoft.com/updates?id=583641
  - title: "What is a network security perimeter? (Azure Private Link, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/private-link/network-security-perimeter-concepts
  - title: "Configure service tags in network security perimeter (Azure Private Link, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/private-link/configure-network-security-perimeter-service-tag
  - title: "Generally Available: Azure Database for PostgreSQL storage autogrow for Premium SSD v2 (Azure Updates, Dec 14, 2026)"
    url: https://azure.microsoft.com/updates?id=580100
  - title: "Google Cloud release notes, Dec 16, 2026 (AlloyDB PostgreSQL 19 preview and Spanner default transaction isolation)"
    url: https://docs.cloud.google.com/release-notes#December_16_2026
  - title: "Google Cloud release notes, Dec 17, 2026 (Knowledge Catalog data lineage remote MCP server)"
    url: https://docs.cloud.google.com/release-notes#December_17_2026
  - title: "Microsoft Credentials Roundup: December 2026 (Microsoft Community Hub, Dec 17, 2026)"
    url: https://techcommunity.microsoft.com/t5/the-skills-hub-blog/microsoft-credentials-roundup-december-2026/ba-p/4564535
---

Heading into the holiday slowdown, AWS shipped several changes that close long-standing architectural gaps with Azure and Google Cloud. IAM Identity Center can now connect up to three external identity providers. AWS IAM launched Cross Organization Delegation and Access (CODA), giving AWS a built-in counterpart to Azure Lighthouse. Security Hub introduced a no-extra-charge entry tier, though its free core aggregates findings rather than running posture checks itself. And Aurora DSQL followed up [last week's point-in-time recovery launch](/blog/this-week-in-cloud-equivalents-dec-7-dec-13/) with three-active multi-Region cluster peering, PostgreSQL triggers, and savepoints. Smaller Azure and Google Cloud updates and Microsoft's December certification changes are at the end.

## AWS IAM Identity Center now supports up to three external identity providers

On Dec 16, AWS removed a long-standing enterprise constraint in [IAM Identity Center](https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-center-multiple-idps/): a single instance can now connect up to three external SAML 2.0 identity providers (such as Okta, Microsoft Entra ID, or Ping Identity), with each IdP provisioning its own users and groups.

Previously, an IAM Identity Center instance accepted only one external IdP. After an acquisition, or when onboarding external partners or separate business units, teams had to consolidate directories, place a third-party IdP broker in front of AWS, or run separate IAM Identity Center instances. Multi-IdP support carries no extra fee on instances backed by an external IdP with SCIM provisioning, and is available across the 17 enabled-by-default commercial AWS Regions.

| | AWS IAM Identity Center | Microsoft Entra ID | Google Cloud Workforce Identity Federation |
|---|---|---|---|
| Multiple external IdPs | Up to 3 SAML 2.0 IdPs per instance (with SCIM provisioning) | [Direct federation](https://learn.microsoft.com/en-us/entra/external-id/direct-federation) with external organizations using SAML 2.0 or WS-Fed IdPs | Multiple [workforce identity pools and providers](https://docs.cloud.google.com/iam/docs/workforce-identity-federation) supporting OIDC and SAML 2.0 |
| Provisioning / access model | Each connected IdP syncs its own users and groups through SCIM | External users authenticate at their home IdP via invitation redemption or self-service sign-up without creating Entra credentials | Attribute-based access mapped from IdP claims or assertions; no directory sync required |
| Limits / constraints to watch | Three-IdP ceiling per instance; 17 enabled-by-default commercial Regions | Each SAML IdP requires a valid RFC 3986 URI issuer | Token exchange quota (default 1,000 requests/minute) is shared across all pools and providers in the organization |

What this means: if you are moving from Azure or Google Cloud to AWS and maintain two or three corporate directories—common after M&A—you no longer need an extra IdP broker just to federate into AWS accounts. If you need OIDC workforce federation, Google Cloud Workforce Identity Federation remains the more flexible option; if you have more than three SAML IdPs, both Google Cloud Workforce Identity Federation and Entra ID direct federation avoid that ceiling. For exam prep (SAA-C03, SCS-C03, SC-300), remember that "one external IdP per IAM Identity Center instance" is no longer a hard rule. Compare: [AWS IAM Identity Center vs Microsoft Entra ID](/compare/aws-iam-identity-center-vs-azure-entra-id/) and [AWS IAM Identity Center vs Google Cloud Identity](/compare/aws-iam-identity-center-vs-gcp-cloud-identity/).

## AWS IAM CODA gives AWS a built-in answer to Azure Lighthouse

Also on Dec 16, AWS launched [IAM Cross Organization Delegation and Access (CODA)](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-crossorgdelegationaccess/), detailed further on the [AWS Security Blog](https://aws.amazon.com/blogs/security/manage-time-bound-access-to-customer-accounts-with-aws-iam-cross-organization-delegation-and-access/). CODA lets AWS Partners, managed service providers (MSPs), and central IT teams request time-bound access to an external account, organizational unit, or entire organization without hand-provisioning cross-account IAM roles.

The customer reviews every requested permission and the expiration date on one screen; CODA then deploys the IAM roles, issues short-lived credentials tied to each individual engineer or agent, and logs the provider, delegation, and person or agent in the customer's AWS CloudTrail. Customers can cut off delegated access from their own console whenever they choose, and do not need to be an AWS Partner to accept a request (the Security Blog lists AWS Partner enrollment as a prerequisite for a requesting service provider account). CODA is opt-in through AWS Support and carries no extra charge with Business Support+, Enterprise Support, Unified Operations, or Partner-Led Support in commercial Regions (excluding opt-in Regions).

| | AWS IAM CODA | Azure Lighthouse | Google Cloud |
|---|---|---|---|
| Dedicated cross-org delegation plane | Yes (Managed delegation in IAM) | Yes ([Azure delegated resource management](https://learn.microsoft.com/en-us/azure/lighthouse/overview)) | No dedicated MSP delegation plane; cross-org access uses standard [Google Cloud IAM](https://docs.cloud.google.com/iam/docs/overview) grants to external principals or groups |
| Scope | Account, OU, or whole AWS Organization | Subscriptions or resource groups | Organization, folder, or project via IAM policies |
| Time bounds and revocation | Expiration date approved upfront; customer can revoke access anytime | Customer controls delegated scopes and roles and can remove access anytime | Expiring grants via [IAM Conditions](https://docs.cloud.google.com/iam/docs/conditions-overview) or manual policy removal |
| Audit trail | Customer's AWS CloudTrail logs provider, delegation, and engineer/agent | Customer tenant's Azure Activity Log records who made each change | Customer's [Cloud Audit Logs](https://docs.cloud.google.com/logging/docs/audit) |
| Commercial gate | Opt-in; requires Business Support+, Enterprise Support, Unified Operations, or Partner-Led Support | Works across EA, CSP, and pay-as-you-go licensing models | Standard IAM; no support-tier requirement |

What this means: Azure engineers who rely on Azure Lighthouse for MSP or multi-tenant operations now have a real AWS counterpart instead of maintaining custom CloudFormation StackSets for cross-account IAM roles. The main catch is eligibility: Azure Lighthouse works on standard pay-as-you-go subscriptions, while CODA requires a qualifying AWS support plan and an opt-in request through AWS Support.

## AWS Security Hub adds a free core tier

On Dec 16, AWS changed how Security Hub is packaged: [core Security Hub capabilities are now included at no additional charge](https://aws.amazon.com/about-aws/whats-new/2026/12/security-hub-core-capabilities-no-cost/) in all commercial AWS Regions where Security Hub is available (outside commercial Regions, the [Security Hub pricing page](https://aws.amazon.com/security-hub/pricing/) notes that core capabilities remain available only through the Essentials plan).

You no longer need the paid Security Hub Essentials plan to turn on Security Hub. The free core tier includes the unified console and summary dashboard, cross-account and cross-Region findings aggregation in OCSF format from enabled AWS security services (such as GuardDuty, Inspector, Security Hub CSPM, and Macie), automation rules, Jira Cloud and ServiceNow ticketing, EventBridge integration, and AWS Organizations management. You still pay for the underlying AWS security services that generate the findings.

The paid **Essentials** plan (billed on a resource-based pay-as-you-go model, with a 30-day free trial) adds automated correlation into exposure findings that map potential attack paths, remediation plans, asset and AI catalogs, SBOM generation, network reachability scans, unused-access detection, and multi-cloud connectors for Microsoft Azure and Google Cloud.

| | AWS Security Hub | Microsoft Defender for Cloud | Google Cloud Security Command Center |
|---|---|---|---|
| Free tier | Core tier: findings aggregation (OCSF), dashboard, automation rules, Jira/ServiceNow ticketing (underlying services still billed) | [Foundational CSPM](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management): Microsoft Cloud Security Benchmark recommendations and secure score (includes AWS and GCP connectors) | [Standard tier](https://cloud.google.com/security-command-center/docs/service-tiers): basic security and compliance posture management for Google Cloud only |
| Paid posture / attack-path tier | Essentials plan (resource-based pay-as-you-go): attack-path exposure findings, asset/AI inventory, SBOM, unused access, Azure & GCP coverage | Defender CSPM (paid plan): attack path analysis, risk prioritization, AI security posture across Azure, AWS, and GCP | Premium tier (pay-as-you-go or subscription): advanced CSPM, attack paths, threat detection, compliance monitoring (Google Cloud only) |
| Multi-cloud note | Multi-cloud (Azure/GCP) requires Essentials | Foundational CSPM and Defender CSPM both cover Azure, AWS, and GCP | Multi-cloud Enterprise tier is deprecated and shuts down May 21, 2027 (auto-migrating to Premium) |

What this means: all three clouds now offer a no-extra-charge entry point for centralized security visibility, while gating attack-path correlation and AI inventory behind a paid tier. Note the difference in what "free" includes: AWS's free core tier is a findings aggregator and workflow hub (you still pay for Security Hub CSPM checks or GuardDuty to generate findings), whereas Defender for Cloud's free Foundational CSPM runs benchmark posture checks itself—even across AWS and GCP. Compare: [AWS Security Hub CSPM vs Microsoft Defender CSPM](/compare/aws-security-hub-cspm-vs-azure-defender-cspm/) and [AWS Security Hub CSPM vs Google Cloud Security Command Center](/compare/aws-security-hub-cspm-vs-gcp-security-command-center/).

## Amazon Aurora DSQL adds three-active multi-Region peering, triggers, and savepoints

Following [last week's point-in-time recovery release](/blog/this-week-in-cloud-equivalents-dec-7-dec-13/), Amazon Aurora DSQL shipped three features in three days that narrow both its multi-Region topology gap and its PostgreSQL compatibility gap:

- **Three-active multi-Region cluster peering (Dec 18):** Previously, a multi-Region Aurora DSQL cluster used two active peer Regions plus a witness Region that stored encrypted transaction logs with no endpoint and no data access. Now [all three peered Regions can operate actively](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-three-active-multi-region-cluster-peering/), giving each Region a local endpoint and full replica that serves strongly consistent reads and writes against one database. You select the topology at cluster creation.
- **PostgreSQL triggers (Dec 18):** [Aurora DSQL now supports PL/pgSQL triggers](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-triggers/)—BEFORE or AFTER, per row or per statement, INSTEAD OF on views, WHEN conditions, UPDATE OF column lists, transition tables, and deferrable constraint triggers—at no additional cost.
- **Savepoints (Dec 16):** [Aurora DSQL added `SAVEPOINT`, `RELEASE SAVEPOINT`, and `ROLLBACK TO SAVEPOINT`](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/) at no additional cost, letting applications recover from statement errors without aborting the entire transaction.

| | Amazon Aurora DSQL | Google Cloud Spanner | Azure Cosmos DB (NoSQL) |
|---|---|---|---|
| Multi-Region active topology | 2 active + 1 witness, or new 3-active peered Regions (each with its own read/write endpoint) | [Regional, dual-region, or multi-region](https://docs.cloud.google.com/spanner/docs/instance-configurations) configurations (dual- and multi-region require Enterprise Plus edition) | Multi-region writes available across Azure regions |
| Strong consistency with multi-Region writes | Yes, across all three active Regions | Yes, globally strongly consistent | No: [Microsoft's consistency matrix](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels) limits Strong consistency to single-write-region accounts; multi-region writes use Bounded Staleness or weaker |
| Data model | Serverless distributed SQL (PostgreSQL-compatible) | Provisioned/autoscaled distributed SQL (GoogleSQL and PostgreSQL interface) | Distributed NoSQL |

What this means: if you previously ruled out Aurora DSQL because a witness Region couldn't serve local traffic—or because your PostgreSQL app relied on triggers or savepoints—both constraints just eased. Compared with Google Cloud Spanner, Aurora DSQL remains serverless (billed per DPU) while Spanner requires Enterprise Plus for dual- and multi-region configurations. Meanwhile, on the Google Cloud side, Spanner also added database-wide default transaction isolation levels and read lock modes on Dec 16. Compare: [Amazon Aurora DSQL vs Google Cloud Spanner](/compare/aws-aurora-dsql-vs-gcp-spanner/) and [Amazon Aurora DSQL vs Azure](/compare/aws-aurora-dsql-vs-azure/).

## Also worth noting

- **Azure Network Security Perimeter adds Service Tags for inbound rules (Dec 17):** Now [generally available](https://azure.microsoft.com/updates?id=583641) for third-party resources, letting teams reference Azure Service Tags in [network security perimeter](https://learn.microsoft.com/en-us/azure/private-link/network-security-perimeter-concepts) inbound access rules instead of maintaining dynamic IP allowlists around supported PaaS resources such as Key Vault and Event Hubs (note that [Microsoft's configuration guide](https://learn.microsoft.com/en-us/azure/private-link/configure-network-security-perimeter-service-tag) specifies that Azure Storage does not currently support service tags as inbound access rules). Compare: [AWS PrivateLink vs Azure Private Link](/compare/aws-privatelink-vs-azure-private-link/) and [AWS PrivateLink vs Google Cloud Private Service Connect](/compare/aws-privatelink-vs-gcp-private-service-connect/).
- **Azure Database for PostgreSQL storage autogrow for Premium SSD v2 (Dec 14):** Now [generally available](https://azure.microsoft.com/updates?id=580100). Standard Premium SSD doubles allocated disk size on each automatic expansion, whereas Premium SSD v2 lets you pick a smaller custom percentage increment to limit overprovisioning. Compare: [Amazon RDS for PostgreSQL vs Azure Database for PostgreSQL](/compare/aws-rds-postgresql-vs-azure-database-for-postgresql/).
- **Google Cloud AlloyDB PostgreSQL 19 preview & Knowledge Catalog MCP server (Dec 16–17):** [AlloyDB for PostgreSQL added PostgreSQL 19 compatibility in Preview](https://docs.cloud.google.com/release-notes#December_16_2026) via `gcloud beta alloydb` and the `v1beta` API (compare [Amazon Aurora PostgreSQL vs Google Cloud AlloyDB](/compare/aws-aurora-postgresql-vs-gcp-alloydb/)). On Dec 17, Google Cloud's [Knowledge Catalog (formerly Dataplex Universal Catalog) launched a remote MCP server for data lineage](https://docs.cloud.google.com/release-notes#December_17_2026).

## Certification updates

In the [Microsoft Credentials Roundup for December 2026](https://techcommunity.microsoft.com/t5/the-skills-hub-blog/microsoft-credentials-roundup-december-2026/ba-p/4564535) (Dec 17), Microsoft announced three updates relevant to engineers tracking credentials across clouds:

- **GitHub Certifications aligning with Microsoft renewals:** GitHub role-based credentials will shift from a two-year cycle to annual validity, swapping full exam retakes for Microsoft Learn's shorter online renewal check. GitHub Foundations joins Microsoft's non-expiring fundamentals tier, and anyone who earned a GitHub credential through PSI gets an extra six months added to their expiration date so the shorter cycle doesn't cut their existing term short.
- **Practice assessments moving to AI Skills Navigator:** Microsoft relocated practice assessments onto the same platform that delivers its live exams, bringing interactive formats like drag-and-drop and a review screen into untimed practice sessions.
- **Redesigned exam case studies:** Microsoft also refreshed the interface for scenario-based case study questions to make navigating background material and linked questions easier during exams.
