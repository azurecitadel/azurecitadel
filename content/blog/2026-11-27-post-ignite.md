---
title: "Microsoft Ignite 2026: Sovereign Cloud, Azure Local and Azure Catalyst"
date: 2026-11-27
draft: false
description: "A technical roundup of some Microsoft Ignite 2026 announcements covering Sovereign Public Cloud, Sovereign Private Cloud, Azure Local and Azure Catalyst."
tags:
  - Azure
  - Azure Local
  - Sovereignty
  - Microsoft Ignite
  - Azure Catalyst
  - AI
---

Microsoft Ignite 2026 delivered a substantial number of announcements across Azure, AI, infrastructure and security.

Of particular interest were the continued development of Microsoft's sovereign cloud capabilities, significant additions to Azure Local, and the introduction of Azure Catalyst for agent-led workload modernisation.

This post brings together the announcements, useful resources and some observations on how these developments fit into a broader hybrid and sovereign cloud strategy.

<!--more-->

## Keeping up with Ignite

There is a considerable amount of content to work through, so these are useful starting points.

- [Microsoft Ignite](https://aka.ms/ignite)
- [Microsoft Ignite Book of News](https://aka.ms/book-of-news)
- John Savill's YouTube channel
  - [Ignite 2026 Summary](https://www.youtube.com/watch?v=S2owJynGRSI) (23 minutes)
  - [Ignite 2026 Special](https://www.youtube.com/watch?v=jOlR3eTnzjs) (58 minutes)

The Book of News is perfect as a comprehensive catalogue of all of the announcements and has links to the primary blogs for each topic area. John Savill's videos are great for a quick roundup of the most important news.

## Sovereign Cloud

One of the more interesting themes at Ignite was the continued evolution of Microsoft's sovereign cloud portfolio. The messaging is clear that sovereignty is about control, not a location. Rather than treating sovereignty as simply a question of geographic location or data residency, the announcements reinforce a broader approach encompassing control, confidentiality, operational autonomy, resilience and workload portability.

This is emphasised by the risk management framework approach to ensure that you are achieving a sensible balance to meet the business needs around sovereignty, cybersecurity, resilience and innovation. You can then ensure you have enabled the right controls across your estate, and place the workloads in the appropriate place and with the right controls.

Another theme that comes through is the ability to transition from a default state to something else. You will see this below with transportable applications supporting continuity paths from Azure to Azure Local, and with Azure Local's preview capability to transition between connected and disconnected scenarios. This allows organisations to more flexibly shift their stance in response to a scenario.

Two useful starting points are:

- [**How Microsoft Is Putting Europe in Control of Its AI Future**](https://www.youtube.com/watch?v=rfYJ4SgvrEs): an 11-minute extract from Satya Nadella's Ignite keynote.
- [**Sovereignty at Microsoft Ignite**](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/sovereignty-at-microsoft-ignite/4573780): a Microsoft Tech Community roundup linking to recommended sessions, technical articles and updated resources.

The demonstrations are particularly interesting, including Stuart Russell showing the Sovereign Control Plane, workload resilience between Azure and Azure Local, and the transition towards disconnected operations.

### Sovereign Public Cloud

[What is new in Sovereign Public Cloud](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/what-is-new-in-sovereign-public-cloud/4566000) blog post contains the Sovereign Public Cloud announcements build on capabilities introduced earlier in the year.

#### Sovereign Control Panel

The Sovereign Control Panel entered public preview at Ignite.

This adds to the tools available for customers looking to understand and manage sovereign controls, including considerations around business continuity and workload portability.

#### Data Guardian and Production Touch Ledger

These capabilities were announced in October and remain important parts of the broader sovereignty story.

They address requirements around operational access, transparency and accountability.

#### External Key Management

External Key Management with Azure Managed HSM is now generally available.

This is particularly relevant for organisations examining cryptographic control and the separation of responsibilities around key management.

As always, the actual assurance provided depends on the service architecture, supported key-management integration and threat model.

#### Azure Confidential Clean Rooms

Azure Confidential Clean Rooms entered limited preview.

This is another addition to the confidential computing portfolio, addressing scenarios where multiple parties need to collaborate on sensitive data while maintaining confidentiality boundaries.

#### Sovereign Landing Zones

Sovereign Landing Zone implementations are available through Azure Verified Modules for both:

- Bicep
- Terraform

This is an important development for organisations using infrastructure as code to establish repeatable, policy-driven Azure environments.

It also provides an opportunity to integrate sovereignty requirements into existing Azure Landing Zone architectures rather than treating sovereignty as a completely separate deployment model. Note that I will be updating the Terraform guides on this site for Azure Landing Zones and Sovereign Landing Zones based on working with Microsoft partners.

### Sovereign Private Cloud

There were significant announcements across Azure Local, particularly around local AI, confidential computing, disconnected operations and data services.

#### Foundry Local and AI

Foundry Local on Azure Local is now generally available.

The associated capabilities are expanding to include:

- An expanding model catalogue
- Agentic Retrieval for local ingestion, indexing and search agents
- MCP server tools, including Microsoft 365 Local MCP
- Agent Service (preview)
- Guardrails (preview)

GitHub Enterprise Local is also generally available.

Together, these capabilities strengthen the ability to develop and operate AI-enabled solutions in environments where workloads, data or operational control need to remain local.

#### NVIDIA HGX B300

NVIDIA HGX systems featuring eight B300 GPUs are coming to the Azure Local catalogue. Huge GPU memory and superfast interconnects between those GPUs.

These systems are intended for demanding AI workloads, including very large models. This is a significant addition to the Azure Local hardware portfolio and extends the potential scale of AI workloads that can be hosted within private cloud environments.

#### Confidential Computing

Confidential computing support continues to expand.

- AMD SEV-SNP is generally available.
- Intel TDX-based confidential virtual machines are in preview.

These technologies provide hardware-based isolation capabilities that can help protect workloads and data during execution. They are particularly relevant when evaluating sovereignty requirements involving infrastructure trust boundaries and privileged access.

#### Connected and Disconnected Operations

The transition from Azure Local connected operations (ALCO) to disconnected operations (ALDO) is now in preview.

This is an important development. Rather than considering connected and disconnected environments as entirely separate architectural destinations, the ability to transition operating modes introduces additional flexibility.

For organisations concerned with resilience, connectivity dependencies or operational autonomy, this may become an important part of their infrastructure strategy.

#### Data Services

The Azure Local data services portfolio continues to develop.

| Service | Status |
| --------- | -------- |
| Azure SQL Server | Generally available |
| Azure DocumentDB | Preview |
| Azure Cosmos DB | Coming soon |
| Blob Storage | Preview |

These capabilities expand the range of applications and data services that can be supported locally and are geared to sovereign AI use cases.

#### Multitenancy

Multitenancy support for Azure Local is coming soon with full multitenant support with multiple IdPs, mix of dedicated and shared compute nodes, and an abstraction later designed for easier expansion.

This is particularly interesting for service providers and organisations looking to deliver shared infrastructure services while maintaining appropriate tenant separation.

### Azure Local Ecosystem

The Azure Local ecosystem is also expanding.

Announcements include:

- Azure Local for Hybrid and Sovereign Private Cloud specialization
- An expanding ISV portfolio of applications validated for Azure Local

These developments should help partners establish practices and build validated solutions around hybrid and sovereign private cloud requirements.

## Azure Catalyst

Another interesting announcement was Azure Catalyst.

Azure Catalyst introduces a connected, agent-led modernisation experience spanning applications, data and infrastructure. The proposition is to bring together the different stages of modernisation into a more integrated workflow.

### Discovery to Execution

Azure Catalyst supports a connected process:

1. **Discover** existing applications, infrastructure and dependencies.
2. **Decide** on appropriate modernisation approaches.
3. **Plan** the required changes.
4. **Execute** modernisation activities.

The intention is to reduce fragmentation between assessment, planning and implementation.

### Extensibility and Governance

Azure Catalyst supports:

- Governance rulebooks
- Bring-your-own-model capabilities
- Runbooks
- Skills for framework extensibility

These capabilities are particularly interesting where organisations need to incorporate their own architecture standards, governance requirements and operational processes.

### Security and AI Readiness

Security is incorporated into the modernisation process, including identifying and remediating vulnerabilities.

Azure Catalyst also integrates with GitHub Copilot to help understand applications and transform them towards AI-ready cloud services.

### Azure Local Modernisation

Azure Catalyst also introduces capabilities relevant to Azure Local.

These include:

- VMware to Azure Local migration
- Hyper-V to Azure Local migration
- Azure Arc-enabled Server support
- Preservation of capabilities such as tagging, RBAC, extensions and monitoring
- Private Endpoint support targeted for Q1 calendar year 2027
- Trusted Launch virtual machines as a migration target

These additions are particularly relevant to organisations considering Azure Local as part of a broader infrastructure modernisation strategy.

### Modernisation and the Sovereign Cloud Continuum

One potential application of Azure Catalyst is in supporting workload placement decisions across the sovereign cloud continuum.

A modernisation assessment should not necessarily assume that every workload has the same destination.

Depending on requirements, workloads might be best placed in:

- Azure public cloud
- Azure environments with additional sovereign controls
- Azure Local connected environments
- Azure Local disconnected environments

The decision should be informed by factors such as:

- Data residency and confidentiality
- Regulatory requirements
- Operational control
- Connectivity dependencies
- Resilience and business continuity
- Application dependencies
- Performance and latency
- Cost and operational complexity

A risk-management framework can help turn these considerations into explicit placement decisions.

Azure Catalyst's discovery, governance and extensibility capabilities could potentially complement such a framework. I will be working with the product group and I will definitely explore this.

## Final Thoughts

Several themes stand out from these announcements.

1. **Sovereignty is increasingly about control rather than simply location.**

    The combination of cryptographic controls, confidential computing, operational transparency and disconnected infrastructure provides a broader set of capabilities for addressing sovereignty requirements.

1. **Azure Local continues to evolve far beyond traditional virtualisation.**

    Local AI, data services, confidential computing and disconnected operations are extending the platform's role within hybrid architectures.

1. **Workload placement and modernisation are becoming more closely connected.**

    Azure Catalyst introduces an opportunity to incorporate governance, architectural requirements and risk-based placement decisions into a more integrated modernisation process.

Perhaps the most important takeaway is that sovereign cloud should not be considered a single destination. It is better understood as a continuum of deployment and operating models, with different combinations of control, connectivity, resilience and responsibility.

The architectural challenge is to select the right combination for each workload.
