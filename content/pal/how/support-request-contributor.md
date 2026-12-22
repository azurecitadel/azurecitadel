---
title: "Support Request Contributor"
date: 2025-10-10
author: [ "Richard Cheney" ]
draft: false
weight: 40
menu:
  side:
    parent: pal-how
    identifier: pal-support-request-contributor
series:
  - pal-how
---

## Support Request Contributor

{{< flash "tip" >}}
One role that you will see referenced frequently in these pages is **Support Request Contributor** which is often used in combination with the Reader role.

Support Request Contributor is PEC eligible and most customers view it as a reasonable role to have permanently active as it is only capable of creating support tickets and changing their classification.
{{< /flash >}}

{{< details "Technical detail for Support Request Contributor" >}}

{{< output "Full role definition JSON" >}}

```json
{
  "assignableScopes": [
    "/"
  ],
  "description": "Lets you create and manage Support requests",
  "id": "/providers/Microsoft.Authorization/roleDefinitions/cfd33db0-3dd1-45e3-aa9d-cdbdf3b6f24e",
  "name": "cfd33db0-3dd1-45e3-aa9d-cdbdf3b6f24e",
  "permissions": [
    {
      "actions": [
        "Microsoft.Authorization/*/read",
        "Microsoft.Resources/subscriptions/resourceGroups/read",
        "Microsoft.Support/*"
      ],
      "notActions": [],
      "dataActions": [],
      "notDataActions": []
    }
  ],
  "roleName": "Support Request Contributor",
  "roleType": "BuiltInRole",
  "type": "Microsoft.Authorization/roleDefinitions"
}
```

Reference: <https://learn.microsoft.com/azure/role-based-access-control/built-in-roles/management-and-governance#support-request-contributor>.

{{< /output >}}

The role definition has some read access - far less than Reader itself - but it is the `"Microsoft.Support/*"` line that gives it PEC eligibility as that has some write actions. The command below lists all of the individual actions covered by that provider type wildcard.

```bash
az provider operation show --namespace Microsoft.Support --query "resourceTypes[].operations[].name" -otsv
```

{{< output >}}
- Microsoft.Support/supportTickets/read
- Microsoft.Support/supportTickets/write
- Microsoft.Support/services/read
- Microsoft.Support/services/problemClassifications/read
- Microsoft.Support/operationresults/read
- Microsoft.Support/operationsstatus/read
- Microsoft.Support/operations/read
{{< /output >}}

{{< /details >}}

## Does it matter about where and when the RBAC role assignments are created?

[RBAC, scope and PIM](/pal/how/rbac/#does-it-matter-about-where-and-when-the-rbac-role-assignments-are-created)
