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
 

<img width="1405" height="267" alt="image" src="https://github.com/user-attachments/assets/060d79b4-df76-4b05-a67e-b6d05336d195" /> <br><br>

 
 <p>B. Create a Virtual Machine for Windows 11 (windows-vm) and select the Resource Group you made.</p>
 <p>- While creating VM allow for Virtual Network to be created.</p>
 <p>- While creating VM keep same region as Resource Group.</p><br>
 <p>C. Create a Virtual Machine for Ubuntu 24.04 (linux-vm).</p>
 <p>- While creating Ubuntu VM select same Resource Group, Virtual Network, and Region as Windows VM.</p>
 <p>- While creating use Authentication type: username/password (create your credentials).</p>
 
 <p>
<img width="1686" height="620" alt="Screenshot from 2026-12-05 15-04-11" src="https://github.com/user-attachments/assets/ba01a67d-b66a-4a57-a6e9-afccbf193b57" />
</p> <br> <br><br> <br>


<h3>Step 2: Observe ICMP Traffic.</h3>

<p>A. Use Remote Desktop Connection in menu and connect to Windows VM using its public IP address.</p>
 <p>- Enter the credentials you created</p>
<img width="426" height="267" alt="image" src="https://github.com/user-attachments/assets/0c7bfd10-d3ab-442f-a380-bedf05881b92" /> <br><br>


<p>B. In Windows VM download and install <a href="https://www.wireshark.org/download.html">Wireshark</a>.</p>
<br>

 <p>C. Start a packet Capture</p>
 <p>- Filter for ICMP Traffic</p>

<img width="777" height="364" alt="icmp filter" src="https://github.com/user-attachments/assets/2478d5c9-0242-4c7e-a8fd-0a645fc25e0c" /> <br><br><br><br>


 <p>D. Get Private IP Address from Ubunutu VM and ping from Windows VM using command line or PowerShell.</p>
 <p>- Observe ping activity in Wireshark.</p>

<img width="1038" height="737" alt="ICMP Traffic ping" src="https://github.com/user-attachments/assets/2e18a767-b7c6-4124-9577-00251cb6f61c" /> <br><br><br><br>

 <p>E. Ping a public website in PowerShell and watch activity in Wireshark</p>
 <img width="1011" height="731" alt="ping google Wireshark ICMP" src="https://github.com/user-attachments/assets/a9e2ba65-d48f-4c8d-8ef9-239ee1d4320c" />
<img width="830" height="358" alt="ping google ICMP" src="https://github.com/user-attachments/assets/d7baa2a2-2570-4ba2-8be7-e0e3cff06331" /><br><br><br><br>

<h3>Step 3: Observe ICMP Traffic After Configuring Network Security Group</h3>

 <p>A. Execute a non stop ping from Windows VM to Ubuntu VM using:</p>
 <p><code>ping "private address" -t</code></p><br>

<img width="1013" height="865" alt="perpetual NSG ping before" src="https://github.com/user-attachments/assets/2afeff0d-d54b-40d3-bbc0-99bb44cc8987" /> <br><br>



 <p>B. Go in Azure to your Ubuntu Vm's Network Security Group and disable incoming ICMP Traffic</p>
 <p>- Observe Traffic in Wireshark.</p>
 <img width="1742" height="924" alt="Block ICMP after" src="https://github.com/user-attachments/assets/e57a186a-bee9-48e2-b6a9-0c271e5c82cd" /> <br><br>

 <p>C. Remove block on incoming ICMP Traffic and observe Traffic.</p>
 <p>- Traffic should start working again.</p> <br><br><br><br>

<h3>Step 4: Observe SSH Traffic</h3>
  <p>A. Filter for SSH Traffic</p>
 <img width="374" height="164" alt="SSH Filter" src="https://github.com/user-attachments/assets/d05efa68-6d65-4476-95a6-f76fddad8f8a" /> <br><br>

  <p>B. From Windows VM PowerShell, SSH into Ubuntu VM.</p>
   <p>- Use <code>ssh "username-you-created"@"private address"</code>.</p> 
   <p>- Enter password you created (will be invisible).</p> 
   <p>- Enter commands and Observe SSH traffic in Wireshark.</p>
   <img width="1500" height="864" alt="SSH Traffic" src="https://github.com/user-attachments/assets/255289c0-83fb-493c-b4b0-6fab2a3fdd8b" /> <br><br>
   <p>C. Exit SSH using "exit" and press Enter.</p>
   <img width="1522" height="840" alt="exit ssh pshell" src="https://github.com/user-attachments/assets/40cd250a-6436-49e6-aa5d-afb6711494e6" /> <br><br><br><br>


   <h3>Step 5: Observe DHCP Traffic</h3>
   <p>A. Filter for DHCP Traffic using "udp.port == 67 || udp.port == 68".</p>
   <img width="538" height="165" alt="DHCP port filter" src="https://github.com/user-attachments/assets/a01b595d-528f-41b4-ac3f-ec744bf61889" /> <br><br>
   <p>B. Run command <code>ipconfig /release; ipconfig /renew</code> (Windows VM may disconnect and reconnect due to new IP being assigned).</p>
   <p>- Observe DHCP Traffic (Windows VM reaching out to DHCP to obtain new IP Address).</p>
   <img width="963" height="736" alt="Broadcast DHCP Traffic" src="https://github.com/user-attachments/assets/a266032f-8791-4bd9-9454-d6802c3e3a23" /> <br><br><br><br>

   <h3>Step 6: Observe DNS Traffic</h3>
   <p>A. Filter for DNS Traffic using "tcp.port == 53 || udp.port == 53".</p>
   <img width="543" height="171" alt="dns filter" src="https://github.com/user-attachments/assets/f9a0b188-475b-4163-97dd-5ac1a3f1d3c0" /> <br> <br>
   <p>B. Run "nslookup apple.com" to find what its IP Address is.</p>
   <p>- Observe DNS Querying Traffic.</p>
   <img width="1600" height="791" alt="DNS Traffic nslookup" src="https://github.com/user-attachments/assets/6806bf90-2cc9-4f5b-8b6e-4627387d8ae8" /> <br><br><br><br>

   <h3>Step 7: Observe Remote Desktop Connection Traffic.</h3>
   <p>A. Filter for RDP Traffic using "tcp.port == 3389".</p>
   <img width="282" height="82" alt="RDP filter" src="https://github.com/user-attachments/assets/abee9e8e-5a43-405b-8940-9542a70d31a4" /> <br><br>
   <p>B. Observe the RDP Traffic, you can see constant packets occurring due to the Remote Desktop Connection using a live connection.</p>
   <img width="1249" height="531" alt="RDP Traffic constant" src="https://github.com/user-attachments/assets/c038eac0-d1c6-4238-8d91-2bb13d8f4e57" /> <br><br>
   <p>C. You can now kill the Remote Desktop Connection.</p>
   <p>C. In Azure, delete the Resource Group "RG-Network-Activites" and verify its deletion.</p>



   
   





 
  


 

