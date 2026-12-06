<p align="center">
<img src="https://i.imgur.com/Ua7udoS.png" alt="Traffic Examination"/>
</p>

<h1>Network Security Groups (NSGs) and Inspecting Traffic Between Azure Virtual Machines</h1>
In this tutorial, we observe various network traffic to and from Azure Virtual Machines with Wireshark as well as experiment with Network Security Groups. <br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Various Command-Line Tools
- Various Network Protocols (SSH, RDP, DNS, DHCP, ICMP)
- Wireshark (Protocol Analyzer)

<h2>Operating Systems Used </h2>

- Windows 11 (25H2)
- Ubuntu Server 24.04

<h2>High-Level Steps</h2>

- Create 2 Virtual Machines within the same Virtual Network / Subnet
- Observe ICMP Traffic while attempting to ping Linux VM from Windows VM
- Configure a Firewall to block ICMP Traffic and observe command line ping activity
- Observe SSH Traffic once connected to Ubuntu VM using Secure Shell (SSH)
- Observe DHCP Traffic while issuing Windows VM new IP Address
- Observe DNS Traffic while DNS querying
- Observe Remote Desktop Connection Traffic

<h2>Actions and Observations</h2>

<h3>Step 1: Create Virtual Machines in a Virtual Network.</h3>
 <p>A. In Microsoft Azure create a Resource Group (RG-Network-Activites).</p>
 

<img width="1405" height="267" alt="image" src="https://github.com/user-attachments/assets/060d79b4-df76-4b05-a67e-b6d05336d195" /><br>

 
 <p>B. Create a Virtual Machine for Windows 11 (windows-vm) and select the Resource Group you made.</p>
 <p>- While creating VM allow for Virtual Network to be created.</p>
 <p>- While creating VM keep same region as Resource Group.</p><br>
 <p>C. Create a Virtual Machine for Ubuntu 24.04 (linux-vm).</p>
 <p>- While creating Ubuntu VM select same Resource Group, Virtual Network, and Region as Windows VM.</p>
 <p>- While creating use Authentication type: username/password (create your credentials).</p>
 
 <p>
<img width="1686" height="620" alt="Screenshot from 2026-12-05 15-04-11" src="https://github.com/user-attachments/assets/ba01a67d-b66a-4a57-a6e9-afccbf193b57" />
</p>


<h3>Step 2: Observe ICMP Traffic.</h3>

<p>A. Use Remote Desktop Connection in menu and connect to Windows VM using it's public IP address.</p>
 <p>- Enter the credentials you created</p>
<img width="426" height="267" alt="image" src="https://github.com/user-attachments/assets/0c7bfd10-d3ab-442f-a380-bedf05881b92" /><br>


<p>B. In Windows VM download and install <a href="https://www.wireshark.org/download.html">Wireshark</a>.</p>
<p>- While creating VM keep same region as Resource Group.</p><br>

 <p>C. Create a Virtual Machine for Ubuntu 24.04 (linux-vm).</p>
 <p>- While creating Ubuntu VM select same Resource Group, Virtual Network, and Region as Windows VM.</p>
 <p>- While creating use Authentication type: username/password (create your credentials).</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />
