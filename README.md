# Secure Azure Services and Workloads with Microsoft Defender for Cloud

## Overview
This project demonstrates the configuration and operational use of Microsoft Defender for Cloud to secure Azure workloads. The lab simulated a real-world scenario in which cloud resources must be monitored, hardened, and protected against threats using Microsoft’s extended detection and response (XDR) platform. 

The objectives were to enable Defender for Cloud’s advanced security plans, configure automated provisioning and monitoring, enforce just-in-time (JIT) access for virtual machines, enable file integrity monitoring (FIM), and ensure guest configuration compliance through Azure Policy. These steps reflect enterprise practices for maintaining a secure and compliant cloud environment.

**Credential:** [Microsoft Applied Skills – Secure Azure services and workloads with Microsoft Defender for Cloud](<https://learn.microsoft.com/en-gb/users/joelamoaniokanta-1857/credentials/669386eecb103f72?ref=https%3A%2F%2Fwww.linkedin.com%2F>)

---

## Objectives
- Enable and configure Defender for Cloud security plans across workloads (VMs, Storage, SQL, Key Vault, App Services).  
- Configure auto-provisioning of the Azure Monitor Agent for continuous telemetry.  
- Define security contacts and enable alert notifications.  
- Harden access to virtual machines with Just-in-Time (JIT) access control.  
- Enable file integrity monitoring for Windows registry changes.  
- Deploy the Guest Configuration agent to all VMs using Azure Policy.  
- Demonstrate enterprise-grade governance and compliance monitoring.

---

## Architecture
- **VM1 (Windows)** – target workload requiring secure access controls.  
- **Defender for Cloud** – centralised dashboard for secure posture management and threat protection.  
- **Azure Policy** – governance framework used to deploy Guest Configuration extensions.  
- **Log Analytics workspace** – connected for telemetry and monitoring.  

## Flow of operations:  
- **VM1 → Defender for Cloud (plans, JIT, FIM)
- **Defender for Cloud → Azure Monitor (logs, telemetry)
- **Azure Policy → Guest Configuration Agent deployed to VM1
- **Security contacts → Alert notifications sent to SOC team

---

## Tools Used
- Microsoft Defender for Cloud  
- Azure Monitor Agent (AMA)  
- Just-in-Time VM Access  
- File Integrity Monitoring (FIM)  
- Azure Policy and Guest Configuration  
- Log Analytics Workspace  

---

## Configuration and Implementation

### 1. Enabling Defender Plans
- In Defender for Cloud → Environment Settings, the following plans were enabled:  
  - Servers  
  - Storage  
  - SQL databases  
  - Key Vault  
  - App Service  
  - Container registries  
  - Kubernetes  
  - Resource Manager  
  - DNS  

- These plans enable advanced threat detection, posture management, and compliance assessment across workloads.  
- **Security contacts** were configured with email notifications to ensure SOC analysts receive alerts.  
- Auto-provisioning of the **Azure Monitor Agent** was enabled, ensuring telemetry is collected from all connected workloads.  
---

### 2. Just-in-Time (JIT) VM Access
- JIT was initially unavailable for VM1 because no Network Security Group (NSG) was attached.  
- An NSG was created and associated with VM1’s NIC, enabling Defender for Cloud to apply JIT policies.  
- JIT configuration for VM1:  
  - Port: TCP 3389 (RDP)  
  - Allowed source IPs: Per request (not permanently open to all)  
  - Maximum access duration: 1 hour  

**Observation:**  
By enforcing JIT, permanent RDP exposure was eliminated. Access must now be explicitly requested and approved, reducing the attack surface for brute force and credential stuffing attempts.

---

### 3. File Integrity Monitoring (FIM)
- In Defender for Cloud → Data Collection:  
  - **Windows registry monitoring** was enabled.  
  - **Windows file monitoring** and **Linux file monitoring** were left disabled.  

- This ensures changes to sensitive registry keys are logged and alerted, helping detect persistence mechanisms or malicious configuration changes.  

**Observation:**  
The UI only allowed disabling by deletion rather than toggling, which caused initial confusion. Correct configuration was achieved by explicitly enabling only the Windows registry monitoring entry.

---

### 4. Guest Configuration Agent
- An Azure Policy assignment was created to **Deploy prerequisites to enable Guest Configuration**.  
- Scope: subscription-level, covering all VMs.  
- Remediation tasks were enabled, ensuring the extension was deployed to existing VMs, not just new ones.  
- This ensures compliance with baseline configuration policies can be audited continuously.  

---

## Findings
- **Defender plans enabled:** All relevant workloads were covered, ensuring advanced detection across compute, storage, and identity resources.  
- **Just-in-Time VM access enforced:** VM1 no longer had permanent inbound RDP access, reducing exposure to external threats.  
- **File Integrity Monitoring operational:** Windows registry changes were monitored, providing visibility into potential persistence attacks.  
- **Guest Configuration agent deployed:** All VMs were automatically compliant with baseline governance policies.  

---

## Lessons Learned
- Defender for Cloud provides effective posture management but requires foundational components (e.g., NSGs) to function correctly.  
- JIT access illustrates the importance of **principle of least privilege** and dynamic exposure management in the cloud.  
- File Integrity Monitoring must be scoped correctly to balance security visibility with operational noise.  
- Azure Policy with remediation ensures consistent security baselines without requiring manual intervention.  

---

## Outcomes
- Implemented secure access, monitoring, and compliance controls across Azure workloads.  
- Hardened VM1 against remote access attacks by removing always-on RDP.  
- Improved visibility into registry-level changes that could indicate compromise.  
- Demonstrated governance-as-code by enforcing Guest Configuration agent deployment automatically.  
- Built practical experience mapping cloud security tools to SOC monitoring and compliance workflows.  

---

## Why This Matters
In production environments, attackers often exploit weak VM access controls, misconfigured monitoring, or lack of governance enforcement. This lab demonstrates the ability to:  
1. **Reduce attack surface** (JIT access instead of permanent exposure).  
2. **Enable continuous monitoring** across workloads via Defender for Cloud plans.  
3. **Detect persistence attempts** with File Integrity Monitoring.  
4. **Ensure compliance** using Azure Policy and Guest Configuration.  

These are the same processes used by enterprise SOC and cloud security teams to protect critical workloads in Azure.

---

## Credential
[Microsoft Applied Skills – Secure Azure services and workloads with Microsoft Defender for Cloud](<https://learn.microsoft.com/en-gb/users/joelamoaniokanta-1857/credentials/669386eecb103f72?ref=https%3A%2F%2Fwww.linkedin.com%2F>)
