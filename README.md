# Defender for Cloud, Private Endpoints, and Custom RBAC

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Defender for Cloud](https://img.shields.io/badge/Microsoft%20Defender%20for%20Cloud-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Key Vault](https://img.shields.io/badge/Azure%20Key%20Vault-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Private Link](https://img.shields.io/badge/Azure%20Private%20Link-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Azure Policy](https://img.shields.io/badge/Azure%20Policy-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![RBAC](https://img.shields.io/badge/Azure%20RBAC-0078D4?style=flat&logo=microsoftazure&logoColor=white)

## Table of Contents

- [Overview](#overview)
- [At a Glance](#at-a-glance)
- [Architecture](#architecture)
- [Environment](#environment)
- [Setup Steps](#setup-steps)
- [Locking Down Key Vault: Public Access to Private Endpoint](#locking-down-key-vault-public-access-to-private-endpoint)
- [CIS Benchmark Assignment and Remediation](#cis-benchmark-assignment-and-remediation)
- [Custom RBAC Role: Least Privilege for Security Review](#custom-rbac-role-least-privilege-for-security-review)
- [Key Takeaways](#key-takeaways)
- [Known Limitations](#known-limitations)
- [Screenshots](#screenshots)
- [Skills Demonstrated](#skills-demonstrated)
- [Tools & Technologies](#tools--technologies)

## Overview

This project builds out a small but realistic slice of a cloud security posture management (CSPM) program on Azure: a Key Vault that is fully unreachable from the public internet, a CIS benchmark assessment of the subscription with real remediation work against the findings, and a custom least-privilege RBAC role for anyone who needs to review security posture without being able to touch the secrets themselves.

The throughline is a question every security team eventually has to answer: *how do we prove a resource is actually private, and how do we let someone audit security findings without handing them the keys?* This repo answers both with working Azure resources, not just configuration intent.

These are not academic exercises. Network isolation for data-plane services like Key Vault is a baseline expectation in PCI-DSS, HIPAA, and most Zero Trust network architectures; a benchmark-driven compliance review is how most organizations operationalize a framework like CIS, NIST, or ISO 27001 rather than treating it as a one-time checklist; and a custom role that separates "can see this resource's configuration" from "can read what's inside it" is exactly the kind of least-privilege control an auditor or SOC2 assessor looks for when reviewing who has access to secrets management infrastructure.

## At a Glance

| | |
|---|---|
| **Cloud** | Microsoft Azure |
| **Core services** | Microsoft Defender for Cloud, Azure Key Vault, Private Endpoints, Private DNS, Azure Policy, Azure Monitor, Azure RBAC |
| **Region** | East US 2 |
| **Estimated cost** | ~$0.50 (same-day build and teardown; one Defender plan enabled under its 30-day free trial) |
| **Primary goal** | Prove private connectivity to a PaaS resource, assess the subscription against an industry benchmark, remediate real findings, and scope a custom RBAC role to least privilege |

## Architecture

![Architecture Diagram](diagrams/architecture-diagram.svg)

| Component | Purpose |
|---|---|
| `kv-defender-devin` | Key Vault with RBAC authorization and public network access disabled at creation |
| `vnet-defender-devin` (10.30.0.0/16) | Virtual network hosting the private endpoint subnet |
| `snet-privatelink` (10.30.1.0/24) | Subnet dedicated to the Key Vault's private endpoint |
| `pe-kv-defender-devin` | Private Endpoint giving the Key Vault a private IP (10.30.1.4) inside the VNet |
| `privatelink.vaultcore.azure.net` | Private DNS Zone resolving the vault's hostname to its private IP |
| `law-defender-devin` | Log Analytics workspace receiving Key Vault audit/metric logs |
| `ag-policy-alerts-devin` | Action Group used by the Activity Log Alert |
| CIS Azure Foundations v3.0.0 | Policy initiative assigned at subscription scope |
| `Security Reader - Defender and KeyVault Metadata` | Custom RBAC role, no DataActions |

## Environment

- Resource Group: `rg-defender-cloud-devin` (East US 2)
- All resources self-contained in a dedicated VNet, no dependencies on other labs/projects
- Subscription-scoped Microsoft Defender for Cloud (free foundational CSPM tier) plus one paid Defender plan (Key Vault, under its free trial)

## Setup Steps

1. **Resource group and Key Vault.** Created `rg-defender-cloud-devin`, then `kv-defender-devin` with `enableRbacAuthorization: true` and `--public-network-access Disabled` set at creation time (this cannot be bolted on cleanly after the fact without a brief window of public exposure).
2. **Network foundation.** Created `vnet-defender-devin` (10.30.0.0/16) with a dedicated `snet-privatelink` subnet (10.30.1.0/24) for the private endpoint.
3. **Private Endpoint.** Created `pe-kv-defender-devin`, connecting to the Key Vault via the `vault` group ID. Connection came up `Approved` automatically since the endpoint and vault are in the same tenant/subscription.
4. **Private DNS.** Created the `privatelink.vaultcore.azure.net` Private DNS Zone, linked it to the VNet (`link-defender-devin`), and created a DNS zone group on the private endpoint, which auto-generated the A record mapping `kv-defender-devin.privatelink.vaultcore.azure.net` to the private IP `10.30.1.4`.
5. **Microsoft Defender for Cloud baseline.** Confirmed the subscription's free foundational CSPM tier was active. With every resource from prior projects already torn down, the subscription genuinely had **zero assessed resources** at this point, which the Portal reports honestly rather than showing a default score.
6. **CIS Azure Foundations Benchmark v3.0.0.** Looked up the current built-in policy initiative (`az policy set-definition list`, filtered on "CIS") rather than assuming a version, and assigned it at subscription scope with a system-assigned managed identity (required for the initiative's `DeployIfNotExists` policies).
7. **Remediation.** Of the resulting non-compliant findings, resolved five concretely (see [CIS Benchmark Assignment and Remediation](#cis-benchmark-assignment-and-remediation) below) and deliberately left seven Defender-plan findings unresolved as an accepted-risk decision to control cost.
8. **Custom RBAC role.** Authored and registered a custom role scoped to read-only Defender for Cloud and Key Vault metadata access, with no `DataActions`, then assigned it to my own account at the resource group scope to prove it's actually usable.

## Locking Down Key Vault: Public Access to Private Endpoint

The vault was created with `publicNetworkAccess: Disabled` from the start. That single setting, paired with the private endpoint, means the only network path to `kv-defender-devin` is through `snet-privatelink` inside `vnet-defender-devin` — there is no public endpoint to scan, brute-force, or accidentally leave open.

The DNS side matters just as much as the networking side here: without the Private DNS Zone and its VNet link, anything resolving `kv-defender-devin.vault.azure.net` from inside the VNet would still get Azure's public IP (and then fail to connect, since public access is disabled) rather than the private IP. The zone group on the private endpoint closes that gap automatically by writing the A record that redirects resolution to `10.30.1.4` for anything using that private DNS zone.

<p align="center">
  <img src="screenshots/02-private-endpoint.png" alt="Private Endpoint overview showing Approved connection state" width="47%">
  &nbsp;
  <img src="screenshots/05-kv-public-access-disabled.png" alt="Key Vault networking tab with public access disabled" width="47%">
</p>
<p align="center"><em>Left: the private endpoint's connection to the vault, approved automatically. Right: the vault's own networking configuration confirming public access is off.</em></p>

## CIS Benchmark Assignment and Remediation

Assigning the CIS Azure Foundations Benchmark v3.0.0 initiative and running `az policy state trigger-scan` surfaced 12 non-compliant findings across the subscription:

| Finding | Scope | Action Taken |
|---|---|---|
| Key vaults should have deletion protection enabled | `kv-defender-devin` | Enabled purge protection (`az keyvault update --enable-purge-protection true`) |
| Resource logs in Key Vault should be enabled | `kv-defender-devin` | Created `law-defender-devin` and wired up diagnostic settings (AuditEvent logs + AllMetrics) |
| Email notification for high severity alerts should be enabled | Subscription | Configured a Defender for Cloud security contact (`az security contact create`), notifying the Owner role on High-severity alerts |
| Activity Log Alert should exist for Policy Assignment write operations | Subscription | Created an Action Group and an Activity Log Alert matching the policy's exact required condition (`category=Administrative`, `operationName=Microsoft.Authorization/policyAssignments/write`) |
| Microsoft Defender for Key Vault should be enabled | Subscription | Enabled the Defender for Key Vault plan (`az security pricing create`), currently inside its 30-day free trial |
| Seven Defender-for-X plans (App Service, servers, SQL on machines, Cosmos DB, open-source relational databases, Resource Manager, Containers) | Subscription | **Deliberately not remediated** — none of these resource types exist in this subscription, and enabling the plans anyway would add ongoing cost with nothing to protect. Documented here as a risk-accepted finding rather than silently ignored. |

After remediation, the compliance blade showed the same non-compliant-by-design seven findings and nothing else — confirming both Key Vault-scoped fixes and both subscription-scoped fixes (email notification, activity log alert) were picked up correctly, after accounting for Azure Policy's normal evaluation lag (compliance state can take 15–30+ minutes to refresh even after an on-demand `trigger-scan`).

This mirrors how CSPM actually works in enterprise environments: nobody remediates 100% of findings. The real skill is triaging which findings are worth fixing, which are false-positive-adjacent for your environment, and documenting the "won't fix" ones with a reason — not pretending a scorecard of all-green is realistic or even desirable when it comes at unnecessary cost.

<p align="center">
  <img src="screenshots/09-cis-policy-compliance.png" alt="CIS Azure Foundations v3.0.0 compliance blade showing 7 of 72 controls non-compliant by design" width="70%">
</p>
<p align="center"><em>7 non-compliant controls out of 72, all tracing back to the Defender plans this build intentionally left disabled.</em></p>

## Custom RBAC Role: Least Privilege for Security Review

A common enterprise need: let a security analyst or auditor review Defender for Cloud findings and confirm a Key Vault's network configuration, without giving them the ability to read a single secret, key, or certificate. Built-in roles don't split this cleanly — `Key Vault Reader` and `Security Reader` exist, but combining exactly the right scope without over-granting takes a custom role.

`Security Reader - Defender and KeyVault Metadata` grants:

```json
{
  "Actions": [
    "Microsoft.Security/*/read",
    "Microsoft.KeyVault/vaults/read",
    "Microsoft.KeyVault/vaults/privateEndpointConnections/read",
    "Microsoft.KeyVault/locations/*/read",
    "Microsoft.Insights/diagnosticSettings/read",
    "Microsoft.Insights/activityLogAlerts/read",
    "Microsoft.Resources/subscriptions/resourceGroups/read"
  ],
  "DataActions": []
}
```

The `DataActions` array is empty on purpose. Because `kv-defender-devin` uses RBAC authorization, access to actual secret/key/certificate *contents* is controlled entirely through `DataActions` — a role with none, no matter how broad its `Actions` list, cannot retrieve a single value from the vault. `Microsoft.KeyVault/vaults/read` only returns the vault's control-plane properties (name, network rules, SKU), which is a materially different permission from reading what's stored inside it.

The role was registered at subscription scope but constrained to `rg-defender-cloud-devin` via `AssignableScopes`, then assigned to my own account to confirm it resolves and appears correctly in the Portal's IAM blade — not just that the JSON was accepted by the API.

<p align="center">
  <img src="screenshots/10-custom-rbac-role.png" alt="Custom RBAC role permissions panel showing 106 scoped read-only permissions" width="70%">
</p>
<p align="center"><em>The custom role in the Portal's IAM blade, labeled CustomRole and scoped to 106 read-only permissions — compared to the 1,153 permissions on the built-in Security Reader role it was designed to replace for this use case.</em></p>

## Key Takeaways

- Azure Key Vault's `enableRbacAuthorization` and `publicNetworkAccess` flags are best set at creation; some configurations invite a window of exposure if bolted on after the fact.
- A Private Endpoint alone doesn't fully isolate a PaaS resource — the Private DNS Zone, its VNet link, and the endpoint's DNS zone group all have to be correct together, or DNS resolution silently falls back to the public hostname.
- Azure Policy's compliance evaluation has real, variable lag (minutes, sometimes longer) even when manually triggered — don't mistake a stale "non-compliant" read immediately after a fix for a failed remediation.
- Not every CSPM finding should be remediated. Documenting an accepted-risk decision (and why) is a legitimate, expected part of a security program, not a gap.
- Custom RBAC roles that split control-plane visibility from data-plane access are one of the more practical ways to implement least privilege against a resource like Key Vault that otherwise bundles "can see it exists" and "can read the secret" too closely together in the built-in roles.

## Known Limitations

- **Purge protection is irreversible.** Enabling it on `kv-defender-devin` (required to satisfy the CIS deletion-protection control) means the vault cannot be purged on demand — tearing down the resource group will soft-delete it, and it will remain in a recoverable, non-billable "soft-deleted" state for 90 days before Azure purges it automatically. The vault name stays reserved for that window.
- **Seven Defender plan findings are intentionally unresolved**, as an accepted-risk/cost decision rather than a technical limitation (see [CIS Benchmark Assignment and Remediation](#cis-benchmark-assignment-and-remediation)).
- **Secure Score never reached an "after" snapshot during this build, and that turned into its own finding.** The "before" state was a subscription with zero assessed resources (every prior project's resources had already been torn down), not a representative baseline. After all five remediations were confirmed both by direct CLI evidence and by the CIS Azure Policy initiative showing them compliant, Microsoft Defender for Cloud's own native recommendation engine (`az security assessment list`) still reported the same five items as `Unhealthy`, and `az security secure-scores list` returned empty entirely. This is a real, observed split between two separate Azure assessment pipelines: the generic Azure Policy compliance engine (fast, confirmed within ~30 minutes) and Defender for Cloud's own recommendations/Secure Score engine (which Microsoft's documentation notes can take substantially longer, in some cases many hours, to reflect a configuration change). Rather than wait out an unpredictable window, this is documented here as the finding it is: being compliant and being *scored* as compliant are not the same moment in Azure, and a security program needs to know which signal it's actually reading before declaring something fixed.
- **No live DNS resolution test from inside the VNet.** This project didn't deploy a VM into `snet-privatelink` to run `nslookup` and directly observe the private IP resolution in action; private connectivity is instead evidenced by the Private Endpoint's `Approved` connection state and the DNS zone group's auto-generated A record pointing at the correct private IP.

## Screenshots

The highlights above are embedded inline; the complete set of 11 is in [`screenshots/`](screenshots/) and indexed below.

| # | File | Shows |
|---|---|---|
| 01 | `01-secure-score-before.png` | Defender for Cloud Overview, 0 assessed resources, before any resources existed in this build |
| 02 | `02-private-endpoint.png` | Private Endpoint overview, connection state Approved |
| 03 | `03-private-dns-record.png` | Private DNS Zone A record detail, `kv-defender-devin` → `10.30.1.4` |
| 04 | `04-kv-diagnostic-settings.png` | Key Vault diagnostic settings wired to Log Analytics |
| 05 | `05-kv-public-access-disabled.png` | Key Vault Networking tab, public access disabled |
| 06 | `06-email-notifications.png` | Defender for Cloud email notification settings |
| 07 | `07-activity-log-alert.png` | Activity Log Alert rule for Policy Assignment write operations |
| 08 | `08-defender-for-keyvault-plan.png` | Defender Plans Coverage dashboard, Key Vault at 100% |
| 09 | `09-cis-policy-compliance.png` | CIS Azure Foundations v3.0.0 compliance blade |
| 10 | `10-custom-rbac-role.png` | Custom RBAC role permissions panel |
| 11 | `11-custom-rbac-assignment.png` | Custom RBAC role assignment confirmed in IAM |

A Secure Score "after" screenshot is intentionally not included — see [Known Limitations](#known-limitations) for why.

## Skills Demonstrated

- Designing private connectivity for a PaaS resource end-to-end (VNet, subnet, private endpoint, private DNS zone, VNet link, DNS zone group)
- Assigning and interpreting an industry-standard compliance benchmark (CIS Azure Foundations) via Azure Policy
- Triage and remediation of real CSPM findings, including recognizing which findings are worth accepting as risk
- Authoring a custom Azure RBAC role with a deliberate control-plane/data-plane permission split
- Diagnosing Azure CLI/Cloud Shell authentication and token-lag quirks without losing track of the underlying task
- Documenting a security build accurately, including its intentional gaps, rather than overstating completeness

## Tools & Technologies

Microsoft Azure, Microsoft Defender for Cloud, Azure Key Vault, Azure Private Link, Azure Private DNS, Azure Policy, Azure Monitor (Activity Log Alerts, Action Groups), Azure Log Analytics, Azure RBAC, Azure CLI, Azure Cloud Shell, Git, GitHub
