---
title: "Overview"
date: 2025-10-10
author: [ "Richard Cheney" ]
description: "There are a number of scenarios where you may not have eligible permanent access, and your recognition is being understated. We'll look at creating a new service principal purely for recognition purposes."
draft: false
weight: 10
menu:
  side:
    parent: pal-resource
    identifier: pal-resource-overview
series:
  - pal-resource
---

## Introduction

There are certain scenarios where the partner has had influence on a set of resources, say a specific subscription, but the customer does not need the partner to have ongoing access. Example scenarios:

- Consultative engagements (e.g. advisories) where contributor access was never required
- Proof of value pilot deployments which have been subsequently handed over to the customer team
- Highly secured production environments that only permit contributor access for workload identities, i.e. those used in CI/CD deployment pipelines

So, how do you get recognition when you don't have ongoing access from, say, a managed service? Historically these scenarios may have been recognised by a mechanism called Digital Partner of Record but DPOR had its own limitations and has been retired.

In this section we will use a dedicated service principal that purely exists to "PAL tag" specific environments so that the partner receives the correct level of recognition.

The commands in this section use a Bash environment which includes both the Azure CLI and jq. (The [Cloud Shell](https://shell.azure.com) has both preinstalled.)

{{< flash >}}
The section has two key steps that require certain permissions:

1. **[Create a service principal and partner admin link](/pal/resource/create/)**

    By default, standard users can create service principals. Guest IDs cannot.

    Standard users may not be able to create service principals if the [_Users can register applications_](https://entra.microsoft.com/#view/Microsoft_AAD_UsersAndTenants/UserManagementMenuBlade/~/UserSettings/menuId/) setting has been toggled to no.

    Either way, the Application Administrator or Application Developer roles in Entra allow service principal creation.

2. **[Create RBAC role assignments for the service principal](/pal/resource/tag/#create-rbac-role-assignments-for-the-service-principal)**

    A privileged role is required to create RBAC role assignments, e.g.:

    - Owner
    - User Access Administrator
    - Role Based Access Control Administrator

{{< /flash >}}
{{< flash "tip" >}}
The two steps do not have to be run by the same person. If someone else has already created a service principal for PAL tagging then you can skip straight to:

- [viewing the service principal(s)](/pal/resource/tag/#viewing-dedicated-pal-service-principals)
- [creating the RBAC role assignments](/pal/resource/tag/#create-rbac-role-assignments-for-the-service-principal)
{{< /flash >}}
