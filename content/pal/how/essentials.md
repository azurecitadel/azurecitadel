---
title: "PAL essentials"
date: 2025-10-10
author: [ "Richard Cheney" ]
draft: false
weight: 10
menu:
  side:
    parent: pal-how
    identifier: pal-essentials
series:
  - pal-how
---

## In brief

{{< flash >}}
Partner Admin Link (PAL) is a mechanism used by Microsoft to recognise a partner's influence in customer's Azure subscriptions. For the recognition to work you need access to those customer subscriptions, and you need to configure PAL:

1. one or more eligible security principals in the customer tenant
1. that are linked to your Partner ID
1. and have one or more eligible RBAC role assignments

If these are all in place then your organisation will be recognised for influence on the resources under those role assignment scopes.
{{< /flash >}}

There is one variant on the above criteria for partners using [Azure Lighthouse](/pal/identity/lighthouse/) which we'll cover separately.

## What is Partner Admin Link?

Partner Admin Link (PAL) is one of the mechanisms used by Microsoft to recognise a service partner's influence in customer's Azure subscriptions. The other main mechanism is Cloud Solution Provider (CSP). Both are used by partners in the Microsoft AI Cloud Partner Program (MAICPP), which is the current name for what used to be the Microsoft Partner Network.

In this context, influence is based on the idea that if you are providing a managed service then you will have ongoing access to the customer subscriptions with a minimum level of access. Use PAL to link to your partner organisation - which doesn't require anything additional from the customer - and your company will receive the recognition based on the ongoing telemetry against the resources under the RBAC role assignment scopes.

The process is sometimes called PAL tagging.

## What about Cloud Solutions Provider?

If the partner is in the contractual chain for a Cloud Solutions Provider (CSP) subscription - as a Direct Bill Partner (formerly Direct CSP), Indirect Provider (Distributor), or Indirect Reseller - then that influence will be recognised automatically as CSP. There is usually no benefit to configure PAL in this scenario.

However, if you are providing a service in a CSP subscription which is is with another partner then you may still configure PAL to get recognition for your influence. Likewise, it has been known for customers to migrate from CSP subscriptions to MCA-E subscriptions if they have signed a Microsoft Azure Consumption Commitment (MACC). Setting up PAL would help avoid loss of recognition.
