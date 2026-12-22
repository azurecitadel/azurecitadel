---
title: "How does PAL work?"
description: "Learn about Partner Admin Link, why it's important, how it works, and your options."
draft: false
weight: 10
layout: series
menu:
  side:
    parent: pal
    identifier: pal-how
series:
  - pal-how
aliases:
  - /pal/theory
---

## Introduction

The key recommendations are in the blue boxes on these theory pages, plus additional information if you need more explanation. After this section you will find common ways to configure PAL - for users, for service principals, and via Azure Lighthouse - and finally an FAQ.

<!-- SERIES_PAGES -->

<span id="in-brief"></span>
<span id="what-is-partner-admin-link"></span>
<span id="what-about-cloud-solutions-provider"></span>

- [PAL essentials](/pal/how/essentials/)

<span id="what-do-you-mean-by-eligible-security-principal"></span>
<span id="users-and-guests"></span>
<span id="service-principals-and-managed-identities"></span>
<span id="what-is-the-partner-id"></span>
<span id="why-are-service-principals-recommended"></span>
<span id="how-do-you-actually-create-a-partner-admin-link"></span>
<span id="users-and-guests-1"></span>
<span id="service-principals"></span>
<span id="via-azure-lighthouse"></span>

- [Partner IDs and identities](/pal/how/identities/)

<span id="which-azure-rbac-roles-are-eligible"></span>
<span id="does-privileged-identity-management-have-an-impact"></span>
<span id="does-it-matter-about-where-and-when-the-rbac-role-assignments-are-created"></span>

- [RBAC, scope and PIM](/pal/how/rbac/)

<span id="support-request-contributor"></span>

- [Support Request Contributor](/pal/how/support-request-contributor/)

## Next

A reminder of the general recommendations for PAL

- Include [roles eligible for partner earned credit](https://docs.microsoft.com/partner-center/azure-roles-perms-pec) (PEC)
- Link all admins as part of your standard procedures
- [Link service principals](https://docs.microsoft.com/azure/lighthouse/how-to/partner-earned-credit)
- For traditional access, [link in all customer contexts](https://docs.microsoft.com/azure/cost-management-billing/manage/link-partner-id#frequently-asked-questions), even for guest IDs
- For Azure Lighthouse, link in the service provider's home tenant

OK, that is the core of the theory around Partner Admin Link. Hopefully it will have answered most of your questions about how it all hangs together. You will find a link to the official FAQ plus any additional questions that we receive. Next up is how to configure Partner Admin Link for [users](/pal/identity/users/).
