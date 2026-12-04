---
title: "re:Invent 2026 day 1: EBS bills for data stored, and block storage goes multi-AZ"
date: 2026-11-30
description: "re:Invent day 1: EBS Adaptive Volumes bill for data stored, EBS gets multi-AZ volumes, Amplify bundles database and auth, and AT&T joins Interconnect."
tags: [reinvent, daily, aws, azure, gcp, storage, networking]
compares: [block-volumes, block-snapshots, static-web-hosting, dedicated-connection]
sources:
  - title: "Amazon EBS announces Adaptive Volumes that charge for the storage you use, not the volume size you provision (AWS What's New, Nov 30, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-adaptive-volumes
  - title: "Amazon EBS now supports multi-Availability Zone volumes (AWS What's New, Nov 30, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes
  - title: "Amazon EBS adds TRIM support for all volume types to reduce snapshot storage costs (AWS What's New, Nov 30, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-trim-command-all-volume-types/
  - title: "AWS Transform now supports EBS Adaptive Volumes (AWS What's New, Nov 30, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-ebs-adaptive-volumes/
  - title: "AWS Elastic Disaster Recovery now supports Amazon EBS multi-AZ volumes (AWS What's New, Nov 30, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/aws-drs-supports-ebs-multi-az/
  - title: "Understand Azure Disk Storage billing (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/virtual-machines/disks-understand-billing
  - title: "Redundancy options for Azure managed disks (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/virtual-machines/disks-redundancy
  - title: "About Hyperdisk (Compute Engine documentation)"
    url: https://docs.cloud.google.com/compute/docs/disks/hyperdisks
  - title: "Hyperdisk Storage Pools (Compute Engine documentation)"
    url: https://docs.cloud.google.com/compute/docs/disks/storage-pools
  - title: "Disk and image pricing (Google Cloud)"
    url: https://cloud.google.com/compute/disks-image-pricing
  - title: "Reintroducing AWS Amplify for web apps that go live in under a minute (AWS What's New, Nov 30, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/
  - title: "AWS builds new paths from idea to app for developers (AWS News Blog, Nov 30, 2026)"
    url: https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/
  - title: "What is Azure Static Web Apps? (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/static-web-apps/overview
  - title: "Firebase App Hosting (Firebase documentation)"
    url: https://firebase.google.com/docs/app-hosting
  - title: "Firebase Data Connect (Firebase documentation)"
    url: https://firebase.google.com/docs/data-connect
  - title: "AWS Interconnect - last mile is now generally available with AT&T (AWS What's New, Nov 30, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/interconnect-last-mile-ga-att/
  - title: "About ExpressRoute (Microsoft Learn)"
    url: https://learn.microsoft.com/en-us/azure/expressroute/expressroute-introduction
  - title: "Cloud Interconnect overview (Google Cloud)"
    url: https://docs.cloud.google.com/network-connectivity/docs/interconnect/concepts/overview
  - title: "AWS CloudFormation and CDK expand AWS-managed proactive controls for data protection and business continuity (AWS What's New, Nov 30, 2026)"
    url: https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/
  - title: "2026 AWS re:Invent News Briefing (Amazon)"
    url: https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates
---

AWS re:Invent opened on Monday, Nov 30, and the launches that change how the three clouds compare were about the disk under your VM, the web app you deploy in a minute, and the private line from your office to the cloud. This post covers Monday only. Billing models are described, not priced, so check each provider's pricing page before you plan a budget.

## EBS Adaptive Volumes: block storage billed by data stored

AWS announced [EBS Adaptive Volumes](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-adaptive-volumes): **gp3a** (General Purpose) and **io2a** (Provisioned IOPS). Instead of billing for the size you provision, they bill for the data stored on each volume. AWS calls this the only cloud block storage that does so, which is AWS's own claim. Here is what the announcement spells out:

- Storage and performance are billed separately. You pay for the data you store and for the performance you provision. Unlike gp3, **gp3a has no baseline IOPS or throughput included**.
- Per-GB storage rates are the same as gp3 and io2, and a lower rate applies automatically once the data on a volume grows past 500 GB.
- TRIM is on by default, so storage cost drops when your application deletes data. A new `VolumeConsumedBytes` CloudWatch metric shows used storage.
- AWS's guidance: use io2a in place of io2, use gp3a for general purpose volumes with more than 250 GB of unused space, and keep gp3 for volumes under 250 GB, such as boot volumes.
- Elastic Volumes can change gp3 to gp3a and io2 to io2a without downtime, and AWS Compute Optimizer flags workloads that would cost less on gp3a. [AWS Transform](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-ebs-adaptive-volumes/) can also land migrated servers directly on Adaptive Volumes, which is aimed at thin-provisioned on-premises disks.

Separately, [EBS added TRIM for every volume type](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-trim-command-all-volume-types/). Deleted blocks are left out of new snapshots, which lowers snapshot storage costs. It's off by default on everything except Adaptive Volumes. On other volume types your volume bill still follows provisioned size.

How the billing models line up:

| | EBS gp3a / io2a | Azure managed disks | Google Hyperdisk |
|---|---|---|---|
| Volume capacity billed on | Data stored | Provisioned capacity. Ultra Disk and Premium SSD v2 are billed per GiB, plus provisioned IOPS and throughput. Premium SSD is billed by performance tier, which follows the size you pick | Provisioned capacity per disk, plus provisioned IOPS and throughput |
| Closest thing to usage-based capacity | Built in per volume | Snapshots only: billed on used size | Hyperdisk Storage Pools with Advanced capacity |

Google's closest feature works at a different level. In an [Advanced capacity Storage Pool](https://docs.cloud.google.com/compute/docs/disks/storage-pools), disks consume pool capacity only for the bytes written after data reduction, and the disks' combined size can exceed the pool's capacity. But you buy capacity for the pool, not per disk, and writes fail if the pool fills. Azure's billing documentation describes [managed disks billed on provisioned capacity or tier](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-understand-billing), with used-size billing only for snapshots.

What this means: if you run large, mostly empty volumes, such as a database sized for growth or a lift-and-shift of thin-provisioned disks, an Adaptive Volume's storage bill follows the data stored, so unused space doesn't add to it. The Azure and Google documentation above describes disks billed on provisioned capacity, so there you size disks deliberately, or pool capacity on Google. For SAA-C03 and SOA-C03, keep gp3, io2 and the new Adaptive types straight, and remember that exams trail launches, so check the current exam guide before assuming this is tested. Full side-by-sides: [EBS vs Azure managed disks](/compare/aws-ebs-vs-azure-managed-disks/), [EBS vs Hyperdisk and Persistent Disk](/compare/aws-ebs-vs-gcp-hyperdisk-pd/), and [EBS snapshots vs Azure disk snapshots](/compare/aws-ebs-snapshots-vs-azure-disk-snapshots/).

## EBS multi-AZ volumes: synchronous replication across two zones

Until Monday, [EBS replicated your data within one Availability Zone](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes). Now gp3 and io2 volumes can be multi-AZ: you choose a standby AZ, EBS writes synchronously to both, and you trigger failover with a single API call. AWS states a recovery point objective of zero, with 10 nines of durability for io2 and 6 nines for gp3. [AWS Elastic Disaster Recovery](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-drs-supports-ebs-multi-az/) can keep replicating a server after a multi-AZ failover, so AZ resilience and cross-Region recovery can be combined.

Both other clouds document zone-replicated disks:

- **Azure.** [Zone-redundant storage (ZRS) managed disks](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-redundancy) replicate synchronously across **three** availability zones. They're available only for Premium SSD and Standard SSD, not Premium SSD v2 or Ultra Disk.
- **Google Cloud.** [Hyperdisk Balanced High Availability](https://docs.cloud.google.com/compute/docs/disks/hyperdisks) synchronously replicates across **two** zones in a region.

What this means: "my disk is stuck in one zone" is no longer an EBS-specific limitation. The remaining differences are in the details. AWS's model is a chosen standby AZ and an explicit failover call, Azure's is three zones, and Azure ZRS excludes its highest-performance disk types. If you're comparing resilience designs, read each provider's failover steps and supported volume types, not just the replication headline. For AZ-104 candidates, ZRS disks are the Azure option that AWS now has a comparable feature for. See the [Azure managed disks guide for AWS engineers](/exams/az-104-for-aws-engineers/) and the [EBS vs managed disks](/compare/aws-ebs-vs-azure-managed-disks/) comparison.

## New AWS Amplify: hosting, database and auth in one plan

AWS [reintroduced Amplify](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/) as one service for hosting, a PostgreSQL database, authentication and an autogenerated Data API. Full server-side rendering is supported for frameworks including Next.js, SvelteKit and Astro. The [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/) adds that every app gets separate preview and production environments, each with its own database, and rollback in one step. The backend is serverless and sleeps when there's no traffic. On billing, one monthly plan covers hosting, database and sign-in with no per-seat fees, there's a free Basic plan, and overages are optional with a cap you set. Existing Amplify apps keep running unchanged. At launch it's in nine AWS Regions.

The closest equivalents are assembled from more than one product:

- **Azure.** [Azure Static Web Apps](https://learn.microsoft.com/en-us/azure/static-web-apps/overview) offers hosting, staging versions from pull requests, built-in authentication (Microsoft Entra ID and GitHub) and managed Azure Functions APIs. Its overview doesn't list a built-in database.
- **Google Cloud.** Firebase has the parts as separate products: [App Hosting](https://firebase.google.com/docs/app-hosting) for server-rendered apps, Firebase Authentication, and [Data Connect](https://firebase.google.com/docs/data-connect), a managed PostgreSQL database backed by Cloud SQL.

What this means: the change is in packaging. Amplify now competes with the Firebase approach of one platform for the app and its backend, rather than only with Static Web Apps as a hosting service. If you're choosing a cloud for a small web app or a side project, the question is whether you want hosting, database and sign-in under one plan, or a mix of services you connect yourself. The [Amplify Hosting vs Azure Static Web Apps](/compare/aws-amplify-hosting-vs-azure-static-web-apps/) and [Amplify Hosting vs Firebase App Hosting](/compare/aws-amplify-hosting-vs-gcp-firebase-app-hosting/) pages cover the hosting layer.

## AWS Interconnect - last mile is GA with AT&T

AWS made [Interconnect - last mile generally available with AT&T](https://aws.amazon.com/about-aws/whats-new/2026/11/interconnect-last-mile-ga-att/), for connecting a data center, branch office or colocation site to AWS through AT&T's network. AWS says you don't order cross-connects or configure routers. Each connection is provisioned by default across two physically diverse locations with four redundant links, with a 99.99% availability SLA up to the Direct Connect port and MACsec encryption by default. Bandwidth scales from 1 Gbps to 100 Gbps in the console. AT&T joins Lumen in GA, and Megaport and Equinix are in preview. Connections start in the Northern Virginia metro, with San Jose due by the end of December 2026.

This is not the cloud-to-cloud product we covered in the [Nov 16 – Nov 22 post](/blog/this-week-in-cloud-equivalents-nov-16-nov-22/). It's about reaching a cloud from your own site. On the other clouds, the closest options also run through a provider: [ExpressRoute](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-introduction) with a connectivity provider (Microsoft documents built-in redundancy at every peering location and an uptime SLA), and Google's [Partner Interconnect](https://docs.cloud.google.com/network-connectivity/docs/interconnect/concepts/overview) through a supported service provider. What AWS is emphasizing is the managed ordering and default redundancy. Check each provider's current docs for ordering steps, SLA terms and which locations are available. Start with [Direct Connect vs ExpressRoute](/compare/aws-direct-connect-vs-azure-expressroute/) and [Direct Connect vs Cloud Interconnect](/compare/aws-direct-connect-vs-gcp-cloud-interconnect/).

## Also announced on Monday

These are AWS developer-tooling launches, and we aren't mapping them to Azure or Google Cloud equivalents here:

- **CloudFormation and CDK proactive controls.** [88 new AWS-managed controls](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/) check for mistakes such as deleting a resource that's still in use. The data protection controls that check whether a resource is still in use are on by default in Warn mode in every account, and you can switch any control to Fail mode. They're at no additional charge outside the AWS China Regions.
- **Shared Kiro Crew for Teams.** The [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/) describes a shared crew of agents that turns team feedback into skills anyone can inspect, and says Kiro memories now follow you across devices.
- **Project C2.** Amazon's [news briefing](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) says this technique, which combines agentic AI with automated reasoning, found over 800 bugs across 22 popular open source projects. It's opening to a limited number of customers.

## Certifications

No new AWS or Microsoft exam announcements appeared in the official certification feeds on Monday. If you're studying this week, treat new launches as reading beyond the exam guide, not as confirmed exam topics.
