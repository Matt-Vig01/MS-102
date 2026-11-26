<h1 align="center">
  Virtualisation with Hyper-V
</h1>

An important skill I acquired leading up to setting up an On-premise Active Directory Server was the creation of a VM or 'Virtual Machine' using Microsoft's in-house Hyper-V technology. The process involved creating two machines: One acting as the Windows server itself & the second as a Windows 10 PC client that was later promoted to the Role of Domain Controller. The screenshots below highlight the steps to successfully creating a VM with the application. 

**N.B The tutorial  in the following screenshots in this lab were performed on a personal home lab and not at Bruxelles Formation DigiCity.**

# Disk partitioning process
<figure>
 <img width="1920" height="1080" alt="Screenshot (35)" src="https://github.com/user-attachments/assets/3a98979c-d7dd-44bc-9f83-502b5143a65f" />
 <figcaption>
   Figure 1: Shrinking the volume of an existing SSD.
     </figcaption>
</figure>

# Folder structure:
- Within the SSD, create 2 folders: **CONFIG & HDD.** These folders are used to store VM **virtual components**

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
<img width="959" height="499" alt="VM Setup s1" src="https://github.com/user-attachments/assets/5fd6a5c3-f455-4956-90ba-163bd3bb1589" />
 <figcaption>
   
   Figure 2: Right-click on your local machine and select, hover over ***New*** and click ***Create Virtual Machine.***  
     </figcaption>
</figure>

## Step 2:
<figure>
<img width="551" height="407" alt="VM Setup 2" src="https://github.com/user-attachments/assets/e967ab82-4040-43a3-a0c1-a83bea9e4243" />
<figcaption>
   
  
  Figure 3: Specify the **name and storage location** of your VM. Place it in the **DC01/CONFIG** folder path that was created on your storage device.
  </figcaption>
</figure>

**Pro tip:** Disable checkpoints to avoid any technical inconvieniences.

## Step 3:
<figure>
<img width="1920" height="1080" alt="Screenshot (42)" src="https://github.com/user-attachments/assets/5c4d8d7d-1a81-4bb7-a754-d31b86e06e5d" />
<figcaption>
   
   Figure 4: **Generation 2** was selected for this VM setup as it supports newer & more modern virtualisation features.
     </figcaption>
</figure>

## Step 4:
<figure>
<img width="548" height="409" alt="VM Setup 4" src="https://github.com/user-attachments/assets/2e5af198-addb-4cbe-9067-d3eb4d2739df" />
<figcaption>
   
   Figure 5: 4 GB of dynamic host RAM were assigned, keeping it dynamic stops unnecessary resource usage keeping the VM light-weight. 
</figure>
