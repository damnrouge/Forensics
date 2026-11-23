# SCCM / Configuration Manager Lab — Build Log 01

**Date:** 23 November 2026  
**Milestone:** Stand-alone Configuration Manager Primary Site installed  
**Purpose:** Isolated learning and security research lab

## Lab host and topology

- VMware Workstation VM: `LAB-SCCM01`
- OS: Windows Server 2019 Standard (build 17763, x64)
- AD domain: `lab.local` (NetBIOS: `LAB`)
- Lab network: VMware Host-only
- Host-only server IP: `192.168.50.10/24`
- DNS: `192.168.50.10`
- DHCP scope: `192.168.50.100–192.168.50.200`
- VM resources: 4 vCPU, 8 GB RAM, 60 GB virtual disk
- A temporary VMware NAT adapter was added during prerequisite downloading; lab testing should remain isolated.

## Foundation services

Installed and verified:
- Active Directory Domain Services
- DNS
- DHCP (authorized and active scope)
- IIS and required Windows/ConfigMgr prerequisites
- .NET Framework 3.5 and 4.8
- BITS and Remote Differential Compression

Domain administrator lab account: `LAB\\vv`.

## SQL Server

- SQL Server 2019 Enterprise Evaluation
- Default instance: `MSSQLSERVER`
- Database Engine installed
- Windows authentication
- Collation: `SQL_Latin1_General_CP1_CI_AS`
- SQL Server CU32 applied and verified using `SELECT @@VERSION`
- Engine version confirmed: `15.0.4430.1 (RTM-CU32)`
- SQL memory cap configured at 2 GB for this constrained VM

## Configuration Manager media and prerequisites

- Configuration Manager Current Branch 2509 evaluation media
- ODBC Driver 18 installed
- Windows ADK Deployment Tools installed
- USMT installed
- Windows PE ADK add-on installed

## Configuration Manager site installation

- Installation type: Evaluation
- Site: Stand-alone Primary Site
- Site code: `LAB` (as configured during setup)
- Site server / SMS Provider: `LAB-SCCM01.lab.local`
- Site database: `CM_LAB`
- Service Broker port: `4022`
- Management Point installed
- Distribution Point installed
- Client communication configured for HTTP in the site role configuration
- Configuration Manager Console installed locally
- Boot image package setup completed

Setup completed successfully. The prerequisite check showed warnings (including schema extension, WSUS, AD publishing permissions, SQL security mode/memory allocation and BITS); no blocking failures remained at the final check.

## Snapshot / recovery point

Recommended snapshot after successful installation:
`04 - SCCM 2509 Primary Site Installed`

## Next milestones

1. Verify site status and component health in the console.
2. Configure discovery methods deliberately.
3. Prepare a dedicated client VM and join it to `lab.local`.
4. Validate client installation, registration, policy and inventory.
5. Configure PXE on the Distribution Point and test with a dedicated client on the isolated lab network.
6. Develop controlled security exercises covering PXE/OSD exposure, permissions, policy/deployment trust, client behavior, logging and defensive detection.

## Lab safety and limitations

This is a constrained, single-VM lab with AD DS, DNS, DHCP, SQL and ConfigMgr roles sharing 8 GB RAM and a 60 GB disk. It is for learning only—not a production design. Keep PXE and deployment testing isolated and use dedicated test clients.
