---
title: "RBAC, scope and PIM"
date: 2025-10-10
author: [ "Richard Cheney" ]
draft: false
weight: 30
menu:
  side:
    parent: pal-how
    identifier: pal-rbac
series:
  - pal-how
---

## Which Azure RBAC roles are eligible?

{{< flash >}}
As per the documentation, use an [Azure built-in role that is eligible for partner earned credit](https://learn.microsoft.com/partner-center/azure-roles-perms-pec) (PEC).
{{< /flash >}}

Based on the list there is no hard rule, but the following statements are generally true:

- reader roles are not PEC eligible
- contributor roles - i.e. those that include write and delete control plane actions - are eligible

## Does Privileged Identity Management have an impact?

Absolutely. One very important nuance to be aware is that the telemetry association is dependant on the role assignments that are active at any point in time.

For example, say there is only one linked user ID with a permanent role of Reader and an eligible role of Contributor. If The Contributor role is activated at the subscription scope for eight hours in a month then the recognised influence would be 8 / 730 hours. (Azure uses 730 hours a month for billing purposes.) If it is only activated for one of many resource groups in the subscription then it will be an even smaller fraction.

{{< flash "tip" >}}
It is recommended to include both Reader and [Support Request Contributor](/pal/how/support-request-contributor/) as the permanent roles for Privileged Identity Management (PIM).
{{< /flash >}}

## Does it matter about where and when the RBAC role assignments are created?

Yes. It is a common misconception that any RBAC assignment in a subscription should mean that the whole subscription will be recognised. The recognition works by associating the telemetry which is constantly collected for Azure billing for every second on every resource, and it uses the eligible role assignments to determine the scope of the resource telemetry. This is by design, so that in a multi-partner scenario everyone can be recognised correctly for their influence on the right resources.

Telemetry association is based on the scope point for the assignment.

- If the scope point is the subscription scope then recognition will be for the whole subscription.
- If the scope is a resource group then the recognition will naturally be attached to that subset of resources in the subscription.
- If the scope point is a management group then it will apply to all of the subscriptions that roll up into the management group.
- If users have eligible role assignments on differing scope points then creating Partner Admin Links on each of their IDs will ensure that you gain recognition for the full union of resources under their collective scope points.

Telemetry association starts and stops based on the lifecycle of the role assignment.

- If a role assignment is created part way through a month then you will not see recognition for the whole month.
- When a role assignment is deleted then the related telemetry association stops at that point in time.
