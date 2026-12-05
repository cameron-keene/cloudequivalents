---
title: "re:Invent 2026 day 5: Megaport joins AWS last-mile links, and a closer look at keeping CLI credentials off disk"
date: 2026-12-04
description: "re:Invent day 5: AWS Interconnect - last mile is GA with Megaport, and AWS details how Credential Daemon keeps CLI credentials off disk, versus az and gcloud."
tags: [reinvent, daily, aws, azure, gcp, networking, security]
compares: [dedicated-connection, multicloud-interconnect, workforce-sso, workload-identity]
sources:
  - title: "AWS Interconnect - last mile is now generally available with Megaport (AWS What's New, Dec 4, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/interconnect-last-mile-ga-megaport/
  - title: "AWS Interconnect - last mile pricing"
    url: https://aws.amazon.com/interconnect/lastmile/pricing/
  - title: "What is AWS Interconnect? (AWS Interconnect User Guide)"
    url: https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html
  - title: "ExpressRoute connectivity providers by location (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/expressroute/expressroute-locations-providers
  - title: "Azure ExpressRoute pricing"
    url: https://azure.microsoft.com/en-us/pricing/details/expressroute/
  - title: "Supported service providers for Partner Interconnect (Google Cloud documentation)"
    url: https://docs.cloud.google.com/network-connectivity/docs/interconnect/concepts/service-providers
  - title: "Cloud Interconnect pricing (Google Cloud)"
    url: https://cloud.google.com/network-connectivity/docs/interconnect/pricing
  - title: "Introducing AWS Credential Daemon (AWS Security Blog, Dec 4, 2026)"
    url: https://aws.amazon.com/blogs/security/introducing-aws-credential-daemon/
  - title: "AWS announces preview of AWS Credential Daemon for on-host credentials management (AWS What's New, Dec 1, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-credential-daemon/
  - title: "Sealing credentials with AWS Credential Daemon (AWS CLI User Guide)"
    url: https://docs.aws.amazon.com/cli/latest/userguide/cli-authentication-credsd.html
  - title: "MSAL-based Azure CLI (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/cli/azure/msal-based-azure-cli?view=azure-cli-latest
  - title: "Best practices for protecting developer credentials (Google Cloud documentation)"
    url: https://docs.cloud.google.com/docs/security/bps-for-protecting-developer-credentials
  - title: "Authorize the gcloud CLI (Google Cloud documentation)"
    url: https://docs.cloud.google.com/sdk/docs/authenticate
  - title: "AWS IAM now gives each AI agent and workload its own identity (preview) (AWS Security Blog, Dec 4, 2026)"
    url: https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/
---

Friday, the last day of re:Invent, was quiet. AWS published one launch in What's New: AWS Interconnect - last mile is now generally available with Megaport, which is also a connectivity partner for Azure ExpressRoute and Google Cloud Partner Interconnect. The AWS Security Blog also published longer write-ups of two previews first announced on Tuesday, AWS Credential Daemon and IAM agent and workload identity. The Credential Daemon post shows a real difference between the three clouds' command-line tools: where each one keeps your sign-in on a laptop. This post covers Friday, Dec 4 only. AWS's What's New feed had no posts on Thursday, Dec 3, so there was no day 4 post. Billing models are described, not priced.

## AWS Interconnect - last mile is GA with Megaport

AWS made [Interconnect - last mile generally available with Megaport](https://aws.amazon.com/about-aws/whats-new/2026/12/interconnect-last-mile-ga-megaport/). It connects a data center, branch office or colocation site to AWS through Megaport's network, which AWS says covers more than 1,200 enabled data centers in 31 countries:

- The service properties are the same as at the [AT&T launch on Monday](/blog/reinvent-2026-day-1-ebs-adaptive-volumes-multi-az/): no cross-connects to order or routers to configure, two physically diverse locations with four redundant links by default, a 99.99% availability SLA up to the Direct Connect port, MACsec by default between AWS and the partner edge devices, and bandwidth from 1 Gbps to 100 Gbps in the console.
- Megaport connections are available through the San Jose and Northern Virginia metros. On Monday, AWS said San Jose was due by the end of December.
- Lumen, AT&T and Megaport are now GA. Equinix is still in preview.
- You can create connections from the AWS console, the Megaport portal, the AWS CLI or the AWS Interconnect API.

AWS's [pricing page](https://aws.amazon.com/interconnect/lastmile/pricing/) describes the billing model. You pay by the hour for each interconnect, based on its bandwidth and a pricing tier. AWS assigns the tier automatically from the Interconnect metro and the furthest AWS Region attached to the interconnect's Direct Connect gateway. There are no per-gigabyte data transfer charges. If the Direct Connect gateway is associated with a Cloud WAN core network, the tier follows the furthest core network edge, not the one nearest the metro.

Megaport is also a connectivity provider on the other two clouds:

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| Product | Interconnect - last mile through a delivery partner | [ExpressRoute](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-locations-providers) through a connectivity provider | [Partner Interconnect](https://docs.cloud.google.com/network-connectivity/docs/interconnect/concepts/service-providers) through a supported service provider |
| Megaport listed | Yes, GA from Dec 4 (San Jose and Northern Virginia) | Yes, at many peering locations | Yes, at Layer 2 and Layer 3 in many metros |
| Connection billing model | Hourly per interconnect by bandwidth and tier, no per-GB data transfer charges | [Metered plan](https://azure.microsoft.com/en-us/pricing/details/expressroute/): monthly port fee plus outbound data per GB, inbound free. Unlimited plan: fixed monthly port fee, inbound and outbound data included. Microsoft notes providers may charge separately | [Hourly per VLAN attachment](https://cloud.google.com/network-connectivity/docs/interconnect/pricing) by capacity, plus outbound data transfer per GiB. Google notes the provider may bill separately |

What this means: the same partner can now connect one site to all three clouds. The differences are in how you order it and how it's billed. With AWS last mile, you order from the AWS console and get redundancy by default. Ask your partner whether it bills anything separately. On the AWS side, the cost doesn't grow with the data you send, but it does go up if the connection reaches distant Regions. On ExpressRoute and Partner Interconnect, you can pay per GB for outbound traffic (ExpressRoute also has an unlimited plan). If you send a lot of data from the cloud back to your own sites, compare the bills for your real traffic, not just port speed. For ANS-C01, AZ-700 or Google's Professional Cloud Network Engineer exam, the familiar models are still Direct Connect, ExpressRoute and Partner Interconnect. See [Direct Connect vs ExpressRoute](/compare/aws-direct-connect-vs-azure-expressroute/) and [Direct Connect vs Cloud Interconnect](/compare/aws-direct-connect-vs-gcp-cloud-interconnect/). Cloud-to-cloud links are a separate product, covered in [multicloud interconnect](/compare/aws-interconnect-vs-azure-multicloud-interconnect/).

## Keeping CLI sign-ins off disk: AWS Credential Daemon, az and gcloud

We mentioned [AWS Credential Daemon](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-credential-daemon/) (`credsd`) briefly in the [day 2 post](/blog/reinvent-2026-day-2-agent-identity-ai-spend-limits/). Friday's [Security Blog post](https://aws.amazon.com/blogs/security/introducing-aws-credential-daemon/) explains how it works. The problem it targets is that a local AI agent or script running as your user can read everything under `~/.aws/`, including long-lived access keys and sign-in sessions. AWS notes that extended sign-in sessions can now last up to 90 days.

- **How it works.** credsd is an open-source (Apache 2.0) local service. It seals sign-in sessions, refresh tokens and static access keys under a master key that's held in the macOS data protection keychain or a Linux TPM 2.0. The AWS CLI then asks the daemon for short-lived credentials each time it runs a command. On a Linux host without a TPM, installation fails rather than silently falling back. An administrator can explicitly choose a file backend, which then relies on full-disk encryption.
- **What changes for developers.** Very little. After `aws configure credential-daemon install`, the next `aws login` asks once per profile whether to store the session in the daemon, and deletes the plaintext session file. credsd also logs each credential request locally, with the calling process's user ID, process ID and executable path.
- **For agents.** With Strands Box, the sandbox's egress gateway fetches the credential from credsd and signs requests as they leave the sandbox, so the agent never holds the keys. credsd can also apply an inline scope-down policy when it issues credentials, through `sts:GetScopedCredentials`, so the session is narrower than the role behind it. AWS recommends giving the agent its own IAM role if you want CloudTrail to tell agent actions apart from yours.
- **Preview limits.** The [AWS CLI guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-authentication-credsd.html) calls this a developer preview and says not to use it in production. AWS SDKs don't read daemon-backed profiles yet, so SDK-based tools need a `credential_process` workaround. IAM Identity Center sign-in (`aws sso login`) and moving existing profiles into the daemon aren't supported yet.

Here is how the other two CLIs store credentials, according to their own docs:

- **Azure CLI.** Microsoft's [MSAL-based Azure CLI](https://learn.microsoft.com/en-us/cli/azure/msal-based-azure-cli?view=azure-cli-latest) page says the token cache and service principal entries are saved as encrypted files on Windows and as plaintext files on Linux and macOS. For tools that used to read its old token file, Microsoft suggests calling `az account get-access-token` (which is what `AzureCliCredential` in the Azure SDKs does), much as AWS's preview workaround routes SDKs through `credential_process`.
- **Google Cloud CLI.** `gcloud auth login` [stores credentials in the gcloud configuration directory](https://docs.cloud.google.com/sdk/docs/authenticate). Google's [developer-credential guidance](https://docs.cloud.google.com/docs/security/bps-for-protecting-developer-credentials) says Application Default Credentials are written as a plaintext JSON file containing a refresh token, and that malware often targets `~/.config/gcloud/`. Google's suggested controls are server-side: a reauthentication session length for Google Cloud services, VPC Service Controls, Chrome Enterprise Premium access levels (including certificate-based access), and blocking service account key creation.

What this means: none of these documents describes a hardware-sealed local credential store for the Azure CLI on Linux or macOS, or for gcloud. credsd is a preview and only covers part of the AWS toolchain so far. Still, AWS is moving workstation credential protection onto the device, while Google's guidance focuses on limiting what a stolen token can do. If developers on your team run coding agents against more than one cloud, check how each CLI stores credentials on your OS rather than assuming they behave the same. For SCS-C03, AZ-500 or SC-300, the exam-relevant ideas are older and stable: short-lived credentials over long-lived keys, least privilege, and separate identities for automation. For the sign-in side, see [IAM Identity Center vs Entra ID](/compare/aws-iam-identity-center-vs-azure-entra-id/).

## Also published on Friday

- **IAM agent and workload identity, in more detail.** The [Security Blog walkthrough](https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/) of the preview we compared in the [day 2 post](/blog/reinvent-2026-day-2-agent-identity-ai-spend-limits/) adds some details. CloudTrail records the workload identifier in `onBehalfOf.subject`, and IAM policies match it with the `aws:OriginIdentity/Subject` condition key. AWS says to pair it with `aws:OriginIdentity/Issuer`, because S3 Block Public Access treats a bucket policy that matches on the subject alone as public. JWT-SVIDs last up to one hour, and X.509-SVIDs last 12 hours by default (configurable from 1 to 12). The preview is at no additional charge in AWS commercial Regions.

## Certifications

No new AWS, Microsoft or Google Cloud exam announcements appeared in the official certification feeds on Friday. Everything above is either a partner addition to an existing service or a preview, so none of it is exam material yet.
