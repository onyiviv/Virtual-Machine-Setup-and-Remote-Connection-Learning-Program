Azure Multi-Platform Remote Connectivity & Security Infrastructure Lab
Project Overview
In this lab, I deployed, configured, and secured multi-platform cloud infrastructure within Microsoft Azure. I established secure remote management pipelines to both a Linux environment (via SSH) and a Windows Server environment (via RDP).

The core focus of this project was enforcing the Principle of Least Privilege by using stateful firewall policies to isolate management interfaces from public exposure and unauthorized access.

1. Network Security Group (NSG) Configuration Details
To protect my virtual machines from automated internet brute-force attacks, I modified the default inbound network security rules. Instead of leaving the management ports open to the entire internet (Source: Any), I locked down ingress traffic to allow connections exclusively from my local workstation's public IP address using a strict /32 CIDR constraint.

Implemented Inbound Traffic Rules:
Priority,Name,Port,Protocol,Source,Destination,Action,Purpose
300,Allow-SSH-From-MyIP,22,TCP,My_Workstation_IP/32,VirtualNetwork,Allow,Restricted Linux Secure Shell Management
310,Allow-RDP-From-MyIP,3389,TCP,My_Workstation_IP/32,VirtualNetwork,Allow,Restricted Windows Remote Desktop Management
65500,DenyAllInbound,*,*,*,*,Deny,Default Global Inbound Block


Changing the Source property from Any to my specific IP address successfully resolved the public vulnerability warnings raised natively by the Azure Portal interface.

2. Infrastructure Inventory & Connection Endpoints
I tracked and monitored the following infrastructure parameters within my deployment boundary:

Resource Group: gl-ship-prod-inc-rg

Target Cloud Region: Central India

Administrative Username: azureuser

Virtual Machine Profiles:
Asset Name,Target Operating System,Public IPv4 Endpoint,Private IPv4 Address,Authentication Type,Security Asset Used
gl-ship-prod-ubuntu,Linux (Ubuntu 24.04 LTS),20.244.25.53,10.0.0.5,Asymmetric Key Pair,gl-ship-prod-inc-rg.pem
gl-ship-prod-windows,Windows Server 2022,20.244.x.x,10.0.0.x,Alphanumeric Password,Complex Password String

Remote Execution Protocols & Verification Walkthrough
Part A: Establishing the Linux Connection
Directory Navigation: I opened a local Windows PowerShell terminal and changed directories to my local folder containing my downloaded private key module:
cd ~\Downloads
Tunnel Initialization: I initiated the native Secure Shell client, utilizing the identity flag (-i) to map my private cryptographic credential file against the remote host endpoint:
ssh -i .\gl-ship-prod-inc-rg.pem azureuser@20.244.25.53
Environment Verification: Once inside the remote shell, I ran the following commands to inspect system configuration details:
# Displays the verified remote host network identity
hostname

# Prints metadata regarding the active Ubuntu distribution layer
cat /etc/os-release

Part B: Establishing the Windows Connection
Launch Client: I launched the native Windows Remote Desktop Connection client (mstsc.exe).

Target Mapping: I entered the public IP address of my Windows VM into the Computer field and clicked Connect.

Identity Authentication: When prompted, I provided my administrative username (azureuser) and input my secure password.

Environment Audit: I accepted the default self-signed security certificate to load the graphical user interface (GUI) and opened Server Manager to confirm successful system initialization.

Part C: Remote Session Management
To ensure proper resource capacity protection and prevent detached, dangling background channels from creating potential session-hijacking vectors, I explicitly terminated my remote lifecycles:

Linux Terminal: Executed the exit command string to safely drop my asymmetric secure tunnel.
Windows Desktop: Invoked the Start Menu, clicked my user profile token, and clicked Sign Out to explicitly release all active server compute handles.

4. Comprehensive Engineering Troubleshooting Log
During deployment, I encountered several common cloud configuration hurdles. I analyzed the root causes and implemented the following mitigation strategies:

Failure Signature Identified,Technical Root Cause Analysis,Corrective Mitigation Strategy
Remote Desktop can't connect... (RDP Timeout),Attempted cross-protocol transport connection by directing a Windows RDP client (mstsc) at a native Linux kernel listening strictly on a different subsystem interface.,Restructured the administrative connection string strategy to call an SSH transport loop via terminal properties targeting Port 22.
Unexpected token ... Expression or statement,The raw alphanumeric cryptographic data contents inside the .pem key file were pasted directly into the execution prompt layer.,Flushed the active session command buffer and wrapped the syntax properly to parse the key file link reference via the -i parameter flag.
Permission denied (publickey),The client terminal triggered a standard login hook across the public IP without passing reference identifiers pointing to the mandatory server security token.,Appended the missing argument parameters to provide the secure cryptographic file object directly inside the connection utility string: ssh -i .\gl-ship-prod-inc-rg.pem.


Visual Proof of Performance
Network Security Group Configuration:Network Security Group verification showing management rules locked down cleanly away from public internet exposure.

Successful SSH Linux Shell Terminal Connection:uccessful authentication banner showing terminal interaction within the remote azureuser@gl-ship-prod-ubuntu environment.

Successful Windows Server RDP Interface Session:Graphical verification showing active administrative control plane access inside the Windows Server desktop environment.[virtual machine.txt](https://github.com/user-attachments/files/29092876/virtual.machine.txt)
[virtual machine.txt](https://github.com/user-attachments/files/29092868/virtual.machine.txt)
# Virtual-Machine-Setup-and-Remote-Connection-Learning-Program
All cloud computing related work -Virtual Machine Setup and Remote Connection Learning Program
# Azure Remote Connectivity and Security Deployment Lab

## Project Overview
This project demonstrates the deployment, management, and secure configuration of multi-platform cloud infrastructure within Microsoft Azure. It details the establishment of isolated, secure remote access tunnels to both a Linux kernel distribution (via SSH) and a Windows Server operating system (via RDP) implementing industry-standard security constraints.

---

## 1. Network Security Group (NSG) Configuration Details
To implement the **Principle of Least Privilege**, the standard internet-wide inbound routing paths (`Source: Any`) were eliminated. Individual ingress rules were constructed to bind traffic access exclusively to the administrator's current public workstation IP footprint (`/32` CIDR constraint).

### Implemented Inbound Traffic Rules Matrix:
| Priority | Name | Port | Protocol | Source | Destination | Action |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 300 | Allow-SSH-From-MyIP | 22 | TCP | [Your_Workstation_IP]/32 | VirtualNetwork | Allow |
| 310 | Allow-RDP-From-MyIP | 3389 | TCP | [Your_Workstation_IP]/32 | VirtualNetwork | Allow |
| 65500 | DenyAllInbound | * | * | * | * | Deny |

---

## 2. Cloud Infrastructure Endpoints & Directory
The active assets deployed within this architecture comprise the following cloud parameters:

### Resource Group: `gl-ship-prod-inc-rg`
### Asset 1: Linux Subsystem
* **Virtual Machine Name:** `gl-ship-prod-ubuntu`
* **Operating System:** Ubuntu Server 24.04 LTS
* **Public Endpoint IP:** `20.244.25.53`
* **Administrative Identity:** `azureuser`
* **Authentication Asset:** Asymmetric Private Key File (`gl-ship-prod-inc-rg.pem`)

### Asset 2: Windows Subsystem
* **Virtual Machine Name:** `gl-ship-prod-windows`
* **Operating System:** Windows Server 2022 Datacenter
* **Public Endpoint IP:** [Your_Windows_VM_Public_IP]
* **Administrative Identity:** `azureuser`
* **Authentication Asset:** Complex Alphanumeric Administrative Password

---

## 3. Remote Execution Protocols

### Linux Secure Shell (SSH) Execution Flow
Connection achieved through Windows PowerShell utilizing an identity flag path link targeting the cryptographic key:
```powershell
cd ~\Downloads
ssh -i .\gl-ship-prod-inc-rg.pem azureuser@20.244.25.53
