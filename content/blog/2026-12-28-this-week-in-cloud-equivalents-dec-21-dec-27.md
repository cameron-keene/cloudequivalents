---
title: "This week in cloud equivalents: Dec 21 – Dec 27, 2026"
date: 2026-12-28
description: "AWS adds team approval for the management account email and self-service account reopening, GKE changes control plane defaults, SQS allows 100 attributes."
tags: [weekly, aws, azure, gcp]
compares: [multi-account-organization, managed-kubernetes, message-queues, instance-firewall, privileged-access]
sources:
  - title: "AWS Organizations now protects primary email with multi-party approval (AWS What's New, Dec 22, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/multi-party-approval-primary-email/
  - title: "Protect the root user email address of the management account with Multi-party approval (AWS Account Management Reference Guide)"
    url: https://docs.aws.amazon.com/accounts/latest/reference/root-user-email-mpa.html
  - title: "What is Multi-party approval? (AWS Multi-party approval User Guide)"
    url: https://docs.aws.amazon.com/mpa/latest/userguide/what-is.html
  - title: "Privileged Access Manager overview (Google Cloud IAM documentation)"
    url: https://docs.cloud.google.com/iam/docs/pam-overview
  - title: "What is Microsoft Entra Privileged Identity Management? (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/
  - title: "AWS Account Management now supports self-service account reopening (AWS What's New, Dec 23, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-account-management-self-service-reopening/
  - title: "Reopen an AWS account (AWS Account Management Reference Guide)"
    url: https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-reopening.html
  - title: "Close an AWS account (AWS Account Management Reference Guide)"
    url: https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-closing.html
  - title: "Cancel and delete your Azure subscription (Microsoft Cost Management, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/cancel-azure-subscription
  - title: "Reactivate a disabled Azure subscription (Microsoft Cost Management, Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/subscription-disabled
  - title: "Delete and restore projects (Google Cloud Resource Manager documentation)"
    url: https://docs.cloud.google.com/resource-manager/docs/delete-restore-projects
  - title: "GKE release notes, December 22, 2026 (DNS-based control plane endpoint default)"
    url: https://docs.cloud.google.com/kubernetes-engine/docs/release-notes#December_22_2026
  - title: "Customize your network isolation in GKE (Google Kubernetes Engine documentation)"
    url: https://docs.cloud.google.com/kubernetes-engine/docs/how-to/latest/network-isolation
  - title: "Cluster API server endpoint (Amazon EKS User Guide)"
    url: https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html
  - title: "Secure access to the API server using authorized IP address ranges in AKS (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/aks/api-server-authorized-ip-ranges
  - title: "Amazon SQS now supports up to 100 message attributes (AWS What's New, Dec 21, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-sqs-100-message-attributes/
  - title: "Message metadata for Amazon SQS (Amazon SQS Developer Guide)"
    url: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-message-metadata.html
  - title: "Service Bus quotas (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-quotas
  - title: "Pub/Sub quotas and limits (Google Cloud documentation)"
    url: https://cloud.google.com/pubsub/quotas
  - title: "Amazon SES now supports hybrid post-quantum TLS key exchange (AWS What's New, Dec 22, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-supports-post-quantum-tls/
  - title: "Google Cloud release notes, December 23, 2026 (Apigee hybrid v1.17.9 post-quantum key exchange)"
    url: https://docs.cloud.google.com/release-notes#December_23_2026
  - title: "Google Cloud release notes, December 22, 2026 (SAP on Google Cloud post-quantum cryptography support)"
    url: https://docs.cloud.google.com/release-notes#December_22_2026
  - title: "Amazon VPC now supports custom rule limits for individual security groups (AWS What's New, Dec 21, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/custom-rule-limits/
  - title: "Amazon VPC quotas (Amazon VPC User Guide)"
    url: https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html
  - title: "AWS Storage Gateway now supports LDAPS for Active Directory on S3 File Gateway (AWS What's New, Dec 21, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/storage-gateway-ldaps-s3-file-gateway/
  - title: "Generally Available: Vector data type support in mssql-python (Azure Updates, Dec 21, 2026)"
    url: https://azure.microsoft.com/updates?id=583697
  - title: "Generally Available: Vector data type support in tedious for Node.js (Azure Updates, Dec 21, 2026)"
    url: https://azure.microsoft.com/updates?id=583702
  - title: "Google Cloud release notes, December 23, 2026 (Cloud Data Fusion 6.11.2)"
    url: https://docs.cloud.google.com/release-notes#December_23_2026
---

It was a holiday week, and the official feeds were quiet. Azure Updates posted two items, both driver updates, and Google Cloud's release notes were mostly patches. AWS still shipped two account-governance changes worth knowing if you run more than one cloud: changes to the management account's primary email can now require approval from a team, and a closed account can be reopened without a support case. Google Cloud changed a default for new GKE clusters, turning off IP-based access to the control plane. And Amazon SQS raised its message attribute limit from 10 to 100, which lines it up with Pub/Sub. There were no certification announcements this week.

## AWS Organizations can require team approval to change the management account's primary email

On Dec 22, [AWS Organizations added Multi-party approval for changes to the primary email address of the management account](https://aws.amazon.com/about-aws/whats-new/2026/12/multi-party-approval-primary-email/). Before this, only the root user could change that address, so anyone holding the root credentials could change it alone. Now you can set up an approval team of IAM Identity Center users and require several approvals before the change takes effect. If the team doesn't approve within 24 hours, the address stays the same.

The [documentation](https://docs.aws.amazon.com/accounts/latest/reference/root-user-email-mpa.html) adds limits that matter when you plan this:

- **Only the management account.** Member accounts and standalone accounts aren't supported.
- **Turning it on takes the root user.** You must sign in as root to enable protection, and again if you re-enable it after turning it off. Turning protection off, or changing the approval team, needs approval from the current team.
- **It covers the email change, not root sign-in.** Multi-party approval doesn't protect the root user password or MFA. Starting an email change still sends the verification code without approval; the change itself completes only after the team approves.

The feature is available in all AWS commercial Regions at no additional cost.

| | AWS | Microsoft Entra ID / Azure | Google Cloud |
|---|---|---|---|
| Team approval for a sensitive operation | Multi-party approval, a capability of AWS Organizations, protects a predefined list of operations. The management account's primary email is one of them, alongside AWS Backup logically air-gapped vault recovery and AWS Payment Cryptography operations | Privileged Identity Management adds approval to role activation, not to changes of account contact details | Privileged Access Manager can require approval for temporary role grants, and supports multi-party approvals in preview |
| What gets approved | The protected operation itself, such as completing a primary email change | Activation of an eligible role | A grant of a role for a limited time |

What this means: if you came from Azure or Google Cloud, the approval features you know there (PIM and Privileged Access Manager) approve someone getting elevated access. AWS Multi-party approval instead holds a specific operation until a team signs off. Neither model replaces the other, and on AWS the protection is narrow: it guards the management account's email address, not root credentials in general. Compare: [AWS Organizations vs Azure management groups](/compare/aws-organizations-vs-azure-management-groups/), [AWS Organizations vs Google Cloud Resource Manager](/compare/aws-organizations-vs-gcp-resource-manager/), and [IAM Identity Center vs Privileged Access Manager](/compare/aws-iam-identity-center-vs-gcp-privileged-access-manager/).

## Closed AWS accounts can be reopened without contacting Support

On Dec 23, [AWS Account Management added self-service account reopening](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-account-management-self-service-reopening/). You can reopen a standalone, management, or member account that you closed yourself, during the post-closure period. Previously you had to contact AWS Support.

The [reopening guide](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-reopening.html) sets the conditions:

- You closed the account yourself, and it had no outstanding balance at closure. If AWS closed the account, you pay any outstanding balance and contact Support.
- You sign in as the root user. IAM users and roles can't reopen an account.
- The request must come within 90 days of closure. The [closure guide](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-closing.html) says the post-closure period is 90 days, after which the account is permanently closed and can't be reopened.
- It's console only; there's no CLI or API for it.
- A member account can be blocked from reopening itself by a service control policy. If the management account closed the member account, the management account has to contact Support to reopen it.

| | AWS account | Azure subscription | Google Cloud project |
|---|---|---|---|
| Recovery window after closing | 90-day post-closure period | A canceled subscription is [automatically deleted 90 days after cancellation](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/cancel-azure-subscription); Microsoft keeps data for 30 to 90 days before permanently deleting it | [30-day recovery period](https://docs.cloud.google.com/resource-manager/docs/delete-restore-projects) after a project is shut down |
| Self-service restore | Yes, as root, if you closed it yourself (new this week) | A canceled pay-as-you-go subscription can be [reactivated in the Azure portal](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/subscription-disabled) by the Account Administrator or subscription Owner. Other subscription types need a support request within 90 days of cancellation | Project owners can restore a deleted project within the 30 days, with the `resourcemanager.projects.undelete` permission |

What this means: an accidental closure is recoverable on all three clouds, but the windows and the hoops differ. Google Cloud gives you 30 days, a third of the AWS window. On AWS the new path only works for the root user, so if your organization locks down root access, plan how you'd get to it. And remember that the units aren't the same: an AWS account, an Azure subscription, and a Google Cloud project are the closest equivalents, but they sit at different levels of each provider's hierarchy. Compare: [AWS Organizations vs Azure management groups](/compare/aws-organizations-vs-azure-management-groups/) and [AWS Organizations vs Google Cloud Resource Manager](/compare/aws-organizations-vs-gcp-resource-manager/).

## New GKE clusters default to the DNS-based control plane endpoint

On Dec 22, [GKE changed the defaults for new clusters](https://docs.cloud.google.com/kubernetes-engine/docs/release-notes#December_22_2026). In GKE 1.38 or later, when you create a cluster without specifying IP-endpoint flags, GKE enables the DNS-based control plane endpoint and disables IP-based access. In the Google Cloud console, "Access using DNS" is selected and IP-based access is disabled by default for new clusters on all GKE versions. Existing clusters aren't affected.

Connections to the DNS-based endpoint require the `container.clusters.connect` IAM permission, and the cluster endpoint is a `*.gke.goog` hostname instead of an IPv4 address. Google's [network isolation guide](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/latest/network-isolation) says the DNS-based endpoint lets you control access with IAM policies and reach the control plane from other VPC networks or outside Google Cloud without a bastion host or proxy node. With IP-based endpoints, access depends on the source IP address and authorized networks. If you use Terraform, Google says to upgrade the `terraform-provider-google` plugin to 8.13.0 or later to pick up the new default.

| | Amazon EKS | Azure Kubernetes Service | Google Kubernetes Engine |
|---|---|---|---|
| Default API server exposure for a new cluster | [Public endpoint](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html), secured with IAM and Kubernetes RBAC; you can enable private access and limit or disable public access | API server gets a [public IP address by default](https://learn.microsoft.com/en-us/azure/aks/api-server-authorized-ip-ranges); you can restrict it with authorized IP ranges or use a private cluster | New clusters default to the DNS-based endpoint with IP-based access disabled (console, all versions; CLI on 1.38+) |
| How access to the control plane is controlled | Public/private endpoint settings, IAM, and RBAC | Authorized IP ranges, private cluster (Private Link), or API Server VNet integration | IAM permission `container.clusters.connect` for the DNS-based endpoint; authorized networks for IP-based endpoints |

What this means: if you're moving from EKS or AKS to GKE, scripts and pipelines that create clusters and then talk to the API server by IP may stop working on new clusters, because the endpoint is now a hostname and callers need `container.clusters.connect`. Check your Terraform provider version and any automation that assumes an IP endpoint. Existing clusters keep their current settings. Compare: [Amazon EKS vs GKE](/compare/aws-eks-vs-gcp-gke/) and [Amazon EKS vs AKS](/compare/aws-eks-vs-azure-aks/).

## Amazon SQS raises message attributes from 10 to 100

On Dec 21, [Amazon SQS raised the limit on message attributes per message from 10 to 100](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-sqs-100-message-attributes/), for standard and FIFO queues. SNS subscriptions that deliver to SQS with raw message delivery enabled also support up to 100. Attributes still count toward the 1 MiB maximum message size, and you use the existing `SendMessage` and `SendMessageBatch` APIs. AWS says teams that needed more than 10 previously encoded several values into one attribute or moved metadata into the message body.

| | Amazon SQS | Azure Service Bus | Google Cloud Pub/Sub |
|---|---|---|---|
| Custom metadata limit | Up to 100 message attributes per message (was 10) | Properties are limited by size: [32 KB per property, and 64 KB total](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-quotas) for all properties including system properties | [100 attributes per message](https://cloud.google.com/pubsub/quotas), keys up to 256 bytes, values up to 1,024 bytes |

What this means: if you moved a design from Pub/Sub to SQS and packed metadata into the body to fit within 10 attributes, you can now keep up to 100 attributes on SQS, the same count Pub/Sub allows. Service Bus doesn't publish a small count limit; it limits properties by size. Check the size limits on each service before you rely on many large attributes. Compare: [Amazon SQS vs Azure Service Bus](/compare/aws-sqs-vs-azure-service-bus/) and [Amazon SQS vs Google Cloud Pub/Sub](/compare/aws-sqs-vs-gcp-pubsub/).

## Also worth noting

- **Post-quantum TLS keeps spreading (Dec 22–23).** [Amazon SES now negotiates hybrid post-quantum key exchange using ML-KEM](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-supports-post-quantum-tls/) on TLS 1.3 connections to its API, SMTP sending, receiving, feedback, and Mail Manager ingress endpoints. Clients that offer ML-KEM use it automatically; others keep classical key exchange. Google Cloud's [Apigee hybrid v1.17.9](https://docs.cloud.google.com/release-notes#December_23_2026) offers post-quantum key exchange (X25519MLKEM768) by default on Message Processor outbound TLS 1.3 connections to targets and syslog servers, falling back to classical TLS when a target doesn't support it. On Dec 22, [SAP on Google Cloud](https://docs.cloud.google.com/release-notes#December_22_2026) added post-quantum TLS support for the ABAP SDK and the BigQuery Connector for SAP, which needs SAP Kernel 793 or later, CommonCryptoLib 8.6.2 or later, and TLS 1.3. This continues the post-quantum coverage in our [Nov 30 – Dec 6](/blog/this-week-in-cloud-equivalents-nov-30-dec-6/) and [Dec 7 – Dec 13](/blog/this-week-in-cloud-equivalents-dec-7-dec-13/) posts.
- **Security group rule limits per group (Dec 21).** [Amazon VPC lets you set the maximum number of inbound or outbound rules for each security group](https://aws.amazon.com/about-aws/whats-new/2026/12/custom-rule-limits/), instead of one account-level limit. AWS says you can attach up to 16 security groups to each network interface. The [VPC quotas page](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html) calls the setting MaxRules. The feature is free in all Regions. Compare: [security groups vs network security groups](/compare/aws-security-groups-vs-azure-network-security-groups/).
- **LDAPS for S3 File Gateway (Dec 21).** [S3 File Gateway now supports LDAP over TLS to Microsoft Active Directory](https://aws.amazon.com/about-aws/whats-new/2026/12/storage-gateway-ldaps-s3-file-gateway/) for SMB shares, and sends a health notification 30 days before the CA certificate expires. It needs gateway software 2.1.16 or later. Compare: [S3 File Gateway vs Azure Data Box Gateway](/compare/aws-s3-file-gateway-vs-azure-data-box-gateway/).
- **Azure SQL vector type in drivers (Dec 21).** The [mssql-python driver 1.20.0](https://azure.microsoft.com/updates?id=583697) and the [tedious driver for Node.js](https://azure.microsoft.com/updates?id=583702) now support the SQL Server vector data type natively (both GA), so apps can read and write vectors without encoding them as JSON strings.
- **Cloud Data Fusion drops EMR provisioners (Dec 23).** [Cloud Data Fusion 6.11.2](https://docs.cloud.google.com/release-notes#December_23_2026) is GA and removes support for the Amazon EMR and Remote Hadoop provisioners; Google says to migrate those pipelines to the Managed Service for Apache Spark (formerly Dataproc) provisioner. RBAC is now mandatory and can't be disabled.
