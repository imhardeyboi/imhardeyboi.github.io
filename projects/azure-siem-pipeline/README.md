# Cloud Visibility Architecture: Engineering an Azure SIEM Pipeline

By Adebayo

## Overview

This project designed and implemented a cloud-based security monitoring architecture using Microsoft Azure. Windows and Ubuntu virtual machines were deployed and integrated with a Log Analytics workspace, and Microsoft Sentinel was enabled to provide centralized security monitoring and analysis. Azure Monitor Agent (AMA) was deployed to both endpoints to collect Azure Activity Logs, Windows Security Events, and Ubuntu Syslog data. Data Collection Rules (DCRs) were configured to manage and optimize log collection, and KQL queries confirmed successful ingestion of security telemetry from both virtual machines.

The project established a foundational cloud SOC monitoring pipeline supporting security analytics, threat hunting, and incident investigation.

Project page: https://imhardeyboi.github.io/azure-siem-pipeline.html

## Architecture

- **Resource Group:** "Omega", created to logically organize all project resources and simplify lifecycle management.
- **Endpoints:** a Windows VM (`omegawindows1`) and an Ubuntu VM (`OmegaUbuntu`), deployed in the same region for easy communication.
- **Networking:** Virtual Network (VNet), subnet, public IP address, and Network Interface Card (NIC) provisioned during deployment; Network Security Group (NSG) rules reviewed and configured to restrict unnecessary inbound access while allowing administrative connectivity.
- **Log repository:** Log Analytics Workspace "OmegLAW", the primary repository for security telemetry.
- **SIEM:** Microsoft Sentinel enabled on the Log Analytics workspace to aggregate, correlate, and analyze collected security events.
- **Telemetry collection:** Azure Monitor Agent (AMA) on both VMs, governed by Data Collection Rules (DCRs).

## Implementation Steps

### 1. Azure Infrastructure Deployment

A free Azure subscription was created, followed by the dedicated Resource Group "Omega". The Windows and Ubuntu virtual machines were deployed as the monitored endpoints, with administrator accounts configured and an inbound port rule for RDP (3389). Networking resources (VNet, subnet, public IP, NIC) were provisioned, NSG rules were reviewed to restrict unnecessary inbound access while allowing administrative connectivity, and connectivity testing confirmed successful access to the virtual machine using Remote Desktop Protocol (RDP). This established the foundational infrastructure required for centralized monitoring and security analytics.

### 2. Log Analytics Workspace and Microsoft Sentinel Deployment

A Log Analytics Workspace named "OmegLAW" was provisioned as the primary repository for security telemetry collected from monitored resources. Microsoft Sentinel was then enabled on the workspace, providing the centralized security information and event management (SIEM) platform used to aggregate, correlate, and analyze collected security events. This created a cloud-native monitoring architecture supporting centralized log collection, security event correlation, threat hunting, incident investigation, and security analytics.

### 3. Azure Monitor Agent Deployment and Telemetry Collection

Azure Monitor Agent (AMA) was deployed on both the Windows and Ubuntu virtual machines and associated with the Log Analytics Workspace to begin transmitting telemetry securely to Azure services. Three telemetry sources were configured:

- **Azure Activity** logs, to collect and analyze audit logs from Azure resources for monitoring and investigating security threats, troubleshooting, and regulatory compliance.
- **Windows Security Events** from the Windows VM, ingested into the unified platform.
- **Syslog** from the Ubuntu VM, centralizing log collection for monitoring, analysis, and compliance.

### 4. Data Collection Rule Configuration

To optimize log collection and reduce unnecessary ingestion costs, Data Collection Rules (DCRs) were configured on both VMs:

- **Windows VM:** DCR configured to collect all Windows security event logs.
- **Ubuntu VM:** DCR configured to collect the LOG_ALERT, LOG_AUDIT, LOG_AUTH, LOG_SYSLOG, and LOG_USER facilities.

### 5. KQL Verification of Log Ingestion

KQL queries in Microsoft Sentinel confirmed successful ingestion from both endpoints: 10 Windows security events and 10 Ubuntu system events generated in the previous 24 hours were returned, verifying the end-to-end pipeline from endpoint to SIEM.

## Recommendations

- Implement additional Data Collection Rules to collect process creation events, PowerShell logs, Windows Defender telemetry, and security audit logs.
- Continue refining KQL-based threat hunting queries to expand detection coverage.
- Monitor ingestion performance and volume to maintain effective, cost-efficient security operations.

## Skills and Tools Demonstrated

- Microsoft Azure infrastructure deployment (Resource Groups, Virtual Machines, VNet, NSG)
- Log Analytics workspace design and management
- Microsoft Sentinel SIEM deployment
- Azure Monitor Agent (AMA) deployment
- Data Collection Rules (DCRs) for Windows Security Events and Linux Syslog
- KQL querying for log verification and threat hunting foundations
- Cloud SOC monitoring architecture

📄 [Full report (PDF)](./azure-siem-pipeline-report.pdf)
