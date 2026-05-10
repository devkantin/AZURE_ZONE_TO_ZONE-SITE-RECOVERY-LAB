# Azure Site Recovery: Zone-to-Zone Disaster Recovery
## Complete Hands-On Lab Guide

---

**Lab Objectives:**
- Implement zone-to-zone disaster recovery within a single Azure region
- Configure continuous VM replication between availability zones
- Deploy a web application and protect it with Azure Site Recovery
- Perform test failover without impacting production
- Execute planned failover from Zone 1 to Zone 2
- Understand ASR architecture, RPO/RTO metrics, and troubleshooting

**Lab Details:**
- **Duration**: 2-3 hours
- **Difficulty**: Intermediate
- **Cost**: ~$5-10 (if cleaned up within 4 hours)
- **Region**: Southeast Asia
- **RPO**: < 5 minutes | **RTO**: ~15 minutes

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Lab Architecture](#lab-architecture)
3. [Understanding ASR Concepts](#understanding-asr-concepts)
4. [Phase 1: Infrastructure Setup](#phase-1-infrastructure-setup)
5. [Phase 2: Enable ASR Replication](#phase-2-enable-asr-replication)
6. [Phase 3: Test Failover](#phase-3-test-failover)
7. [Phase 4: Planned Failover](#phase-4-planned-failover)
8. [Phase 5: Post-Failover Configuration](#phase-5-post-failover-configuration)
9. [Verification and Testing](#verification-and-testing)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Cleanup](#cleanup)
12. [Appendix: Quick Reference](#appendix-quick-reference)

---

## Prerequisites

### Required Tools and Access

✓ Azure subscription with Owner or Contributor access  
✓ Azure CLI installed (version 2.50 or later)  
✓ SSH client (PuTTY, Terminal, or Git Bash)  
✓ Web browser (Chrome, Firefox, or Edge)  
✓ Text editor for copying commands

### Knowledge Requirements

- Basic understanding of Azure VMs and networking
- Familiarity with Azure Portal navigation
- Basic Linux command line skills
- Understanding of high availability and disaster recovery concepts

### ⚠️ CRITICAL CONFIGURATION REQUIREMENTS

**1. Region Selection:** Use **Southeast Asia** region.
   - *Reason: East US has VM quota restrictions for Standard_D2s_v3 in availability zones.*

**2. Operating System:** Use **Ubuntu 20.04 LTS** (NOT 22.04).
   - *Reason: Ubuntu 22.04 kernel 6.8.x is not supported by ASR Mobility Service v9.66.*

**3. VM Size:** Use **Standard_D2s_v3** (2 vCPUs, 8 GB RAM).
   - *Reason: B-series VMs may have quota issues in availability zones.*

**4. Resource Groups:** Source and target must be **separate** resource groups.
   - *Reason: ASR Error 150138 occurs if source and target use the same resource group.*

###Verify Azure CLI Login

```bash
# Login to Azure
az login

# Set subscription (if you have multiple)
az account list --output table
az account set --subscription "<subscription-name-or-id>"

# Verify current subscription
az account show --output table
```

---

## Lab Architecture

### Overview

This lab implements zone-to-zone disaster recovery within the Southeast Asia region. A web server running in Zone 1 continuously replicates to Zone 2 using Azure Site Recovery. In the event of a zone failure, the VM can failover to Zone 2 with minimal downtime.

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Southeast Asia Region                             │
│                                                                       │
│  ┌──────────────────────────┐       ┌──────────────────────────┐   │
│  │   Availability Zone 1    │       │   Availability Zone 2    │   │
│  │      (Primary)           │       │     (Secondary)          │   │
│  │                          │       │                          │   │
│  │  ┌────────────────────┐  │       │  ┌────────────────────┐ │   │
│  │  │ vnet-asr           │  │       │  │ vnet-asr-test      │ │   │
│  │  │ 10.0.0.0/16        │  │       │  │ 10.1.0.0/16        │ │   │
│  │  │                    │  │       │  │ (Test failover)    │ │   │
│  │  │  vm-web-zone1      │  │       │  └────────────────────┘ │   │
│  │  │  Ubuntu 20.04      │  │       │                          │   │
│  │  │  nginx + website   │  │       │  ┌────────────────────┐ │   │
│  │  │  57.154.210.199    │──┼──────▶│  │ Replicated Disks   │ │   │
│  │  └────────────────────┘  │   │   │  │ (ASR managed)      │ │   │
│  │                          │   │   │  └────────────────────┘ │   │
│  └──────────────────────────┘   │   │                          │   │
│                                  │   │  Failed-over VM appears  │   │
│         ┌────────────────────────┼───┤  here after failover     │   │
│         │ Continuous Replication │   │                          │   │
│         │ (RPO < 5 min)          │   └──────────────────────────┘   │
│         └────────────────────────┘                                  │
│                                                                       │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │              Recovery Services Vault (rsv-zone-recovery)      │  │
│  │  • Manages replication policy                                 │  │
│  │  • Stores recovery points                                     │  │
│  │  • Orchestrates failover                                      │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Components

**Zone 1 (Primary Production):**
- **vm-web-zone1**: Standard_D2s_v3, Ubuntu 20.04 LTS, nginx web server
- **vnet-asr**: 10.0.0.0/16 virtual network
- **subnet-vms**: 10.0.1.0/24
- **nsg-web**: Network security group (HTTP:80, SSH:22)
- **Public IP**: Static Standard SKU in Zone 1

**Zone 2 (Disaster Recovery):**
- **vnet-asr-test**: 10.1.0.0/16 (for test failover only)
- **Replicated disks**: Managed by ASR, continuously synchronized
- **Failed-over VM**: Created automatically during failover

**Shared Resources:**
- **rsv-zone-recovery**: Recovery Services Vault
- **Cache storage**: Temporary replication buffer
- **Replication policy**: 24-hour retention, app-consistent snapshots

---

## Understanding ASR Concepts

### What is Azure Site Recovery?

Azure Site Recovery (ASR) is a disaster recovery service that replicates workloads running on physical and virtual machines from a primary site to a secondary location. In this lab, we use zone-to-zone replication within the same region.

### Key Terminology

**RPO (Recovery Point Objective)**: Maximum acceptable amount of data loss measured in time
- *Our lab RPO: < 5 minutes*

**RTO (Recovery Time Objective)**: Maximum acceptable downtime
- *Our lab RTO: ~15 minutes*

**Mobility Service**: Agent installed on the VM that captures disk changes and sends them to ASR

**Cache Storage**: Temporary storage that buffers replication data before it's written to target disks

**Recovery Point**: Point-in-time snapshot of the VM that can be used for recovery

**Replication Policy**: Defines how often recovery points are created and how long they're retained

### How Zone-to-Zone Replication Works

1. **Mobility Service** runs on the source VM and captures all disk writes
2. Changed data is sent to **cache storage** in the source region
3. ASR processes the data and writes it to **replica managed disks** in the target zone
4. **Recovery points** are created based on the replication policy (every 5 minutes by default)
5. During failover, ASR creates a new VM from the latest recovery point in the target zone

### Differences from Cross-Region DR

| Feature | Zone-to-Zone | Region-to-Region |
|---|---|---|
| Distance | Same datacenter campus | Different geographic regions |
| Latency | Very low | Higher |
| RPO | < 5 minutes | 5-15 minutes |
| RTO | 10-20 minutes | 20-30 minutes |
| Data residency | Same region | Cross-border (may have compliance implications) |
| Cost | Lower (no cross-region bandwidth) | Higher |
| Protection against | Zone failures | Regional disasters |

---

## Phase 1: Infrastructure Setup

**Duration**: 30-40 minutes

### Step 1.1: Create Resource Group

```bash
az group create \
  --name rg-asr-zone-to-zone \
  --location southeastasia
```

**Expected Output:**
```json
{
  "id": "/subscriptions/.../resourceGroups/rg-asr-zone-to-zone",
  "location": "southeastasia",
  "name": "rg-asr-zone-to-zone",
  "properties": {
    "provisioningState": "Succeeded"
  }
}
```

---

### Step 1.2: Create Production Virtual Network

```bash
az network vnet create \
  --resource-group rg-asr-zone-to-zone \
  --name vnet-asr \
  --address-prefix 10.0.0.0/16 \
  --subnet-name subnet-vms \
  --subnet-prefix 10.0.1.0/24 \
  --location southeastasia
```

**What this does:**
- Creates a virtual network for production workloads
- Single subnet for VMs
- Standard address space (supports 65,536 IPs)

---

### Step 1.3: Create Test Virtual Network

⚠️ **IMPORTANT**: This network is required for test failover. ASR does not allow test failover to use the production network (Error 150330).

```bash
az network vnet create \
  --resource-group rg-asr-zone-to-zone \
  --name vnet-asr-test \
  --address-prefix 10.1.0.0/16 \
  --subnet-name subnet-test \
  --subnet-prefix 10.1.1.0/24 \
  --location southeastasia
```

---

### Step 1.4: Create Network Security Group

```bash
# Create NSG
az network nsg create \
  --resource-group rg-asr-zone-to-zone \
  --name nsg-web \
  --location southeastasia

# Allow HTTP traffic
az network nsg rule create \
  --resource-group rg-asr-zone-to-zone \
  --nsg-name nsg-web \
  --name Allow-HTTP \
  --priority 100 \
  --destination-port-ranges 80 \
  --access Allow \
  --protocol Tcp \
  --description "Allow HTTP inbound traffic"

# Allow SSH traffic
az network nsg rule create \
  --resource-group rg-asr-zone-to-zone \
  --nsg-name nsg-web \
  --name Allow-SSH \
  --priority 110 \
  --destination-port-ranges 22 \
  --access Allow \
  --protocol Tcp \
  --description "Allow SSH inbound traffic"
```

**Verify NSG rules:**
```bash
az network nsg rule list \
  --resource-group rg-asr-zone-to-zone \
  --nsg-name nsg-web \
  --output table
```

---

### Step 1.5: Create Public IP Address

```bash
az network public-ip create \
  --resource-group rg-asr-zone-to-zone \
  --name vm-web-zone1-pip \
  --sku Standard \
  --zone 1 \
  --location southeastasia
```

**Why Standard SKU?**
- Required for zone-redundant resources
- Supports static allocation
- Compatible with Azure Site Recovery

---

### Step 1.6: Create Network Interface

```bash
az network nic create \
  --resource-group rg-asr-zone-to-zone \
  --name vm-web-zone1-nic \
  --vnet-name vnet-asr \
  --subnet subnet-vms \
  --network-security-group nsg-web \
  --public-ip-address vm-web-zone1-pip \
  --location southeastasia
```

---

### Step 1.7: Create Virtual Machine

⚠️ **CRITICAL**: Use the exact Ubuntu image specified below. The latest Ubuntu 22.04 has kernel 6.8.x which is NOT supported by ASR.

```bash
az vm create \
  --resource-group rg-asr-zone-to-zone \
  --name vm-web-zone1 \
  --location southeastasia \
  --zone 1 \
  --size Standard_D2s_v3 \
  --image Canonical:0001-com-ubuntu-server-focal:20_04-lts-gen2:20.04.202505200 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --nics vm-web-zone1-nic
```

**This will take 3-5 minutes.** VM creation includes:
- Provisioning compute resources
- Installing VM agent
- Configuring networking
- Starting the OS

**Verify VM is running:**
```bash
az vm show \
  --resource-group rg-asr-zone-to-zone \
  --name vm-web-zone1 \
  --query "provisioningState" \
  --output tsv

# Should output: Succeeded
```

**Check kernel version (critical for ASR compatibility):**
```bash
# Get VM IP first
VM_IP=$(az network public-ip show \
  --resource-group rg-asr-zone-to-zone \
  --name vm-web-zone1-pip \
  --query ipAddress -o tsv)

echo "VM IP: $VM_IP"

# SSH and check kernel
ssh azureuser@$VM_IP "uname -r"

# Expected output: 5.15.0-XXXX-azure (supported)
# NOT: 6.8.0-XXXX-azure (not supported!)
```

---

### Step 1.8: Install nginx and Deploy Website

**Connect to the VM:**
```bash
ssh azureuser@$VM_IP
```

**On the VM, run these commands:**

```bash
# Update package list
sudo apt update

# Install nginx and required tools
sudo apt install -y nginx unzip wget

# Enable nginx to start on boot
sudo systemctl enable nginx

# Start nginx service
sudo systemctl start nginx

# Verify nginx is running
sudo systemctl status nginx
```

**Download and deploy the Infinite Loop website template:**

```bash
# Download template
cd /tmp
wget https://www.tooplate.com/zip-templates/2117_infinite_loop.zip

# Extract archive
unzip 2117_infinite_loop.zip

# Remove default nginx content
sudo rm -rf /var/www/html/*

# Copy website files to nginx root
sudo cp -r 2117_infinite_loop/* /var/www/html/

# Set correct permissions
sudo chown -R www-data:www-data /var/www/html/

# Restart nginx to apply changes
sudo systemctl restart nginx

# Verify nginx is serving content
curl localhost

# Exit SSH session
exit
```

**Test the website from your local machine:**

Open your browser and navigate to: `http://<VM_IP>`

You should see the **Infinite Loop** website with a parallax scrolling effect.

📸 **Screenshot Opportunity 1**: Take a screenshot of the website running in Zone 1. Title it "Production Website - Zone 1" and note the IP address.

---

### Step 1.9: Create Recovery Services Vault

```bash
az backup vault create \
  --resource-group rg-asr-zone-to-zone \
  --name rsv-zone-recovery \
  --location southeastasia
```

**Verify vault creation:**
```bash
az backup vault show \
  --resource-group rg-asr-zone-to-zone \
  --name rsv-zone-recovery \
  --output table
```

---

### ✅ Phase 1 Complete!

**What you've accomplished:**
- ✓ Created resource group in Southeast Asia
- ✓ Set up production network (10.0.0.0/16)
- ✓ Set up test network (10.1.0.0/16)
- ✓ Configured network security (HTTP:80, SSH:22)
- ✓ Deployed VM in Zone 1 with Ubuntu 20.04 LTS
- ✓ Installed and configured nginx web server
- ✓ Deployed Infinite Loop website template
- ✓ Created Recovery Services Vault

**Current infrastructure:**
- Resource Group: `rg-asr-zone-to-zone`
- VM: `vm-web-zone1` (Zone 1, Standard_D2s_v3)
- Website: `http://<VM_IP>` ← Test this now!
- Recovery Vault: `rsv-zone-recovery`

**Next**: Enable ASR replication in the Azure Portal.

---

## Phase 2: Enable ASR Replication

**Duration**: 45-60 minutes (including initial replication time)

This phase must be performed in the **Azure Portal** because the Azure CLI does not fully support ASR zone-to-zone configuration.

### Step 2.1: Navigate to Recovery Services Vault

1. Open **Azure Portal** (https://portal.azure.com)
2. Search for **"Recovery Services vaults"** in the top search bar
3. Click on **rsv-zone-recovery**

📸 **Screenshot Opportunity 2**: Capture the Recovery Services Vault dashboard.

---

### Step 2.2: Start Site Recovery Configuration

1. In the left menu, click **"Site Recovery"** (under "Getting started")
2. Click **"Enable Site Recovery"** button
3. Under "Azure virtual machines", click **"Enable replication"**

---

### Step 2.3: Configure Source Settings

**Source Configuration:**
- **Region**: Southeast Asia (should be pre-selected)
- **Subscription**: Azure subscription 1 (or your subscription name)
- **Resource group**: rg-asr-zone-to-zone
- **Virtual machine deployment model**: Resource Manager
- **Disaster recovery between availability zones?**: **Yes** ← Critical!
- **Source availability zone**: **1**

Click **"Next: Virtual machines >"**

📸 **Screenshot Opportunity 3**: Capture the "Enable replication" source configuration screen.

---

### Step 2.4: Select Virtual Machine

1. Check the box next to **vm-web-zone1**
2. Verify it shows:
   - Location: Southeast Asia (Zone 1)
   - Size: Standard_D2s_v3
   - OS: Linux

Click **"Next: Replication settings >"**

---

### Step 2.5: Configure Replication Settings

⚠️ **CRITICAL CONFIGURATION**: The target resource group MUST be different from the source!

**Replication Settings:**
- **Target location**: Southeast Asia
- **Target subscription**: (same as source)
- **Target resource group**: Click **"Create new"**
  - Name: `rg-asr-zone-to-zone-target`
  - Click **OK**
- **Target virtual network**: vnet-asr
- **Target subnet**: subnet-vms (10.0.1.0/24)
- **Target availability zone**: **2** ← Failover destination
- **Cache storage account**: (Auto-created)
- **Replication policy**: 24-hour-retention-policy (default)
  - Recovery point retention: 24 hours
  - App-consistent snapshot frequency: 1 hour

**DO NOT click "Enable replication" yet!**

Click **"Next: Manage >"**

---

### Step 2.6: Review Management Settings

**Management Settings:**
- **Extension settings**: rsv-zone--plz-asr-automationaccount (auto-created)
- **Replication policy**: 24-hour-retention-policy

Click **"Next: Review >"**

---

### Step 2.7: Review and Enable Replication

**Review the configuration:**
```
Source:
  Region: Southeast Asia (Zone 1)
  Resource Group: rg-asr-zone-to-zone
  VM: vm-web-zone1

Target:
  Region: Southeast Asia (Zone 2)
  Resource Group: rg-asr-zone-to-zone-target
  Network: vnet-asr
  
Replication Policy:
  Retention: 24 hours
  Snapshots: Every 1 hour
```

Click **"Enable replication"**

---

### Step 2.8: Monitor Replication Progress

**Initial Setup (2-5 minutes):**
1. Azure deploys the replication infrastructure
2. Installs Mobility Service extension on the VM
3. Configures cache storage

**Monitor the deployment:**
1. Click **"Notifications"** (bell icon in top-right)
2. Look for "Enabling protection for 1 item(s)"
3. Click **"Deployment in progress"** to see details

**View Site Recovery jobs:**
1. Go back to **rsv-zone-recovery**
2. Click **"Site Recovery jobs"** (under Monitoring)
3. You should see: "Enable replication for vm-web-zone1"
4. Click on the job to see detailed progress

**Job steps:**
- Prerequisites check for replication
- Install mobility extension
- Enable protection
- Initial replication

---

### Step 2.9: Check Replicated Items

1. In the Recovery Services Vault, click **"Replicated items"** (under Protected items)
2. You should see **vm-web-zone1** listed

**Initial status:**
- **Status**: Enabling protection
- **Replication health**: N/A
- **Failover health**: N/A

📸 **Screenshot Opportunity 4**: Capture the "Replicated items" view showing "Enabling protection".

---

### Step 2.10: Wait for Initial Replication

⏱️ **This takes 20-45 minutes** depending on:
- Disk size (OS disk ~30 GB)
- Network bandwidth
- Current Azure load

**Monitor progress:**
1. Click on **vm-web-zone1** in the Replicated items list
2. Check the "Overview" tab
3. Watch the "Replication status" field

**Replication stages:**
1. **Enabling protection** (5-10 min) - Installing Mobility Service
2. **Initial replication** (15-30 min) - Copying all disk data
3. **Synchronized** (final state) - Continuous replication active

**When complete, you'll see:**
- **Status**: Protected
- **Replication health**: Healthy (green checkmark)
- **Failover health**: -
- **% Synchronized**: 0% (means 100% synchronized, counter-intuitive!)

📸 **Screenshot Opportunity 5**: Capture the replicated item showing "Protected" status and "Healthy" replication.

---

### Common Issues During Replication

**Issue**: Mobility Service installation failed
```
Solution:
1. Go to VM → Extensions
2. Delete failed SiteRecovery-* extensions
3. In Recovery Vault → Replicated items
4. Right-click vm-web-zone1 → Disable replication → Delete
5. Wait 2-3 minutes
6. Re-enable replication (repeat Phase 2)
```

**Issue**: Replication stuck at "Enabling protection"
```
Solution:
1. Check Site Recovery jobs for error details
2. Verify VM is running: az vm show -g rg-asr-zone-to-zone -n vm-web-zone1
3. Check VM has outbound internet access
4. Wait additional 15-20 minutes (can take time)
```

---

### ✅ Phase 2 Complete!

**What you've accomplished:**
- ✓ Configured zone-to-zone replication (Zone 1 → Zone 2)
- ✓ Installed Mobility Service on the VM
- ✓ Completed initial replication of all disk data
- ✓ Established continuous replication with RPO < 5 minutes
- ✓ VM is now in "Protected" state

**Current state:**
- **Production VM**: Running in Zone 1, serving traffic
- **Replication**: Continuous background sync to Zone 2
- **Recovery points**: Created every 5 minutes
- **Protection status**: Healthy

**Next**: Perform a test failover to validate the DR configuration.

---

## Phase 3: Test Failover

**Duration**: 15-20 minutes

Test failover validates your disaster recovery configuration WITHOUT impacting production. The test creates a separate VM in Zone 2 using an isolated test network.

### Step 3.1: Initiate Test Failover

1. In Azure Portal, navigate to **rsv-zone-recovery**
2. Click **"Replicated items"**
3. Click on **vm-web-zone1**
4. In the top menu, click **"Test failover"**

---

### Step 3.2: Configure Test Failover

**Test failover settings:**
- **Recovery point**: Latest processed (lowest RTO)
  - This is the most recent crash-consistent recovery point
  - Lowest RTO because it's already processed
- **Azure virtual network**: **vnet-asr-test** ← **CRITICAL!**
  - ⚠️ Do NOT select vnet-asr (production network)
  - Error 150330 occurs if you use production network

**Why separate test network?**
- Isolates test from production
- No IP conflicts
- Can test without disrupting live services
- Allows parallel operation of prod and test

Click **"OK"** to start the test failover.

---

### Step 3.3: Monitor Test Failover Job

**View job progress:**
1. Click **"Notifications"** or go to **"Site Recovery jobs"**
2. Click on the **"Test failover"** job
3. Watch the steps:
   - Prerequisites check for test failover
   - Create test virtual machine
   - Preparing the virtual machine
   - Start the virtual machine

⏱️ **This takes 5-10 minutes**

📸 **Screenshot Opportunity 6**: Capture the test failover job showing all steps completed successfully.

---

### Step 3.4: Verify Test VM

Once the job completes:

1. Navigate to **Resource groups**
2. Look for a new resource group: **rg-asr-zone-to-zone-asr** (auto-created)
3. Inside, you'll see the test VM and its resources

**Check the test VM:**
```bash
# List all VMs to find the test VM
az vm list --query "[?contains(name, 'vm-web')].{Name:name, RG:resourceGroup, Zone:zones[0], State:provisioningState}" --output table

# You should see two VMs:
# 1. vm-web-zone1 (Zone 1) - Original production VM
# 2. vm-web-zone1-test or similar (Zone 2) - Test VM
```

**The test VM:**
- Is running in Zone 2
- Uses the test network (10.1.0.0/16)
- Is completely isolated from production
- Contains all the data from the recovery point

---

### Step 3.5: Validate Test VM (Optional)

If you want to verify the test VM is working:

1. Attach a public IP to the test VM's NIC
2. SSH to the test VM
3. Verify nginx is running
4. Check the website files

**Quick validation (without public IP):**
The test VM should be running - that's sufficient validation for this lab.

---

### Step 3.6: Cleanup Test Failover

⚠️ **IMPORTANT**: You MUST cleanup test failover before you can do a production failover.

1. Go back to **rsv-zone-recovery** → **Replicated items** → **vm-web-zone1**
2. In the top menu, click **"Cleanup test failover"**
3. A panel appears on the right:
   - Check the box: **"Testing is complete. Delete test failover virtual machine(s)"**
   - **Notes**: (optional) "Test failover successful. DR validated."
4. Click **"OK"**

⏱️ **Cleanup takes 2-3 minutes**

**Verify cleanup:**
1. Go to **Resource groups**
2. The test resource group should be deleted
3. In **Replicated items**, vm-web-zone1 should show "Protected" (not "Test failover cleanup in progress")

---

### Common Issues During Test Failover

**Error 150330**: Test network cannot be same as recovery network
```
Solution: Select vnet-asr-test, not vnet-asr
```

**Test VM not created**:
```
Check:
1. Site Recovery jobs for specific error
2. Sufficient quota in Zone 2
3. Test network exists and is accessible
```

---

### ✅ Phase 3 Complete!

**What you've accomplished:**
- ✓ Performed test failover to Zone 2
- ✓ Validated replication is working correctly
- ✓ Confirmed DR readiness without impacting production
- ✓ Cleaned up test resources

**Key learnings:**
- Test failover requires separate test network
- Production VM continues running during test
- Test validates the entire recovery process
- Cleanup is required before production failover

**Next**: Execute a planned failover from Zone 1 to Zone 2.

---

## Phase 4: Planned Failover

**Duration**: 15-20 minutes

⚠️ **WARNING**: This will shut down the production VM and failover to Zone 2. Only proceed if you understand the impact.

### Step 4.1: Prepare for Failover

**Pre-failover checklist:**
- [ ] Test failover has been cleaned up
- [ ] Replication status is "Healthy"
- [ ] VM in Zone 1 is running
- [ ] You understand this will cause downtime (~10-15 minutes)
- [ ] You have noted the current production IP for comparison

**Verify replication is healthy:**
```bash
# Check current VM status
az vm show \
  --resource-group rg-asr-zone-to-zone \
  --name vm-web-zone1 \
  --query "provisioningState" -o tsv

# Should output: Succeeded
```

---

### Step 4.2: Initiate Failover

1. In Azure Portal, go to **rsv-zone-recovery** → **Replicated items**
2. Click on **vm-web-zone1**
3. In the top menu, click **"Failover"**

📸 **Screenshot Opportunity 7**: Capture the failover configuration screen.

---

### Step 4.3: Configure Failover Settings

**Failover settings:**

- **Failover direction**: 
  - From: Southeast Asia (Zone 1)
  - To: Southeast Asia (Zone 2)

- **Recovery point**: **Latest processed (lowest RTO)**
  - Provides the fastest recovery time
  - Crash-consistent (not app-consistent)
  - Minimal data loss (<5 minutes)

Alternative options:
- Latest (lowest RPO): Lowest data loss, but higher RTO
- Latest app-consistent: Best for databases, but older recovery point

- **Shut down machine before beginning failover**: ✅ **CHECKED**
  - Ensures zero data loss
  - Gracefully stops the VM
  - Syncs any pending changes
  - Recommended for planned failover

Click **"OK"** to start the failover.

**Confirmation dialog appears:**
- Review the warning about shutting down the VM
- Click **"OK"** to confirm

---

### Step 4.4: Monitor Failover Progress

**View the failover job:**
1. Go to **"Site Recovery jobs"**
2. Click on **"Failover"** job
3. Watch the detailed steps:

**Job steps (in order):**
1. **Prerequisites check for failover** (30 seconds)
   - Validates configuration
   - Checks target resources
   
2. **Shut down the virtual machine** (2-3 minutes)
   - Gracefully stops the VM in Zone 1
   - Ensures clean shutdown
   
3. **Synchronizing the latest changes** (1-2 minutes)
   - Captures any final writes
   - Ensures no data loss
   
4. **Start failover** (5 seconds)
   - Begins failover process
   
5. **Start the replica virtual machine** (5-8 minutes)
   - Creates VM in Zone 2
   - Attaches replicated disks
   - Starts the OS

⏱️ **Total time: 10-15 minutes**

📸 **Screenshot Opportunity 8**: Capture the failover job showing all steps completed.

---

### Step 4.5: Verify Failover Completion

**Check failover status:**
1. The job should show **"Succeeded"**
2. In **"Replicated items"**, vm-web-zone1 now shows:
   - Status: **Failover completed**
   - Active location: **Southeast Asia (Zone 2)**

**Locate the failed-over VM:**
1. Go to **Resource groups**
2. Look for **RG-ASR-ZONE-TO-ZONE-2** (auto-created during failover)
3. Inside, you'll see:
   - vm-web-zone1 (the VM)
   - vm-web-zone1_OsDisk_1_...-ASRReplica (OS disk)
   - vm-web-zone1-nic (NIC)
   - No public IP (by design, for security)

**Verify VM is running in Zone 2:**
```bash
az vm list \
  --query "[?contains(name, 'vm-web')].{Name:name, RG:resourceGroup, Zone:zones[0], State:powerState}" \
  --output table
```

You should see:
- **rg-asr-zone-to-zone**: vm-web-zone1, Zone 1, **VM stopped** (deallocated)
- **RG-ASR-ZONE-TO-ZONE-2**: vm-web-zone1, Zone 2, **VM running**

📸 **Screenshot Opportunity 9**: Capture the replicated items dashboard showing "Failover completed" status.

---

### ✅ Phase 4 Complete!

**What you've accomplished:**
- ✓ Successfully failed over from Zone 1 to Zone 2
- ✓ VM is now running in the secondary zone
- ✓ Zero data loss (graceful shutdown)
- ✓ RTO achieved: ~15 minutes

**Current state:**
- **Zone 1 VM**: Stopped (deallocated)
- **Zone 2 VM**: Running
- **Resource Group**: New RG auto-created in Zone 2
- **Public IP**: Not attached (security measure)

**Next**: Configure networking for the failed-over VM.

---

## Phase 5: Post-Failover Configuration

**Duration**: 10-15 minutes

The failed-over VM is running but not yet accessible from the internet. We need to attach a public IP and NSG.

### Step 5.1: Find the Failed-Over VM Details

```bash
# Get the resource group name
FAILOVER_RG=$(az vm list \
  --query "[?name=='vm-web-zone1' && zones[0]=='2'].resourceGroup" \
  --output tsv)

echo "Failover Resource Group: $FAILOVER_RG"

# Get the NIC name
NIC_NAME=$(az vm show \
  --resource-group $FAILOVER_RG \
  --name vm-web-zone1 \
  --query "networkProfile.networkInterfaces[0].id" \
  --output tsv | cut -d'/' -f9)

echo "NIC Name: $NIC_NAME"
```

---

### Step 5.2: Create Public IP for Failed-Over VM

```bash
# Create public IP in Zone 2
az network public-ip create \
  --resource-group $FAILOVER_RG \
  --name vm-web-zone2-pip \
  --sku Standard \
  --zone 2 \
  --location southeastasia
```

---

### Step 5.3: Attach Public IP to NIC

```bash
# Attach public IP to the NIC
az network nic ip-config update \
  --resource-group $FAILOVER_RG \
  --nic-name $NIC_NAME \
  --name ipconfig1 \
  --public-ip-address vm-web-zone2-pip
```

**Get the new public IP:**
```bash
VM2_IP=$(az network public-ip show \
  --resource-group $FAILOVER_RG \
  --name vm-web-zone2-pip \
  --query ipAddress \
  --output tsv)

echo "Failed-over VM IP: $VM2_IP"
```

---

### Step 5.4: Attach Network Security Group

The NSG rules (HTTP:80, SSH:22) are not automatically attached during failover.

```bash
# Get the original NSG ID
NSG_ID=$(az network nsg show \
  --resource-group rg-asr-zone-to-zone \
  --name nsg-web \
  --query id \
  --output tsv)

# Attach NSG to the failed-over VM's NIC
az network nic update \
  --resource-group $FAILOVER_RG \
  --name $NIC_NAME \
  --network-security-group $NSG_ID
```

**Verify NSG is attached:**
```bash
az network nic show \
  --resource-group $FAILOVER_RG \
  --name $NIC_NAME \
  --query "networkSecurityGroup.id" \
  --output tsv

# Should show the NSG ID
```

---

### Step 5.5: Test Website Access

```bash
# Test HTTP access
curl http://$VM2_IP

# Should return HTML content of the Infinite Loop website
```

**Or open in browser:**
```
http://<VM2_IP>
```

📸 **Screenshot Opportunity 10**: Capture the website now running from Zone 2 at the new IP address. Title it "Website After Failover - Zone 2".

---

### ✅ Phase 5 Complete!

**What you've accomplished:**
- ✓ Created public IP for failed-over VM
- ✓ Attached public IP to VM's NIC
- ✓ Attached NSG to allow HTTP/SSH traffic
- ✓ Verified website is accessible from Zone 2

**Current state:**
- **Zone 1 VM**: Stopped
- **Zone 2 VM**: Running and accessible
- **Website**: http://<new-IP> (Zone 2)
- **Failover**: Complete and functional

**Next**: Verify and document the failover.

---

## Verification and Testing

### Verify Complete Failover

**1. Check VM locations:**
```bash
az vm list \
  --query "[?contains(name, 'vm-web')].{Name:name, RG:resourceGroup, Location:location, Zone:zones[0], PowerState:powerState}" \
  --output table
```

Expected:
- Original VM: Zone 1, stopped
- Failed-over VM: Zone 2, running

**2. Check replication status:**

In Azure Portal:
- Go to **rsv-zone-recovery** → **Replicated items**
- Click **vm-web-zone1**
- Status should show: **Failover completed**
- Active location: **Southeast Asia (Zone 2)**

**3. Verify website functionality:**
```bash
# Get failed-over VM IP
echo $VM2_IP

# Test homepage
curl -I http://$VM2_IP

# Expected: HTTP/1.1 200 OK

# Test nginx status
ssh azureuser@$VM2_IP "sudo systemctl status nginx"

# Expected: active (running)

# Verify website files
ssh azureuser@$VM2_IP "ls -la /var/www/html/"

# Should see Infinite Loop template files
```

---

### Performance Comparison

**Before Failover (Zone 1):**
- VM IP: (original IP)
- Location: Zone 1
- Website: http://(original IP)

**After Failover (Zone 2):**
- VM IP: $VM2_IP
- Location: Zone 2
- Website: http://$VM2_IP

**Failover Metrics:**
- **RPO achieved**: < 5 minutes (no data loss with graceful shutdown)
- **RTO achieved**: ~15 minutes (from failover initiation to website accessible)
- **Downtime**: ~10-15 minutes total

---

### Optional: Commit the Failover

Once you've verified the failover is successful, you can commit it:

1. Go to **rsv-zone-recovery** → **Replicated items** → **vm-web-zone1**
2. Click **"Commit"** in the top menu
3. This finalizes the failover and removes the ability to failback to the original recovery point

⚠️ **Note**: For this lab, we won't commit so you can practice failback if desired.

---

### Optional: Reprotect and Failback

If you want to failback to Zone 1:

1. Click **"Re-protect"** on the failed-over VM
2. This reverses replication: Zone 2 → Zone 1
3. Wait for initial replication to complete
4. Perform another failover: Zone 2 → Zone 1

This is beyond the scope of this basic lab but demonstrates ASR's bidirectional capabilities.

---

## Troubleshooting Guide

### Quick Reference: Common Errors

| Error Code | Issue | Solution |
|---|---|---|
| 150138 | Same RG for source/target | Use separate target RG |
| 150330 | Test network = production network | Use vnet-asr-test for test failover |
| 151141 | Kernel not supported | Use Ubuntu 20.04, not 22.04 |
| 28075 | Core count limit | Wrong VM family, check quota |
| QuotaExceeded | No quota in zones | Use Southeast Asia, not East US |

### Detailed Troubleshooting

See the separate **Azure-ASR-Troubleshooting-Guide.md** for comprehensive troubleshooting covering:
- Kernel version issues
- VM quota problems
- Replication errors
- Extension failures
- Network configuration
- Failover issues
- Resource locks
- And more...

---

## Cleanup

⚠️ **IMPORTANT**: You must disable replication before deleting resource groups, or you'll encounter ASR locks.

### Step 1: Disable Replication

1. In Azure Portal, go to **rsv-zone-recovery** → **Replicated items**
2. Click **vm-web-zone1**
3. Click **"Disable Replication"** in top menu
4. Select **"Delete"** to remove all replicated data
5. Click **"OK"**
6. Wait 2-3 minutes for the operation to complete

### Step 2: Delete Resource Groups

```bash
# Delete primary resource group
az group delete \
  --name rg-asr-zone-to-zone \
  --yes \
  --no-wait

# Delete failover resource group
az group delete \
  --name RG-ASR-ZONE-TO-ZONE-2 \
  --yes \
  --no-wait

# Delete any test resource groups (if still present)
az group delete \
  --name rg-asr-zone-to-zone-asr \
  --yes \
  --no-wait
```

### Step 3: Verify Deletion

```bash
# List all ASR-related resource groups
az group list \
  --query "[?contains(name, 'asr') || contains(name, 'ASR')].name" \
  --output table

# Should return empty after a few minutes
```

### If Deletion Fails Due to Locks

```bash
# List locks
az lock list \
  --resource-group RG-ASR-ZONE-TO-ZONE-2 \
  --output table

# Delete ASR lock
az lock delete \
  --name ASR-Lock \
  --resource-group RG-ASR-ZONE-TO-ZONE-2 \
  --resource-type Microsoft.Compute/disks \
  --resource-name <disk-name-from-list>

# Then retry deletion
```

---

## Appendix: Quick Reference

### Commands Summary

```bash
# Variables
RG="rg-asr-zone-to-zone"
LOCATION="southeastasia"
VM="vm-web-zone1"
VAULT="rsv-zone-recovery"

# Check VM status
az vm show -g $RG -n $VM --query "provisioningState" -o tsv

# Get VM IP
az network public-ip show -g $RG -n ${VM}-pip --query ipAddress -o tsv

# Check kernel version
ssh azureuser@<IP> "uname -r"

# List all VMs with zones
az vm list --query "[].{Name:name, RG:resourceGroup, Zone:zones[0]}" -o table

# Check replication status (use Portal)
# Portal → Recovery Vault → Replicated items

# Cleanup
# Portal → Disable replication first, then:
az group delete -n $RG --yes --no-wait
az group delete -n RG-ASR-ZONE-TO-ZONE-2 --yes --no-wait
```

### Lab Checklist

- [ ] Phase 1: Infrastructure created
- [ ] Phase 1: Website accessible in Zone 1
- [ ] Phase 2: Replication enabled
- [ ] Phase 2: Status shows "Protected"
- [ ] Phase 3: Test failover successful
- [ ] Phase 3: Test failover cleaned up
- [ ] Phase 4: Planned failover successful
- [ ] Phase 4: VM running in Zone 2
- [ ] Phase 5: Public IP attached
- [ ] Phase 5: NSG attached
- [ ] Phase 5: Website accessible in Zone 2
- [ ] Screenshots taken (10 total)
- [ ] Cleanup completed

### Key Metrics

| Metric | Target | Achieved |
|---|---|---|
| RPO | < 5 minutes | ✓ |
| RTO | ~15 minutes | ✓ |
| Initial replication time | 20-45 min | ✓ |
| Test failover time | 10-15 min | ✓ |
| Planned failover time | 10-15 min | ✓ |
| Total lab time | 2-3 hours | ✓ |
| Cost (if cleaned up) | ~$5-10 | ✓ |

### Resource Naming Convention

| Resource | Name | Location |
|---|---|---|
| Resource Group | rg-asr-zone-to-zone | Southeast Asia |
| Production VNet | vnet-asr (10.0.0.0/16) | Southeast Asia |
| Test VNet | vnet-asr-test (10.1.0.0/16) | Southeast Asia |
| NSG | nsg-web | Southeast Asia |
| VM (Zone 1) | vm-web-zone1 | Southeast Asia, Zone 1 |
| Recovery Vault | rsv-zone-recovery | Southeast Asia |

---

## Congratulations!

You have successfully completed the **Azure Site Recovery Zone-to-Zone Disaster Recovery Lab**!

### What You've Learned

✓ How to implement zone-to-zone disaster recovery  
✓ How to configure Azure Site Recovery for continuous replication  
✓ How to perform test failover without production impact  
✓ How to execute planned failover between availability zones  
✓ How to troubleshoot common ASR issues  
✓ How to achieve RPO < 5 min and RTO < 15 min  

### Next Steps

- Practice failback (re-protect and reverse failover)
- Explore cross-region DR (Southeast Asia → East US)
- Test unplanned failover scenarios
- Implement ASR for production workloads
- Integrate ASR with Azure Backup for comprehensive BCDR

---

**Lab Version**: 2.0 (May 2026)  
**Last Updated**: Based on real-world troubleshooting and validation  
**Author**: Tested and documented from actual lab execution
