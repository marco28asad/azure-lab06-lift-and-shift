# azure-lab06-lift-and-shift
Lift and Shift VM migration using Azure Site Recovery — replicating a legacy VM from West US to East US with test failover, production cutover, and real-world troubleshooting documentation.

# Azure Lab 06 — Lift and Shift Migration

## Overview

This project simulates an enterprise Lift and Shift migration — moving a legacy 
workload from an on-premises environment to the cloud without redesigning the 
application. Using Azure Site Recovery, a Windows Server 2019 VM was replicated 
from West US to East US with zero data loss, following the same workflow used by 
cloud engineers in production migration engagements.

---

## Architecture

Source (Simulated On-Prem)           Destination (Cloud)
vm-legacy-app        ----ASR---->    vm-legacy-app
Windows Server 2019                  Windows Server 2019
West US                              East US
vm-legacy-app_group                  rg-production-target

Replication Engine: Azure Site Recovery via vault-migration-marco

---

## Technologies Used

- Azure Virtual Machines
- Azure Site Recovery
- Recovery Services Vault
- Azure Migrate
- Azure Virtual Networks
- Windows Server 2019 Datacenter

---

## Project Phases

Phase 1 — Provision Legacy Environment
Deployed vm-legacy-app (Windows Server 2019, Standard_B1s) in West US 
to simulate an on-premises server targeted for migration.

Phase 2 — Build Destination Network
Created vnet-prod-target (10.0.0.0/16) in East US to receive 
the migrated workload.

Phase 3 — Initialize Migration Project
Configured Azure Migrate project mig-project-marco to centralize 
migration tracking.

Phase 4 — Configure Replication
Deployed Recovery Services Vault vault-migration-marco in East US 
and enabled ASR replication from West US to East US. Monitored 
seeding until Protected/Healthy status was confirmed.

Phase 5 — Test Failover
Executed a non-disruptive test failover, spinning up vm-legacy-app-test 
in East US to validate boot and network connectivity before go-live. 
Cleaned up test artifact post-validation.

Phase 6 — Production Cutover
Shut down source VM to prevent new writes, executed live failover, 
and confirmed VM launch in East US.

Phase 7 — Validation
Confirmed vm-legacy-app running in East US inside rg-production-target.

---

## Troubleshooting

Issue 1 — Azure Migrate Replication Unavailable
Azure Migrate no longer exposes a direct Azure-to-Azure VM replication 
path in the current portal. All available options required a physical 
on-premises appliance. Resolved by switching to Azure Site Recovery, 
the production-standard engine for Azure-to-Azure migrations, and 
completing the full replication workflow through a Recovery Services Vault.

Issue 2 — OS Kernel Incompatibility
The initial Ubuntu 20.04 VM ran kernel 6.14.0-1017-azure, which exceeded 
the supported range of ASR's mobility agent (9.66.7640.1), returning 
error 151141. Resolved by reprovisioning the source VM with 
Windows Server 2019 Datacenter, which falls within ASR's verified 
compatibility matrix.

Issue 3 — Residual Disk References Blocking Retry
Failed replication attempts left orphaned disk references in ASR state, 
blocking subsequent jobs with error 150072. Resolved by navigating to 
Replicated Items, executing Disable Replication on the stuck entry, 
and confirming a clean state before retrying.

Issue 4 — Resource Group Region Mismatch
rg-production-target was created in West US 2 instead of East US, 
causing ASR deployment failures. Resolved by deleting the misaligned 
resource group and reprovisioning it in East US before resuming configuration.

Issue 5 — Marketplace Image Access Blocked
A third-party Windows Server image was blocked on the free subscription 
tier. Resolved by selecting the official Microsoft-published 
Windows Server 2019 Datacenter image, which is included at no additional cost.
---
## Key Takeaways
Azure Site Recovery is the current production standard for Azure-to-Azure 
VM replication. OS and kernel compatibility must be verified against the 
ASR support matrix before migration planning. Failed replication jobs 
leave residual state that must be explicitly cleared before retrying. 
Region alignment across all resources is required for ASR to function correctly.
---
## Cleanup
Deleted post-lab: rg-production-target, vm-legacy-app_group, 
rg-asr-vault, NetworkWatcherRG
---
## Author

Marco Asad
Cloud and DevOps Engineer in Training
GitHub: https://github.com/marco28asad
LinkedIn: https://www.linkedin.com/in/marco-asad
