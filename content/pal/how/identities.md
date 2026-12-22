---
title: "Partner IDs and identities"
date: 2025-10-10
author: [ "Richard Cheney" ]
draft: false
weight: 20
menu:
  side:
    parent: pal-how
    identifier: pal-identities
series:
  - pal-how
---

## What do you mean by eligible security principal?

Security principal is an Entra ID term. Here are the types that you can use. Effectively if you can authenticate as any of these security principals and then call the REST API in some way then you can create a Partner Admin Link.

### Users and Guests

User IDs fall into two groups

- **Directory accounts**: User IDs that the customer creates for you in their own directory. Usually called users or members.
- **Guest users**: The customer invites your ID to their directory. Usually called guests or invited users.

{{< flash "tip" >}}
If you have a team of people providing a managed service into the customer account then it is recommended to get each and every one to link the user or guest IDs in the customer context, i.e. when they have switched to the customer's directory. Make it part of your standard processes when each person works on a new customer for the first time. Maximising coverage helps avoid sudden losses of PAL recognition through employee attrition.
{{< /flash >}}

### Service Principals and Managed Identities

- **Service principals**: Service principals are system accounts. They are often referred to as app registrations (as they're closely related), or enterprise apps (as that is where you'll find them in Entra's admin portal.).
- **Managed identities**: They are a special type of service principal created as an Azure resource. They are either
  - **user assigned managed identities** which are created as a standalone resource in Azure and then associated to resources, or
  - **system assigned managed identities** which are directly associated with the lifecycle of an Azure resource such as a virtual machine

{{< flash "tip" >}}
Using service principals (or managed identities) is recommended as they do not leave organisations.
{{< /flash >}}

The Azure documentation for [Partner Admin Link](https://aka.ms/partneradminlink) does not explicitly state that you can use Partner Admin Link on managed identities, but they are effectively a variant of a service principal and these pages include a couple of examples.

1. The [REST API](/pal/identity/credential/?tabs=restapi) tab on the service principal page is actually for a system assigned managed identity
1. The [Workflows and pipelines](/pal/identity/workflows/) and [Subscription vending machines](/pal/identity/subscription-vending/) pages are pipeline focused and they work exactly the same way regardless of whether those workflows are using service principals or managed identities.

## What is the Partner ID?

Speak to the Account Admin for Partner Center to find your Partner ID. There are two types of identifier in Partner Center. They were historically called MPNIDs (when MCAIPP was the Microsoft Partner Network) so you may still see that in some documentation.

- Partner Global Account (PGA)

    There is a single ID for each partner found in Settings > Account Settings > Identifiers. This was historically known as the v-org MPNID. These IDs cannot be used with PAL.

- Partner Location Accounts (PLAs)

    Location-level accounts under the PGA, formerly known as Location IDs. Large organisations may have created multiple PLAs to reflect their various different regions, countries, subsidiaries, or offices. Found in Settings > Account Settings > Organization profile > Legal info > Partner > Business locations.

{{< flash >}}
The first Partner Location Account ID is created automatically when creating the Partner Global Account. The number for this first Partner Location Account will always be exactly one higher than the number for the Partner Global Account.

This is the default PartnerID recommendation for PAL.
{{< /flash >}}

## Why are service principals recommended?

The use of service principals is mentioned in the official documentation, and with respect to Azure Lighthouse - more on that later - it is a recommendation. One benefit of using a service principal is that you don't face unintended issues with losing PAL recognition if users are removed from a customer's tenant. This can occur if an employee leaves the organisation or changes roles.

Take the scenario where a team of people providing the managed service are all  originally set up with Partner Admin Link and they all have equivalent access in the customer's account. As people leave and join the team - and assuming those new joiners don't create PAL links - then the PAL recognition is fine until the very last person from the original cohort leaves and then the recognition falls off a cliff. That does not happen if you also use a service principal.

## How do you actually create a Partner Admin Link?

### Users and Guests

For users and guest IDs, the employee can authenticate in the customer's context and then configure the link using either the Azure Portal, Azure CLI, or PowerShell.

{{< flash "tip" >}}
Linking should be done in every customer context. At a technical level the link connects the Entra security principal's objectId (which belongs to the customer's tenantId) with the PartnerID.

For example, if a user's ID (i.e. _first.last@partnername.com_) has been invited as a guest into 30 different customers then they should switch to each of those 30 directories in turn and create the Partner Admin Link for the objectId in that tenant.
{{< /flash >}}

All are covered in the [User and guest IDs](/pal/identity/users/) page as well as the official [Link to a partner ID by using a PAL](https://learn.microsoft.com/partner-center/membership/link-partner-id-for-azure-performance-pal-dpor#link-to-a-partner-id-by-using-a-pal) page.

### Service Principals

Note that you cannot create a Partner Admin Link for a service principal using the Azure Portal, so we go into more detail on how to create those.

We cover several scenarios here and this is the main area where I am adding new pages as different approaches are required.

Jump up a level using the breadcrumbs above to browse those scenarios in [Identity Tagging](/pal/identity/).

### Via Azure Lighthouse

Azure Lighthouse is slightly different as the managed service delegations project resources from the customer's tenant to the managed service provider (MSP). The authorisations in the service definition define the MSP's access which specifies the security principals (users, service principals, and security groups) in the MSP's tenant. Any delegations then project the customer's resources into the MSP's tenant.

Therefore you link the security principals in the MSP tenant rather than in the custom context. A benefit of this approach is that link only needs to be created once. If you are already using Azure Lighthouse with your customers then it is one of the easiest and most effective methods for PAL tagging at scale. See the [Azure Lighthouse](/pal/identity/lighthouse/) page for more information.
