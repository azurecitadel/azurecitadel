---
title: "User and guest IDs"
date: 2025-10-10
author: [ "Richard Cheney" ]
description: "If you are have a user ID in a customer tenant then follow this page to configure Partner Admin Link. This is the primary use case covered in the Microsoft Learn docs but included here for completeness."
draft: false
weight: 10
menu:
  side:
    parent: pal-identity
    identifier: pal-users
series:
  - pal-identity
aliases:
  - /pal/users
  - /pal/user
tabs:
  - portal
  - user
force_tabs: true
---

## In brief

{{< flash >}}

1. Authenticate in the customer context:

    - sign on as the user the customer created for you in their tenant, or
    - if invited as a guest into their tenant then a) sign on and b) switch directory to the customer tenant

1. Link your ID to the PartnerID using the CLI, PowerShell or the Azure Portal screen.

{{< /flash >}}

The information here is lifted straight from the main documentation which is found at <https://aka.ms/partneradminlink>.

## Creating the Partner Admin Link

When you have access to the customer's resources, use the Azure portal, PowerShell, or the Azure CLI to link your Partner ID to your user ID. Link the Partner ID in each customer tenant.

{{< modes >}}
{{< mode title="Portal" >}}

{{< flash >}}
**Important:** Ensure you have authenticated as the correct user and are in the correct customer directory before proceeding.
{{< /flash >}}

1. Open the [Azure Portal](https://portal.azure.com).
1. Click on the [Settings](https://portal.azure.com/#settings/directory) icon at the top.
1. Select the [Microsoft partner network](https://portal.azure.com/#blade/Microsoft_Azure_Billing/managementpartnerblade) link in Useful Links at the bottom left.

    ![Microsoft partner network link on the Settings page in the Azure ](/pal/images/pal-mpn-dark.png)

1. Enter your Partner ID.

    ![Link to a partner ID](/pal/images/pal-link-dark.png)

1. Click on the **Link a partner ID** button to save.

{{< /mode >}}
{{< mode title="PowerShell" >}}

### Use PowerShell to create the link

1. Install the [Az.ManagementPartner](https://www.powershellgallery.com/packages/Az.ManagementPartner/) PowerShell module.

    ```powershell
    Install-Module -Name Az.ManagementPartner -Repository PSGallery -Force
    ```

2. Sign in to the customer's tenant.

    ```powershell
    Connect-AzAccount -TenantId <tenantId>
    ```

3. Create the Partner Admin Link.

    ```powershell
    New-AzManagementPartner -PartnerId <partnerId>
    ```

4. Additional commands

    Display the partner ID.

    ```powershell
    Get-AzManagementPartner
    ```

    Update the partner ID.

    ```powershell
    Update-AzManagementPartner -PartnerId <partnerId>
    ```

    Delete the Partner Admin Link.

    ```powershell
    Remove-AzManagementPartner -PartnerId <partnerId>
    ```

{{< /mode >}}
{{< mode title="Azure CLI" >}}

### Use the Azure CLI to create the link

1. Install the Azure CLI's managementpartner extension.

    ```bash
    az extension add --name "managementpartner"
    ```

2. Sign in to the customer's tenant.

    ```bash
    az login --tenant "<tenantId>"
    ```

3. Create the Partner Admin Link.

    ```bash
    az managementpartner create --partner-id "<partnerId>"
    ```

    {{< output >}}

```json
{
  "createdTime": "2026-02-16T14:44:35.818407Z",
  "etag": 9,
  "id": "/providers/microsoft.managementpartner/partners/314159",
  "name": "314159",
  "objectId": "84964f8f-22ce-4a1e-ba9d-1e45a53ca1c4",
  "partnerId": "314159",
  "partnerName": "Azure Citadel",
  "state": "Active",
  "tenantId": "ac40fc60-2717-4051-a567-c0cd948f0ac9",
  "type": "Microsoft.ManagementPartner/partners",
  "updatedTime": "2026-02-17T13:48:41.4676825Z",
  "version": 9
}
```

{{< /output >}}

### Additional commands

- Display the partner ID.

    ```bash
    az managementpartner show
    ```

- Update the partner ID.

    ```bash
    az managementpartner update --partner-id "<partnerId>"
    ```

- Delete the Partner Admin Link.

    ```bash
    az managementpartner delete --partner-id "<partnerId>"
    ```

{{< /mode >}}
{{< /modes >}}

## Why do you have to switch into each customer tenant for guest IDs?

Your user ID in your home tenant may have been invited as a guest to multiple customer environments. You are signing in with the same MFA each time, so why do you need to switch into each customer tenant and recreate the Partner Admin Link in each one?

When you accept an invitation, Entra creates a new objectId in the customer's tenant. (The User Principal Name for a guest ID includes #EXT#, e.g. first.last_partner.com#EXT#\@customer.com.)

The Partner Admin Link is between the tenantId.objectId and the partnerId as you can see in the JSON output above for the Azure CLI commands.

## Attestation

<span id="core-info"></span>
<span id="extended-info-with-assignments"></span>
<span id="assignment-info-for-another-object-id"></span>

[Self Attestation](https://gist.github.com/richeney/60f487bf788cfd52c89cfd7800d5adef#file-pal_attestation-md)
