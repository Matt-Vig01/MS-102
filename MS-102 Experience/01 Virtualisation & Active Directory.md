<h1 align="center">
  Virtualisation with Hyper-V
</h1>
<p align="justify">
An important skill I acquired leading up to setting up an On-premise Active Directory Server was the creation of a VM or 'Virtual Machine' using Microsoft's in-house Hyper-V technology. The process involved creating two machines: One acting as the Windows server itself & the second as a Windows 10 PC client that was later promoted to the Role of Domain Controller. The screenshots below highlight the steps to successfully creating a VM with the application.
</p>

<p align="center"><strong>N.B The tutorial  in the following screenshots in this lab were performed on a personal home lab and not at Bruxelles Formation DigiCity. The labs were performed with limited hardware capabilities, therefore not all features were available.</strong> </p>



# Disk partitioning process
<figure>
 <img width="1920" height="1080" alt="Screenshot (35)" src="https://github.com/user-attachments/assets/9212da06-0a44-477e-bab8-755fbe1b2a5f" />
 <figcaption>
   
   *Figure 1:* Shrinking the volume of an existing SSD.
     </figcaption>
</figure>

# Folder structure:
- Within the SSD, create 2 folders: ***CONFIG & HDD.*** These folders are used to store VM ***virtual components***

# VM Setup with Hyper-V
## Core hardware requirements
- Processor: 1.4 GHz 64-bit x64 CPU supporting NX, DEP, CMPXCHG16b, LAHF/SAHF, PrefetchW, SLAT (Intel EPT or AMD NPT), SSE4.2, and POPCNT.
- Memory (RAM): 2 GB minimum (4 GB recommended for Desktop Experience); ECC memory is typically used on physical server hosts.
- Storage: 32 GB minimum available disk space on the OS volume, with extra space needed for paging/dump files on systems with over 16 GB of RAM.
- Network: At least one 1 Gbps Ethernet network adapter.
- Peripherals & Firmware: Super VGA (1024×768) or better display, keyboard, mouse, and internet access.

**Sourced from:** [Microsoft Learn-Hyper-V Documentation](https://learn.microsoft.com/en-us/windows-server/get-started/hardware-requirements?tabs=cpu&pivots=windows-server-2025) 
  
  # Creating a VM
 ## Step 1:
<figure>
<img width="1920" height="1080" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/6de7f241-566a-4680-8d38-3a4d1e9b9dd6" />
 <figcaption>
   
   *Figure 2:* Right-click on your local machine and select, hover over ***New*** and click ***Create Virtual Machine.***  
     </figcaption>
</figure>

## Step 2:
<figure>
<img width="1920" height="1080" alt="Screenshot (40)" src="https://github.com/user-attachments/assets/4f17bdf5-1aea-4828-aac9-313fd9b8926b" />
<figcaption>
  
  *Figure 3:* Specify the ***name and storage location*** of your VM. Place it in the ***DC01/CONFIG*** folder path that was created on your storage device.
  </figcaption>
</figure>


**Pro tip:** Disable checkpoints to avoid any technical inconvieniences.

## Step 3:
<figure>
<img width="1920" height="1080" alt="Screenshot (42)" src="https://github.com/user-attachments/assets/5c4d8d7d-1a81-4bb7-a754-d31b86e06e5d" />
<figcaption>
   
   *Figure 4:* ***Generation 2*** was selected for this VM setup as it supports newer & more modern virtualisation features.
     </figcaption>
</figure>

## Step 4:
<figure>
<img width="548" height="409" alt="VM Setup 4" src="https://github.com/user-attachments/assets/2e5af198-addb-4cbe-9067-d3eb4d2739df" />
<figcaption>
   
   *Figure 5:* **4 GB** of dynamic host RAM were assigned, keeping it dynamic stops unnecessary resource usage keeping the VM light-weight. 
</figure>

# Step 5:
<figure>
<img width="537" height="405" alt="VM Setup 5" src="https://github.com/user-attachments/assets/7d5ee4f6-a35a-486b-aefc-4f4e8823b924" />
<figcaption>
   
   *Figure 6:* Configure your VM's Network & select ***Default switch*** In the case of this lab, a Virtual switch was created in order to join both the Server and PC client.
</figure>

# Step 6:
<figure>
<img width="538" height="406" alt="VHD" src="https://github.com/user-attachments/assets/5bf3fb08-06d5-4bb7-9add-3df3613b092e" />
<figcaption>
   
   *Figure 7:* **80 GB** were allocated as space the VM's VHD (Virtual Hard Drive) this is configured to take up space as ***'Dynamic'*** to only take the space it needs
</figure>


  # Step 7:
  <figure>
<img width="1920" height="1080" alt="Screenshot (46)" src="https://github.com/user-attachments/assets/b4e98e54-4b16-43d8-ba36-dc5a4a8a1c1c" />
<figcaption>
   
   *Figure 8:* **Review** your configuration & click ***'Finish'***
</figure>

# Windows Server & Active Directory installation
In the following steps, install the operating system as you would, installing it is as Windows 10 on a PC or Laptop. **N.B Be sure to select Windows Server 2022 with the Desktop Experience, this will provide you with the necessary GUI needed to navigate the OS.

<h1 align="center">
  Setting up & preparing your Network environments
  </h1>
  
  I successfully created my Virtual Switch via Hyper-V's **Virtual Switch Manager** for the purposes of the lab. This process allows the connection of the Windows Server & the Windows 10 PC client. The example screenshot    below is a display of the information I used to join the server to my virtual switch:
  
<img width="392" height="102" alt="Ipconfig" src="https://github.com/user-attachments/assets/60d2e2e6-6b00-4117-8d61-47771ab238bc" />

*Figure 9:* To view your Internet Protocol Configuration, use the following command line in CMD: ***ipconfig.*** For a more detailed overview of this configuration use: ***ipconfig/all.***
</figure>

# On the Windows Server
From within the control panel, select the following options:
1. ***Network & Internet***
2. ***Network & Sharing centre***
3. ***LAN Connections*** (LAB Network in my case)
4. In the ***vEthernet LAB Network status*** pane, select ***properties***
5. Select ***Internet Protocol Version 4 - TCP/IPv4***, next click on ***Properties***
 <figure>    
<img width="309" height="347" alt="Screenshot 2026-11-26 191835" src="https://github.com/user-attachments/assets/3660870d-6071-49de-8102-79068e7bb0d5" />
<figcaption>
   
   *Figure 10:* Select the **Use the following IP address** box & input the the IP address & subnet mask (obtained via 'ipconfig) in the previous. In the **preferred DNS field**, input the same IP address.
</figure>

# Windows Server Manager
 <figure>
<img width="563" height="457" alt="Screenshot 2026-11-26 170001" src="https://github.com/user-attachments/assets/89812749-aa41-4ce4-9f18-74af5bfbd582" />
<figcaption>
   
   *Figure 11:* In the Server Manager App, select **Local Server** in the left-hand pane. Make the following changes:
   1. Rename your server by clicking on its ***current name*** This will prompt a ***restart***
   2. Change the ***time zone*** to your ***correct location.***
   3. Make sure to download and install the **latest Windows updates & security patches.**
   4. The ***Firewall*** for this lab was later set to ***'off'*** for the purposes of the lab.
   5. Make sure that ***Remote Desktop*** is ***enabled***
</figure>
 
 
 
 
 
 <figure>  
<img width="946" height="503" alt="Promote" src="https://github.com/user-attachments/assets/96b951ae-6968-448d-9fd7-c521bc9d4f53" />
<figcaption>
   
   *Figure 12:* The application opens up on start-up. Click on ***Manage*** then ***Add Roles & Features*** on the top right of the app window, this will open up the wizard shown in the exibit below.
</figure>

 <figure> 
<img width="953" height="503" alt="Screenshot 2026-11-26 195504" src="https://github.com/user-attachments/assets/14d2a5d2-c36b-4163-a206-9902b1076514" />
<figcaption>
   
   *Figure 13:* In the configuration select ***'Active Directory Domain Services'*** & ***'DNS Services'*** add-ons. This exhibit shows the final configuration details.
</figure>

 <figure> 
<img width="27" height="27" alt="Screenshot 2026-11-26 194124" src="https://github.com/user-attachments/assets/44494ea4-7743-4fe5-9bd3-de03226eb497" />
<figcaption>
   
   *Figure 14:* On the top right you will notice the notification in the exhibit, click and select ***Promote to Domain Controller*** next, select ***Create a new forest***, alternatively, you can connect your own domain (If you've purchased one.)
</figure>

# The Windows 10 PC client
 <figure> 
<img width="303" height="370" alt="Screenshot 30" src="https://github.com/user-attachments/assets/e7fb7068-d77e-440a-a2a0-47d6032e615e" />
<figcaption>
   
   *Figure 15:* Go into the ***System properties*** under ***'Member of:'*** select ***domain*** and enter your domains credientials to join the client PC to it.
</figure>
