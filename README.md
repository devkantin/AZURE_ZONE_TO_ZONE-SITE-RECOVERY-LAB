# Azure Site Recovery: Zone-to-Zone Disaster Recovery Lab

A complete hands-on lab guide for implementing zone-to-zone disaster recovery within a single Azure region using Azure Site Recovery (ASR).

## Overview

This lab walks you through setting up, testing, and executing a full disaster recovery failover between Azure Availability Zones — from Zone 1 (primary) to Zone 2 (secondary) — with continuous VM replication and near-zero data loss.

## Lab Highlights

- **RPO**: < 5 minutes
- **RTO**: ~15 minutes
- **Duration**: 2-3 hours
- **Cost**: ~$5-10 (if cleaned up within 4 hours)
- **Region**: Southeast Asia

## What You'll Learn

- Implement zone-to-zone disaster recovery within a single Azure region
- Configure continuous VM replication between availability zones
- Deploy a web application and protect it with Azure Site Recovery
- Perform a test failover without impacting production
- Execute a planned failover from Zone 1 to Zone 2
- Understand ASR architecture, RPO/RTO metrics, and troubleshooting

## Lab Phases

| Phase | Description | Duration |
|-------|-------------|----------|
| Phase 1 | Infrastructure Setup | 30-40 min |
| Phase 2 | Enable ASR Replication | 45-60 min |
| Phase 3 | Test Failover | 15-20 min |
| Phase 4 | Planned Failover | 15-20 min |
| Phase 5 | Post-Failover Configuration | 10-15 min |

## Prerequisites

- Azure subscription with Owner or Contributor access
- Azure CLI version 2.50 or later
- SSH client (PuTTY, Terminal, or Git Bash)
- Basic understanding of Azure VMs, networking, and Linux CLI

## Critical Configuration Notes

| Requirement | Value | Reason |
|-------------|-------|--------|
| Region | Southeast Asia | East US has quota restrictions for Standard_D2s_v3 in availability zones |
| OS | Ubuntu 20.04 LTS | Ubuntu 22.04 kernel 6.8.x is not supported by ASR Mobility Service v9.66 |
| VM Size | Standard_D2s_v3 | B-series VMs may have quota issues in availability zones |
| Resource Groups | Source and target must be separate | ASR Error 150138 occurs if source and target use the same resource group |

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Southeast Asia Region                             │
│                                                                       │
│  ┌──────────────────────────┐       ┌──────────────────────────┐   │
│  │   Availability Zone 1    │       │   Availability Zone 2    │   │
│  │      (Primary)           │       │     (Secondary)          │   │
│  │                          │       │                          │   │
│  │  vm-web-zone1            │──────▶│  Replicated Disks        │   │
│  │  Ubuntu 20.04 + nginx    │       │  (ASR managed)           │   │
│  │  vnet-asr (10.0.0.0/16)  │       │  vnet-asr-test           │   │
│  │                          │       │  (10.1.0.0/16)           │   │
│  └──────────────────────────┘       └──────────────────────────┘   │
│                                                                       │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │       Recovery Services Vault (rsv-zone-recovery)             │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

## Quick Start

```bash
# Login to Azure
az login

# Create resource group
az group create \
  --name rg-asr-zone-to-zone \
  --location southeastasia
```

Then follow the full guide in [Azure-Zone-to-Zone-Complete-Lab-Guide.md](./Azure-Zone-to-Zone-Complete-Lab-Guide.md).

## Common Error Reference

| Error Code | Issue | Solution |
|------------|-------|----------|
| 150138 | Same RG for source/target | Use separate target RG |
| 150330 | Test network = production network | Use vnet-asr-test for test failover |
| 151141 | Kernel not supported | Use Ubuntu 20.04, not 22.04 |
| 28075 | Core count limit | Wrong VM family, check quota |
| QuotaExceeded | No quota in zones | Use Southeast Asia, not East US |

## Cleanup

Always disable replication before deleting resource groups to avoid ASR locks:

1. Portal → Recovery Vault → Replicated items → Disable Replication
2. Then delete resource groups:

```bash
az group delete --name rg-asr-zone-to-zone --yes --no-wait
az group delete --name RG-ASR-ZONE-TO-ZONE-2 --yes --no-wait
```

---

**Lab Version**: 2.0 (May 2026)
**Based on**: Real-world troubleshooting and validation
