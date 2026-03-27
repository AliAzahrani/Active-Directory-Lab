# Active-Directory-Lab

## Objective

The Active Directory Domain Services (AD DS) project aimed to simulate a realistic corporate network environment. The primary focus was to deploy a Windows Server instance as a Domain Controller, manage centralized identities, and implement security policies (GPOs). This hands-on lab was designed to master the fundamentals of identity management, network service configuration (DNS/DHCP), and troubleshooting system-level integration issues in a virtualized environment.

### Skill Learned

- Domain Controller Deployment: Practical experience in promoting a Windows Server to a Domain Controller and configuring the Forest/Domain structure.
- Identity & Access Management (IAM): Proficiency in creating and managing Users, Groups, and Organizational Units (OUs) to enforce the principle of least privilege.
- Group Policy Implementation: Ability to design and apply GPOs to manage security settings and desktop environments across the domain.
- Network Services Infrastructure: Hands-on configuration of DNS and DHCP services essential for domain connectivity and name resolution.
- Virtualization & Troubleshooting: Enhanced skills in managing virtual environments using VMware, including resolving boot errors and OS installation challenges.

### Tools Used
- Windows Server (2022/2019): Used as the core Operating System for the Domain Controller and Active Directory services.
- VMware Workstation/VirtualBox: The virtualization platform used to host the server and client nodes.
- Active Directory Users and Computers (ADUC): The primary tool for managing the directory database and objects.
- Group Policy Management Console (GPMC): Used to define and deploy security policies across the network.

  ## Steps
  ### Ref 1: Network Topology & SOC Lab Architecture
  
 <img width="422" height="420" alt="Active Directory Diagram" src="https://github.com/user-attachments/assets/9e82f1dc-a10d-4747-8ce4-7ef77e8bd313" />

Description:
The diagram illustrates the logical architecture of a comprehensive SOC/Detection Home Lab designed to simulate real-world attack and defense scenarios. The infrastructure is built on a private network (192.168.1.0/24) and includes the following key components:

- Domain Controller (Active Directory): Running on 192.168.1.12, acting as the central identity management server with Splunk Universal Forwarder and Sysmon installed for deep endpoint visibility and log collection.

- SIEM Layer (Splunk Server): Located at 192.168.1.11, serving as the central log repository and analysis platform for all ingested telemetry.

- Target Workstation (Windows 10): A client machine configured with DHCP, integrated into the AlizDomain, and monitored via Sysmon to capture local artifacts and process telemetry.

- Attacker Node (Kali Linux): Positioned at 192.168.1.145, used to generate malicious traffic and simulate various threat actor techniques against the domain.

- Network Perimeter: All traffic is routed through a virtual switch and router, providing controlled internet access while maintaining strict internal segmentation.

  ### Ref 2: Ubuntu Server Deployment

  <img width="642" height="402" alt="Splunk Server" src="https://github.com/user-attachments/assets/9db46785-a386-40e8-ac8b-fa647d61e6d5" />

 Description: Initial deployment of the Ubuntu Server instance within the virtual environment. This core component serves as a Linux-based node in the network for testing cross-platform connectivity.

  ### Ref 3: Static IP Configuration

  <img width="590" height="402" alt="Splunk Set IP" src="https://github.com/user-attachments/assets/195b71a8-bcfb-4456-b1f1-0b9951ecd817" />
  
  
 Description: Configuring a Static IP address by editing the Netplan configuration files. This ensures consistent network reachability and prevents IP conflicts within the 192.168.1.0/24 subnet.  

### Ref 4: Network Interface verification

<img width="426" height="135" alt="Splunk Set IP 2" src="https://github.com/user-attachments/assets/ecc3a504-52e5-4d37-8e3d-abc5352a64f4" />


Description: Executing the ip a command to verify that the manual configuration was applied successfully. This step confirms the server is now correctly identified on the network with its assigned static address

### Ref 5: Windows Server Installation

<img width="512" height="386" alt="Windows Server 1" src="https://github.com/user-attachments/assets/15505514-c59e-4cf8-bfee-09c3f7df8fe9" />


Description: Deployment of the Windows Server instance, which serves as the backbone of the Active Directory infrastructure. This setup is essential for managing centralized identities and implementing domain-wide security policies.

### Ref 6: VirtualBox Integration on Ubuntu

<img width="466" height="80" alt="installing virtual Box" src="https://github.com/user-attachments/assets/473ce562-4dbd-4a02-b80d-c5b3a311afe3" />

Description: Installing and configuring VirtualBox on the Ubuntu Server to create a nested virtualization environment. This allows for the efficient management of multiple specialized nodes within a single host machine.

### Ref 7: Cross-platform File Sharing (Splunk Deployment)

<img width="356" height="88" alt="Shared folder" src="https://github.com/user-attachments/assets/76daa903-fbf1-4f41-89c2-64efbe0161d8" />

Description: Setting up a Shared Folder on the Ubuntu instance to facilitate the transfer of the Splunk.deb package. This step demonstrates the ability to manage file interoperability between host and guest systems during the deployment of security tools.

### Ref 8:Splunk Service Automation & Persistence

<img width="298" height="64" alt="Splunk start at boot ubuntu" src="https://github.com/user-attachments/assets/ec27fc08-581b-47c1-b90b-18201e266123" />

Description: Configuring Splunk to automatically start during the Ubuntu boot process. Implementing service persistence ensures that the SIEM is always active and monitoring logs without manual intervention after a system restart.

### Ref 9: Sysmon Installation for Advanced Endpoint Visibility

<img width="310" height="186" alt="sysmon install config" src="https://github.com/user-attachments/assets/373835ae-7a57-4640-9f34-e0f7c3b867a9" />

Description: Installing Sysmon (System Monitor) on the Windows nodes to capture detailed system activity. This provides high-fidelity telemetry, including process creations and network connections, which are crucial for threat hunting and incident response.

### Ref 10: Splunk Index Configuration (Endpoint Data)

<img width="399" height="342" alt="adding endpoint index" src="https://github.com/user-attachments/assets/d4d61ffa-e0e9-48bc-b6ba-073d686ffbdc" />

Description: Creating a dedicated Endpoint Index within Splunk. Organizing data into specific indexes optimizes search performance and allows for better data retention management within the SIEM environment.

### Ref 11: Configuring Splunk Data Receiver (Port 9997)

<img width="213" height="176" alt="making splunk receive" src="https://github.com/user-attachments/assets/93c02fcd-29da-46aa-b9b9-d4e1c4f7b59e" />

Description: Setting up the Splunk Indexer to listen on Port 9997. This configuration enables the SIEM to receive encrypted log data from remote Forwarders, establishing a secure communication channel for network-wide telemetry.

### Ref 12: Splunk Universal Forwarder Deployment on Windows Server

<img width="247" height="193" alt="Splunk forwarder in win server" src="https://github.com/user-attachments/assets/e1259379-2a93-497c-8222-6f636b02d1f3" />

Description: Deploying the Splunk Universal Forwarder on the Windows Server (Domain Controller). This lightweight agent is responsible for streaming local logs and Sysmon data directly to the Splunk server for real-time analysis.

### Ref 13: Active Directory Domain Services (AD DS) Installation

<img width="476" height="358" alt="Installing AD DS" src="https://github.com/user-attachments/assets/cfa8a38c-7e73-4de2-b857-b4cff3dbd224" />

Description: Promoting the Windows Server to a Domain Controller by installing and configuring the AD DS role. This establishes the AlizDomain forest and enables centralized network management and security authentication.

### Ref 14: Organizational Structure & User Management (OU Design)

<img width="377" height="166" alt="adding debartments and users" src="https://github.com/user-attachments/assets/6725d939-59b0-4f10-859c-ed3999e916af" />

Description: Designing the directory hierarchy by creating Organizational Units (OUs) for IT, HR, Sales, and Finance. This structure demonstrates the application of managed administrative boundaries and prepares the environment for department-specific Group Policy Objects (GPOs).

### Ref 15: Domain User Authentication & Login Verification

<img width="511" height="384" alt="AD logon" src="https://github.com/user-attachments/assets/99ea207c-f615-4a93-a5eb-01be454ac628" />

Description: Successfully authenticating and logging into a workstation using one of the newly created domain user accounts. This finalizes the end-to-end verification of the Active Directory environment, confirming that the DNS, DHCP, and Domain Controllers are functioning correctly together.

### Ref 16: Attacker Machine (Kali Linux) Subnet Setup

<img width="349" height="276" alt="Linux IP Setting" src="https://github.com/user-attachments/assets/54c06b27-8886-46f6-af25-bb3805d08918" />

Description: Manually configuring the Kali Linux network interface to reside on the same private subnet (192.168.1.0/24) as the targets. This setup simulates an attacker who has gained local network access and is preparing for internal reconnaissance and lateral movement.

### Ref 17: Attacker Network Identity Verification

<img width="320" height="197" alt="Kali IP Setting 2" src="https://github.com/user-attachments/assets/0079361b-0a1b-45ad-b9b4-c36453390b79" />

Description: Verifying the Kali Linux network configuration using the ip a command. This ensures the attacker machine is correctly assigned the static IP (192.168.1.145) to proceed with targeted network attacks.

### Ref 18: Target Host Hardening & Remote Enablement

<img width="292" height="270" alt="enable remote to target machine" src="https://github.com/user-attachments/assets/8113d9e7-3f15-4f67-9524-f83774d884d0" />

Description: Enabling Remote Desktop Protocol (RDP) on the Windows 10 workstation to simulate an enterprise-like attack surface. This step prepares the target for a Brute Force attack simulation, focusing on credential access.

### Ref 19: Simulating Credential Access (Hydra Brute Force)

<img width="406" height="362" alt="Brute force on windows machine success hydra" src="https://github.com/user-attachments/assets/70c4a25b-983f-41d5-ba50-0d6db051d120" />

Description: Executing a Brute Force attack against the RDP service on the target workstation using Hydra. This attack simulates a threat actor attempting to guess user credentials, a common initial access and persistence technique in enterprise environments.

### Ref 20: Detecting Attacker Activity via SIEM Logs (Splunk Analysis)

<img width="303" height="305" alt="Splunk Successful 4625 then 4624 Brute force" src="https://github.com/user-attachments/assets/a89eed07-7d48-42f8-94ee-cc635455cb6d" />

Description: Analyzing ingested logs in Splunk for Windows Event Code 4625 (An account failed to log on). The high volume of Event Code 4625 records from the workstation confirms a successful detection of the brute force attempt. The subsequent appearance of Event Code 4624 indicates a potentially successful logon after multiple failures.

### Ref 21: Threat Intelligence & Attack Attribution

<img width="244" height="293" alt="4624 WorkStation Name AlizKali" src="https://github.com/user-attachments/assets/af71c745-eab9-4b9c-990d-8f4e728df876" />

Description: Examining the details of Event Code 4624 to attribute the attack. The detailed log reveals the Source Workstation Name: ALZ-KALI and the Source Network Address (Attacker IP), matching the earlier configuration of the Kali machine. This analysis successfully identifies the attacker's identity and origin within the virtual network.

## Conclusion
The Active Directory & SOC Automation Lab successfully demonstrates the integration of core IT administration with advanced cybersecurity monitoring. By deploying a fully functional Windows Server environment and securing it with a Splunk SIEM and Sysmon, I created a robust platform for simulating and detecting real-world threats.

### Key Takeaways:
- End-to-End Infrastructure: Built and configured a scalable enterprise-like network from the ground up, including Domain Controllers, Users/OUs, and Linux-based services.
- Threat Visibility: Mastered the flow of security telemetry by configuring Splunk Forwarders and open ports to capture high-fidelity logs for analysis.
- Incident Response & Attribution: Successfully simulated a Brute Force attack and used Event Log Analysis (4625/4624) to identify the attacker’s identity and source, proving the effectiveness of the monitoring setup.
- Technical Resilience: Overcame various virtualization and OS configuration challenges, reinforcing my troubleshooting and problem-solving skills in a complex IT environment.

  












