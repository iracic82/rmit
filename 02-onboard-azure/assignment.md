---
slug: onboard-azure
type: challenge
title: Onboard Azure to Infoblox Platform
teaser: Create a Cloud Discovery Job to import Azure infrastructure into Infoblox Universal
  Asset Insights
notes:
- type: text
  contents: |-
    ## Onboard Azure to Infoblox

    Now that your Azure infrastructure is deployed, you'll connect it to the **Infoblox Platform** using **Cloud Discovery**.

    This will:
    - Register your Azure credentials with Infoblox
    - Create a **Cloud Discovery Job** that scans your Azure subscription
    - Import VNets, subnets, VMs, NSGs, and more into **Universal Asset Insights**
tabs:
- title: Shell
  type: terminal
  hostname: shell
- title: Editor
  type: code
  hostname: shell
  path: /root/lab/azure-rmit/terraform
- title: Azure Portal
  type: browser
  hostname: azure
- title: Infoblox Portal
  type: browser
  hostname: infoblox
difficulty: ""
timelimit: 0
enhanced_loading: null
---
# Onboard Azure to Infoblox Platform

In this challenge you will onboard your Azure subscription to the **Infoblox Platform** by creating a **Cloud Discovery Job**. This connects your deployed infrastructure to **Universal Asset Insights (UAI3)**, giving you full visibility into your cloud resources.

## What Cloud Discovery Does

| Step | Action |
|------|--------|
| 1 | Registers your Azure credentials (Service Principal) with Infoblox |
| 2 | Creates a Cloud Discovery provider configuration |
| 3 | Scans your Azure subscription for VNets, subnets, VMs, NSGs, PIPs, and more |
| 4 | Imports discovered resources into Universal Asset Insights |
| 5 | Syncs DNS records to the Infoblox DNS view |

---

## 1) Review the Discovery Script
===

Switch to the **Editor** tab and open `scripts/deploy_azure_discovery.py`. This script:

- **Logs in** to the Infoblox CSP API and switches to your sandbox account
- **Registers Azure credentials** (Service Principal) as a cloud credential in Infoblox
- **Fetches the Cloud Credential ID** (with retry/backoff - credentials take time to propagate)
- **Fetches the DNS View ID** from the Infoblox DDI API
- **Injects variables** into `azure_payload_template.json` to build the discovery job payload
- **Submits the Cloud Discovery Job** via the `/api/cloud_discovery/v2/providers` API

Also review `scripts/azure_payload_template.json` which defines the Azure resource categories to discover:

| Category | Resources |
|----------|-----------|
| Security | NSGs |
| Networking | Public IPs, NICs, NIC IP Configs, NAT Gateways, VPN Gateways, Route Tables, VNet Gateways, Private Link, Private Endpoints, Firewalls, Virtual WANs, Virtual Hubs |
| Load Balancers | Network Load Balancers |
| Compute | Tenants, Management Groups, Metrics |
| Storage | Storage Accounts, Storage Containers |

---

## 2) Run the Azure Discovery Script
===

Switch to the **Shell** tab. Navigate to the scripts directory and run the discovery script:

```run
cd /root/lab/azure-rmit/terraform/scripts && python3 deploy_azure_discovery.py
```

The script will:
1. Log in and switch to your sandbox account
2. Register your Azure Service Principal credentials
3. Wait for the Cloud Credential to propagate (up to 2 minutes)
4. Fetch the DNS View ID
5. Build and submit the discovery job payload

> [!NOTE]
> The Cloud Credential may take up to 2 minutes to appear after registration. The script automatically retries every 10 seconds.

You should see output confirming each step, ending with the discovery job submission response.

---

## 3) Verify in Infoblox Portal
===

Switch to the **Infoblox Portal** tab. If you're not already logged in, use your Infoblox credentials and switch to your sandbox account.

**Your Sandbox ID**
```
[[ Instruqt-Var key="Sandbox_ID" hostname="shell" ]]
```

Navigate to **Cloud Discovery** in the Infoblox Portal and verify:

- A discovery provider named `azure_discovery_rmit` exists
- The status shows as **Enabled**
- The Azure Subscription ID matches your lab subscription

---

## 4) Monitor Discovery Progress
===

After a few minutes, the Cloud Discovery job will begin scanning your Azure subscription. Navigate to **Universal Asset Insights** in the Infoblox Portal to see discovered resources.

You should see your infrastructure being imported:

| Resource Type | Expected Resources |
|---------------|-------------------|
| Virtual Networks | RMIT-VNet1, RMIT-VNet2 |
| Subnets | RMIT-VNet1-Subnet, RMIT-VNet2-Subnet |
| Virtual Machines | RMIT-Web1, RMIT-Web2 |
| Network Security Groups | RMIT-VNet1-nsg, RMIT-VNet2-nsg |
| Public IPs | RMIT-Web1-pip, RMIT-Web2-pip |
| Network Interfaces | RMIT-Web1-nic, RMIT-Web2-nic |

> [!NOTE]
> The initial discovery scan may take 5-15 minutes to complete. The sync interval is set to 15 minutes for ongoing synchronization.

---

## 5) Explore Asset Insights
===

Once discovery completes, explore the **Universal Asset Insights** dashboard:

- **Cloud Assets** — View all discovered Azure resources with metadata
- **Network View** — See VNets, subnets, and IP allocations
- **DNS Sync** — Verify that DNS records are synchronized to the Infoblox DNS view

This gives you a single pane of glass for managing your Azure infrastructure alongside your on-premises resources through the Infoblox Platform.

---
