---
slug: deploy-infrastructure
type: challenge
title: Deploy Azure Infrastructure with Terraform
teaser: Deploy multi-VNet infrastructure with Linux VMs, Docker web apps, and Azure
  Private DNS using Terraform
notes:
- type: text
  contents: |-
    ## Welcome to the RMIT POC Playground

    Your Infoblox Cloud Services Portal environment is being provisioned.

    Once ready, you'll use **Terraform** to deploy:
    - **2 Virtual Networks** with Linux VMs running Docker web applications
    - **Azure Private DNS zone** with A records for service discovery
    - **Modular infrastructure** that you can extend

    You will run all Terraform commands yourself!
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
# Deploy Azure Infrastructure with Terraform

Welcome to the **RMIT POC Playground**. In this challenge you will deploy a multi-VNet environment using modular Terraform code.

## Architecture Overview

| VNet | CIDR | VM | Private IP | DNS Record |
|------|------|----|------------|------------|
| RMIT-VNet1 | 10.10.0.0/16 | RMIT-Web1 | 10.10.1.10 | app1.rmit.internal |
| RMIT-VNet2 | 10.20.0.0/16 | RMIT-Web2 | 10.20.1.10 | app2.rmit.internal |

Each VM runs an **nginx Docker container** serving a styled welcome page.

---

## 1) Review the Terraform Code
===

Switch to the **Editor** tab and explore the Terraform files:

- **`main.tf`** — Module calls using `for_each` over `West_EU_VNets` map
- **`variables.tf`** — VNet map definition with per-resource naming and Azure auth vars
- **`terraform.tfvars`** — Default configuration with 2 VNets (easily extensible)
- **`dns.tf`** — Azure Private DNS zone with VNet links + A records from `app_fqdn`
- **`modules/azure-vnet/main.tf`** — Reusable module: RG, VNet, Subnet, NSG, NIC, PIP, VM
- **`templates/user-data.sh`** — Docker + nginx user data script

> [!NOTE]
> Each VNet entry in `terraform.tfvars` has full control over naming for every resource (RG, VNet, Subnet, VM, key pair). Adding a new VNet is just a new map entry.

---

## 2) Initialize and Deploy
===

Switch to the **Shell** tab. Navigate to the Terraform directory and run:

```run
cd /root/lab/azure-rmit/terraform && terraform init
```

Review the execution plan:

```run
terraform plan
```

You should see resources for 2 Resource Groups, 2 VNets, 2 VMs, NSGs, Public IPs, Private DNS zone, and DNS records.

Deploy the infrastructure:

```run
terraform apply -auto-approve
```

---

## 3) Verify Outputs
===

After the apply completes, review the outputs:

```run
terraform output
```

You should see:
- **VNet IDs** and **CIDRs** for both VNets
- **Public IPs** for both VMs
- **Private IPs** for both VMs
- **SSH commands** to connect to each VM
- **DNS zone** and **DNS records**

---

## 4) Login to Azure Portal
===

Switch to the **Azure Portal** tab. The Instruqt platform provides a pre-configured Azure subscription.

**Your Azure Subscription ID**
```
[[ Instruqt-Var key="AZURE_SUBSCRIPTION_ID" hostname="shell" ]]
```

Once logged in, navigate to:
- **Resource Groups** — Verify RMIT-RG1 and RMIT-RG2 exist
- **Virtual Networks** — Verify RMIT-VNet1 and RMIT-VNet2
- **Virtual Machines** — Verify RMIT-Web1 and RMIT-Web2 are running
- **Private DNS zones** — Find `rmit.internal` with A records

---

## 5) Test Private DNS
===

SSH into one of the VMs to test internal DNS resolution.

From the **Shell** tab, copy one of the SSH commands from the terraform output and connect. Then test:

```
curl http://app1.rmit.internal
```

```
curl http://app2.rmit.internal
```

> [!NOTE]
> Private DNS resolution only works **from within the linked VNets**. The Azure Private DNS zone is linked to both VNets, so VMs in either VNet can resolve both records.

---

## 6) Test the Web Application
===

Open a browser and navigate to the **public IP** of either VM (from the terraform output). You should see the styled "Welcome to RMIT POC Lab" page served by nginx in Docker.

---

## 7) Login to Infoblox Portal
===

Switch to the **Infoblox Portal** tab and log in with your Infoblox credentials.

After logging in, switch to your sandbox account using the Sandbox ID:

**Your Sandbox ID**
```
[[ Instruqt-Var key="Sandbox_ID" hostname="shell" ]]
```

---

## 8) (Optional) Add a Third VNet
===

To test the extensibility of the modular architecture, edit `terraform.tfvars` in the **Editor** tab and add a third entry to `West_EU_VNets`:

```hcl
  VNet3 = {
    azure_resource_group       = "RMIT-RG3"
    azure_location             = "West Europe"
    azure_vnet_name            = "RMIT-VNet3"
    azure_subnet_name          = "RMIT-VNet3-Subnet"
    azure_instance_name        = "RMIT-Web3"
    azure_server_key_pair_name = "RMIT_WestEU_3"
    azure_private_ip           = "10.30.1.10"
    azure_vm_size              = "Standard_DS1_v2"
    azure_vnet_cidr            = "10.30.0.0/16"
    azure_subnet_cidr          = "10.30.1.0/24"
    app_fqdn                   = "app3.rmit.internal"
  }
```

Then apply:

```run
terraform apply -auto-approve
```

Verify the new VNet, VM, and DNS record are created.

---

## 9) (Optional) Deploy Your Own Terraform Code
===

You can also pull and deploy your own Terraform code in this lab environment. The Azure credentials are already available as environment variables.

1. **Clone your repository:**
```
mkdir -p /root/lab/custom-terraform
cd /root/lab/custom-terraform
git clone <your-repo-url> .
```

2. **Azure credentials are pre-configured as TF_VAR environment variables:**
   - `TF_VAR_subscription` — Azure Subscription ID
   - `TF_VAR_client` — Service Principal ID
   - `TF_VAR_clientsecret` — Service Principal Password
   - `TF_VAR_tenantazure` — Azure Tenant ID

3. **Deploy your infrastructure:**
```
terraform init
terraform plan
terraform apply -auto-approve
```

> [!NOTE]
> Any custom infrastructure you deploy will be automatically destroyed during lab cleanup. Make sure your Terraform code uses the same authentication variables or configure your provider accordingly.

---
