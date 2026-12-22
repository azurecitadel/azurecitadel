---
title: "Creating a PAL service principal"
date: 2025-10-10
author: [ "Richard Cheney" ]
draft: false
weight: 20
menu:
  side:
    parent: pal-resource
    identifier: pal-resource-create
series:
  - pal-resource
---

## Create a service principal and PAL

### Set variables

1. Set a partner name variable.

    The name will be used in the display name for the service principal in case there are multiple partners working in the customer account.

    ```bash
    partnerName="<partnername>"
    ```

1. Set a partner ID variable.

    Remember to use the location-based partner ID.

    ```bash
    partnerId="<partnerId>"
    ```

### Create the service principal

1. Create the service principal

    ```bash
    displayName="PAL (Partner Admin Link) for ${partnerName}"
    json=$(az ad sp create-for-rbac --display-name "$displayName" --output json)
    appId=$(jq -r '.appId' <<< $json)
    secret=$(jq -r '.password' <<< $json)
    tenantId=$(jq -r '.tenant' <<< $json)
    az ad sp show --id $appId --output jsonc
    ```

    {{< details "Click to expand" >}}

{{< output "Example output from an `az ad sp show` command." >}}

```json
{
  "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#servicePrincipals/$entity",
  "accountEnabled": true,
  "addIns": [],
  "alternativeNames": [],
  "appDescription": null,
  "appDisplayName": "PAL (Partner Admin Link) for Azure Citadel",
  "appId": "5d1613d5-3cf5-48c0-a229-d0152ab4b8d0",
  "appOwnerOrganizationId": "ac40fc60-2717-4051-a567-c0cd948f0ac9",
  "appRoleAssignmentRequired": false,
  "appRoles": [],
  "applicationTemplateId": null,
  "createdDateTime": "2026-01-16T11:37:19Z",
  "deletedDateTime": null,
  "description": null,
  "disabledByMicrosoftStatus": null,
  "displayName": "PAL (Partner Admin Link) for Azure Citadel",
  "homepage": null,
  "id": "d358ac16-e877-4080-8b99-a67500701366",
  "info": {
    "logoUrl": null,
    "marketingUrl": null,
    "privacyStatementUrl": null,
    "supportUrl": null,
    "termsOfServiceUrl": null
  },
  "keyCredentials": [],
  "loginUrl": null,
  "logoutUrl": null,
  "notes": null,
  "notificationEmailAddresses": [],
  "oauth2PermissionScopes": [],
  "passwordCredentials": [],
  "preferredSingleSignOnMode": null,
  "preferredTokenSigningKeyThumbprint": null,
  "replyUrls": [],
  "resourceSpecificApplicationPermissions": [],
  "samlSingleSignOnSettings": null,
  "servicePrincipalNames": [
    "0752ad1e-497b-4338-93f1-622265ee96d6"
  ],
  "servicePrincipalType": "Application",
  "signInAudience": "AzureADMyOrg",
  "tags": [],
  "tokenEncryptionKeyId": null,
  "verifiedPublisher": {
    "addedDateTime": null,
    "displayName": null,
    "verifiedPublisherId": null
  }
}
```

{{< /output >}}
{{< /details >}}

    By default, the service principal will have no RBAC role assignments.

1. Add yourself as the owner

    ```bash
    myObjectId=$(az ad signed-in-user show --query id -otsv)
    az ad app owner add --id $appId --owner-object-id $myObjectId
    az ad app owner list --id $appId
    ```

    You can also add owners in the portal.

    {{< output >}}

```json
[
  {
    "@odata.type": "#microsoft.graph.user",
    "businessPhones": [
      "425-555-0100"
    ],
    "displayName": "John Doe",
    "givenName": "John",
    "id": "74afa9e2-d243-414b-bab2-db8dd242827f",
    "jobTitle": null,
    "mail": "john.doe@mydomain.onmicrosoft.com",
    "mobilePhone": "425-555-0101",
    "officeLocation": null,
    "preferredLanguage": "en",
    "surname": "Doe",
    "userPrincipalName": "john.doe@mydomain.onmicrosoft.com"
  }
]
```

{{< /output >}}

### Create the partner admin link

{{< flash >}}
This section uses the REST API to get the service principal's token and create the link. This is a little quicker than authenticating as the service principal using az login and then having to do so again when reverting back to your user ID.
{{< /flash >}}

1. Get the token

    ```bash
    uri="https://login.microsoftonline.com/${tenantId}/oauth2/v2.0/token"
    data="grant_type=client_credentials&client_id=${appId}&client_secret=${secret}&scope=https://management.azure.com/.default"
    token=$(curl --silent --request POST --header "Content-Type: application/x-www-form-urlencoded" --data "$data" "$uri" | jq -r '.access_token')
    [[ -n "$token" ]] && cut -d. -f2 <<< $token | base64 --decode 2>/dev/null | jq '{aud, iss, tid, appid}' || echo "Error getting the token."
    ```

    {{< output >}}

```json
{
  "aud": "https://management.azure.com",
  "iss": "https://sts.windows.net/ac40fc60-2717-4051-a567-c0cd948f0ac9/",
  "tid": "ac40fc60-2717-4051-a567-c0cd948f0ac9",
  "appid": "5d1613d5-3cf5-48c0-a229-d0152ab4b8d0"
}
```

{{< /output >}}

1. Create the Partner Admin Link

    ```bash
    uri="https://management.azure.com/providers/microsoft.managementpartner/partners/${partnerId}?api-version=2018-02-01"
    data='{"partnerId": "'${partnerId}'"}'
    curl --silent --request PUT --header "Authorization: Bearer ${token}" --header "Content-Type: application/json" --data "$data" "$uri" | jq .
    ```

    {{< output >}}

```json
{
  "id": "/providers/microsoft.managementpartner/partners/994867",
  "type": "Microsoft.ManagementPartner/partners",
  "name": "314159",
  "etag": 1,
  "properties": {
    "partnerId": "314159",
    "partnerName": "Azure Citadel",
    "tenantId": "ac40fc60-2717-4051-a567-c0cd948f0ac9",
    "objectId": "2ee63cf0-5219-42bd-b42f-a547de2be218",
    "version": 1,
    "updatedTime": "2026-01-16T13:56:59.6112004Z",
    "createdTime": "2026-01-16T13:56:59.6112004Z",
    "state": "Active"
  }
}
```

{{< /output >}}

    {{< details "Additional commands">}}

Show the partner admin link.

```bash
curl --silent --request GET --header "Authorization: Bearer ${token}" --header "Content-Type: application/json" "$uri" | jq .
```

Delete the partner admin link.

```bash
curl --silent --request DELETE --header "Authorization: Bearer ${token}" --header "Content-Type: application/json" "$uri" | jq .
```

{{< /details >}}

### Reduce the attack surface

{{< flash "tip">}}
You may remove the secret once the Partner Admin Link has been successfully created.

Removing the secret addresses potential security concerns and also removes the need to rotate secrets ahead of expiry dates.
{{< /flash >}}

1. Delete the secret

    ```bash
    keyId=$(az ad app credential list --id $appId --query "[?displayName == 'rbac']|[0].keyId" -otsv)
    az ad app credential delete --id $appId --key-id $keyId
    ```

    The command has no output, but you will see that there is no secret in the Azure Portal when viewing.

    Note that you will no longer be able to display the Partner Admin Link as you can no longer authenticate as the service principal.

The service principal is now ready for use. At the moment there will be no recognition associated with it, but in the [next step](/pal/resource/tag/#create-rbac-role-assignments-for-the-service-principal) that will changed as RBAC role assignments are created for it.
