---
title: "PAL Tagging"
date: 2025-10-10
author: [ "Richard Cheney" ]
draft: false
weight: 30
menu:
  side:
    parent: pal-resource
    identifier: pal-tag
series:
  - pal-resource
tabs:
  - service-principal
force_tabs: true
aliases:
  - /pal/tag
  - /pal/tagging
  - /pal/dedicated
---

<span id="introduction"></span>

[Overview](/pal/resource/overview/)

<span id="create-a-service-principal-and-pal"></span>
<span id="set-variables"></span>
<span id="create-the-service-principal"></span>
<span id="create-the-partner-admin-link"></span>
<span id="reduce-the-attack-surface"></span>

[Creating a PAL service principal](/pal/resource/create/)

## Viewing dedicated PAL service principals

I will assume that all of the service principal display names start with "_PAL_ ".

{{< modes >}}
{{< mode title="Portal" >}}

### Viewing app registrations

1. View app registrations in the [Azure Portal](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps) or [Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade/quickStartType~/null/sourceType/Microsoft_AAD_IAM).
1. If you are an owner then the service principals, app reg should show up in Owned Applications.

    ![List of app registrations in Azure Portal showing the Owned applications tab selected, with a PAL service principal named "PAL (Partner Admin Link) for Microsoft" visible in the list](/pal/images/appreg-owned.png)

1. Switch to _All applications_ and filter on "PAL" or "Partner Admin Link".

    This will also list any service principals where you aren't owner.

1. Selected your PAL app registration

    The Overview pane will have a link to its service principal with the _Managed application in local directory_ in the Essentials.

    ![Overview page of an app registration in Azure Portal showing the 'Managed application in local directory' link in the Essentials section that navigates to the corresponding service principal in Enterprise Apps](/pal/images/appreg-linktosp.png)

    The link would take you straight to the service principal in Enterprise Apps, as also shown below. This where you will find the service principal's object ID.

1. View the Certificates and secrets

    Confirm that there are no certs, secrets, or federated credentials.

    ![Azure portal showing the Certificates and secrets page for an app registration with empty sections for Certificates, Client secrets, and Federated credentials, confirming no authentication credentials are configured](/pal/images/paltag-nosecret.png)

### Viewing enterprise apps

1. View enterprise apps in the [Azure Portal](https://portal.azure.com/#view/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/~/AppAppsPreview/menuId~/null) or [Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/~/AppAppsPreview).
1. By default it will be filtered to _Application type == **Enterprise Applications**_. Remove this filter.
1. Filter on "PAL" or "Partner Admin Link"

    ![Filtered list of enterprise applications in Azure Portal showing search results for "PAL" with a service principal named "PAL (Partner Admin Link) for Microsoft" displayed in the results](/pal/images/serviceprincipal-filteredlist.png)

1. Select the correct service principal.

    ![Overview page of a service principal in Azure Portal Enterprise Apps showing the Object ID field highlighted with a copy button, allowing users to easily copy the service principal's unique identifier for use in role assignments and other administrative tasks](/pal/images/serviceprincipal-copyobjectid.png)

    You can copy the Object ID straight from this page.

{{< /mode >}}
{{< mode title="Azure CLI" >}}

### List your PAL service principals

1. List the service principals

    ```bash
    az ad sp list --filter "startswith(displayName,'PAL') and servicePrincipalType  eq 'Application'" --query "[].{DisplayName:displayName, AppId:appId, ObjectId:id}" --output table
    ```

    {{< output >}}

```text
DisplayName                                 AppId                                 ObjectId
------------------------------------------  ------------------------------------  ------------------------------------
PAL (Partner Admin Link) for Azure Citadel  a8e4a6e3-220e-4ab8-b705-539d3f08ab0b  00755c50-b896-4f05-a214-c816a22726ed
```

{{< /output >}}

{{< /mode >}}
{{< /modes >}}

## Create RBAC role assignments for the service principal

The recognition in Partner Admin Link is based on the RBAC role assignment scope points, and only applies to role assignments with a [PEC eligible role](https://learn.microsoft.com/partner-center/billing/azure-roles-perms-pec). These examples use [Support Request Contributor](/pal/how/support-request-contributor/).

Remember, a privileged role is required to create RBAC role assignments, e.g.:

- Owner
- User Access Administrator
- Role Based Access Control Administrator

{{< flash "danger">}}
Recognition will associate the resource telemetry for all resources below the role assignment scope points.

Only assign roles to scope points that define the set of resources where the partner deserves recognition for their influence.
{{< /flash >}}

Note that the telemetry is always collected for Azure billing purposes. No new telemetry is collected, it is just associated with the partner ID. The association solely indicates the positive influence that the partner has in the customer account. The partner does not have access to the telemetry itself except for a highly aggregated and anonymized number for the customer.

Please reference the official statements from Microsoft in the [Frequently asked questions about a PAL association](https://learn.microsoft.com/partner-center/membership/link-partner-id-for-azure-performance-pal-dpor#frequently-asked-questions-about-a-pal-association) section.

{{< modes >}}
{{< mode title="Portal" >}}
You can create the role assignments in the Azure Portal. Here is one way to do so:

1. Open [Resource Manager](https://portal.azure.com/#view/HubsExtension/ServiceMenuBlade/~/overview/extension/Microsoft_Azure_Resources/menuId/ResourceManager/itemId/managementgroupbrowse)
1. Click on Organization
1. Select [Management Group](https://portal.azure.com/#view/HubsExtension/ServiceMenuBlade/~/managementgroupbrowse/extension/Microsoft_Azure_Resources/menuId/ResourceManager/itemId/managementgroupbrowse) or [Subscriptions](https://portal.azure.com/#view/HubsExtension/ServiceMenuBlade/~/subscriptions/extension/Microsoft_Azure_Resources/menuId/ResourceManager/itemId/managementgroupbrowse).
1. Select your scope point.
1. Click on _Access control (IAM)_ in the blade
1. Click on **+ Add** > **Add role assignment**
1. Select the _Support Request Contributor_ role, and click Next
1. Click on _+ Select members_, search for ***PAL*** and select the service principal
1. Click on **Review + assign** and validate the assignment details
1. Click on **Review + assign** again to create the RBAC role assignment

Repeat the process for other scope points if required.
{{< /mode >}}
{{< mode title="Azure CLI">}}

### Set the object ID

1. Set the object ID.

    The section above shows how to [list the service principals](#viewing-dedicated-pal-service-principals). Copy the object ID from here.

    ```bash
    objectId="<objectId>"
    ```

    Or if you are following straight from the [previous commands](/pal/resource/create/) and the appId variable is still set then you can run this command.

    ```bash
    objectId=$(az ad sp show --id $appId --query id -otsv)
    ```

### Subscription example

1. Create an assignment for the current subscription.

    ```bash
    scope="/subscriptions/$(az account show --query id -otsv)"
    role="Support Request Contributor"
    az role assignment create --role "$role" --scope "$scope" --assignee-object-id "$objectId" --assignee-principal-type "ServicePrincipal"
    ```

    The scope point can be the resourceId for a subscription, resource group or individual resource.

    The scope may also be set to a management group's resourceId, in which case it will include all subscriptions underneath that management group.

### Multiple subscriptions

This example creates the role assignment at all subscriptions within the service principal's tenant based on your access.

1. Create multiple assignments

    ```bash
    tenantId=$(az account show --query tenantId -otsv)
    role="Support Request Contributor"
    upn=$(az ad signed-in-user show --query userPrincipalName -otsv)

    subscriptionIds=$(az account list --refresh --only-show-errors --query "[?tenantId == '"${tenantId}"' && user.name == '"${upn}"'].id" -otsv)

    for subscriptionId in $subscriptionIds
    do az role assignment create --role "$role" --scope "/subscriptions/${subscriptionId}" --assignee-object-id "$objectId" --assignee-principal-type "ServicePrincipal"
    done
    ```

{{< /mode >}}
{{< /modes >}}

## Attestation

<span id="core-info"></span>
<span id="extended-info-with-assignments"></span>
<span id="assignment-info-for-another-object-id"></span>

{{< flash "tip" >}}
Note that you can no longer authenticate as the service principal so the [Assignment info for another object id](https://gist.github.com/richeney/60f487bf788cfd52c89cfd7800d5adef#file-pal_attestation-md) is the only script option that makes sense.
{{< /flash >}}

[Self Attestation](https://gist.github.com/richeney/60f487bf788cfd52c89cfd7800d5adef#file-pal_attestation-md)
