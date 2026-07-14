# Create Block volume with Backup

**Block Volume Creation --> Mount the volume on the server** 

**Storage ---> Block Volume --> Create Block Volume**

<img width="780" height="500" alt="image" src="https://github.com/user-attachments/assets/54178407-7ff7-4eff-8bf8-30ce190027ea" />

Block Volume created in **hub_compute_and_storage_compartment** and always select the same Availability Domain (AD) that was used to create the Instance. 
If **selected  AD1 for instance**, then **select AD1 for block volume** as well

<img width="930" height="464" alt="image" src="https://github.com/user-attachments/assets/6f458411-0d0f-4d18-9fc8-3eb87986d7ce" />

**Volume size and performance** : Select the Size of block Volume (min 50 GB, max 32 TB) 

**Target volume performance** : Turning on performance based auto-tune will adjust the volume's performance automatically between the VPUs specified for default and maximum VPUs/GB, inclusive. When turned on, default VPUs/GB cannot be set to 0 or 120 and maximum VPUs/GB must be at least 10 VPUs/GB higher than default VPUs/GB. Turning it off will change the volume's performance back to the default VPUs/GB setting.

<img width="1000" height="509" alt="image" src="https://github.com/user-attachments/assets/4bb16124-37e5-4bdd-bf4c-f7476721054d" />

If Auto Tune is On the IOPS and Throughput (Speed) will be increased (varied with respect to maximun VPUs/GB)

<img width="911" height="527" alt="image" src="https://github.com/user-attachments/assets/90b09945-5ddf-4f45-ba60-5f117861a4f2" />

### **Backup Policies** 

**We need to choose the Policy Compartment and Backup Policy (Gold/Silver/Bronze)**

**Gold:** Daily incremental backups at midnight. Retain 7 days. Weekly incremental backups. at midnight Sunday. Retain 4 weeks. Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of January. Retain 5 years.

**Silver:** Weekly incremental backups. at midnight Sunday. Retain 4 weeks. Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of January. Retain 5 years.

**Bronze:** Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of January. Retain 5 years.

Always select **Gold** category. 

<img width="911" height="303" alt="image" src="https://github.com/user-attachments/assets/e31467f2-f63b-40a4-9be9-f081bfb122eb" />

**Cross ad/region replication**

This is selected if we want to replicate the Block Volume in a different region and different AD 

<img width="911" height="404" alt="image" src="https://github.com/user-attachments/assets/e7c42c10-74ee-4624-8101-df1a2ca53b64" />

**Volume encryption**

<img width="1308" height="180" alt="image" src="https://github.com/user-attachments/assets/7c9f4d80-1e2f-4440-96c8-4b3781480763" />

--> Create Block Volume 
<img width="1308" height="653" alt="image" src="https://github.com/user-attachments/assets/17ac288f-c4c3-484b-ae0c-cf92d1a5265e" />

## Attaching Block Volume to Instance

Block Volume ---> Attached Instances --> Attach to Instance

<img width="1022" height="554" alt="image" src="https://github.com/user-attachments/assets/6d18bbc7-b3a4-4d92-8138-0e7e0ba57322" />

**Attachment Type**

**Select  iSCSI** : This is the Universal Protocol. Use iscsi storage protocol to attach the volume to the instance. Open industry standard (RFC 7143 and related specifications). **Works across platforms**. High Cloud portability.Can be configured using OS multipath tools. 
iSCSI uses **standard TCP/IP networking** to carry SCSI storage commands. Any system with an iSCSI initiator can connect to an iSCSI target, regardless of the underlying hardware or virtualization platform. Attaching takes lengthy process. 

**Paravirtualised**: Uses OCI's paravirtualized drivers. Provides the best performance and supports advanced features such as online resize and consistent device naming. **Recommended for most Linux and Windows instances.** Connection by Virtual PCI storage device. **It has Boot Volume Support.** **Managed by OCI**. **Attaching is very easy - immediate**. **Cannot work across platforms**. Requires vendor-specific drivers.

<img width="1143" height="510" alt="image" src="https://github.com/user-attachments/assets/ef45cf90-e0bf-4686-8fd4-b8ab23005530" />

**Access Type**

Select **Read/Write**

<img width="1143" height="261" alt="image" src="https://github.com/user-attachments/assets/70ab0e80-1bd5-452d-a286-ad4d555937b0" />

<img width="1143" height="409" alt="image" src="https://github.com/user-attachments/assets/cb5df31b-3517-4d28-89be-545ccbb96dcd" />

**Select Instance**

Select the instance to which we need to attach the block volume from the drop-down instance list. 

<img width="1143" height="557" alt="image" src="https://github.com/user-attachments/assets/106f92a6-0580-41cf-b570-2dd5dbc5da7b" />

**Device Path**

The Device Path specifies the name by which the operating system will recognize the attached disk. Think of it as the logical location where the new disk will appear inside the instance. Its not mandatory. If you leave it blank, OCI usually assigns an available device path automatically.

<img width="1143" height="151" alt="image" src="https://github.com/user-attachments/assets/74b6fcd9-e812-43cf-b918-636f6982525e" />

--> Attach Instance

<img width="826" height="474" alt="image" src="https://github.com/user-attachments/assets/0b619db1-b84e-460d-aab6-4c40c3b1f408" />



### Open Terminal in Mac and input the command below

```
- ssh -i ~/Desktop/Keys/ssh-key-2026-07-06.key opc@150.136.28.91
```
**---> Connected to bastian server**

Enter the command below in terminal
```
lsblk
```
lsblk: existing volumes in the server. "sda" refers to the boot volume.

<img width="619" height="474" alt="image" src="https://github.com/user-attachments/assets/79199b5f-9504-4925-b0da-9696aac92e69" />

Attaching it to compute Instance 

<img width="1213" height="641" alt="image" src="https://github.com/user-attachments/assets/4cd007a9-2e1b-4c9d-a3cc-0e973eb37987" />

Copy Attach Instance Commands

<img width="1168" height="586" alt="image" src="https://github.com/user-attachments/assets/c85b1a28-ec1f-4a8c-9e1a-c0c30faad63d" />

### Paste the command in the terminal and press enter 

<img width="615" height="484" alt="image" src="https://github.com/user-attachments/assets/84be430e-81e1-4497-870a-7fc471c65bc0" />

Now the block volume is successfully attached. 

**We can check the same by running the below commands**

In terminal run "lsblk"; the new block volume is displayed as "sdb"

**--> Run the command "df -h" ** in the terminal

**"df -h": It represents disk file system human readable. **

This still shows sdb (new block volume) is still not mounted.

<img width="615" height="484" alt="image" src="https://github.com/user-attachments/assets/0180916b-3416-4ea1-9e19-7f48ffcec124" />


## Mounting Block Volume to Instance

<img width="326" height="675" alt="image" src="https://github.com/user-attachments/assets/4e1db5a5-1810-4d38-a16f-2b4c05e25cf3" />

Initially, the **attached block volume** will be as **Raw Block Volume**. 

**Raw disk --> Format the disk --> create new partition --> create physical volume --> Volume group --> create logical volume --> mount**

In terminal run the following commands to create logical volume in step by step procedure.

```
sudo su root
fdisk /dev/sdb
```
sudo su root: switching to root user

fdisk /dev/sdb : formatting the block volume "sdb" 

<img width="615" height="686" alt="image" src="https://github.com/user-attachments/assets/3fe832b1-c864-4f4d-9fd6-d04b9e331aba" />

**Press "m" for help**

<img width="615" height="686" alt="image" src="https://github.com/user-attachments/assets/d5d62002-9b8f-4fb2-9fed-72bab7778890" />

**Type n (n: add new partition) --> enter --> enter --> enter (all default values selecting primary partition)**

**Created new partition --> type w (w: write table to disk) --> enter** 

<img width="615" height="281" alt="image" src="https://github.com/user-attachments/assets/dcb64c29-894a-490d-a837-a4f958101217" />

### Creating Physical Volume to block volume

Run the command as below

```
pvcreate /dev/sdb1
```

<img width="593" height="81" alt="image" src="https://github.com/user-attachments/assets/a7a4fda1-986a-449d-bfe6-222227db7f69" />

**To display the physical volume created**

Run the command as below
```
pvdisplay /dev/sdb1
```
<img width="593" height="210" alt="image" src="https://github.com/user-attachments/assets/994a160e-7530-403d-9dad-3e6bee2de5ec" />

### Create a Volume Group

Run the command as below
```
vgcreate vg_u01 /dev/sdb1
```
<img width="593" height="75" alt="image" src="https://github.com/user-attachments/assets/cd533536-6266-4b5c-902c-f68b4ed65d99" />

Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent
```
vgdisplay vg_u01
```
<img width="593" height="336" alt="image" src="https://github.com/user-attachments/assets/c6ccbb5e-ca1e-4cba-a5a4-12d357b9ee18" />

**Create a logical volume and map it to our volume group**

Run the command as below
```
lvcreate -l 12799 -n lv_u01 vg_u01
```
The number 12799 represents the extent size in the volume group vg_u01. Each extent is typically 4MB, so this would create a logical volume of approximately 51.2GB (12799 extents * 4MB per extent).

<img width="593" height="66" alt="image" src="https://github.com/user-attachments/assets/b7b74941-3f61-4626-b2f6-3a495a09da1d" />

Run "lsblk" to check the size of the logical volume created

<img width="593" height="185" alt="image" src="https://github.com/user-attachments/assets/dc4be2e1-dc37-4a37-a2f0-2fe96334b944" />

**Mapping the logical volume created into the root** 

Run the command as below
```
ls -l /dev/mapper/vg_u01-lv_u01
```

<img width="593" height="56" alt="image" src="https://github.com/user-attachments/assets/51dced43-e5cb-4938-b495-365517ea1b18" />

Logical volume is created inside the volume group.

**Format this logical volume using a file system**

Run the command as below
```
mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```
<img width="593" height="224" alt="image" src="https://github.com/user-attachments/assets/c3c52a92-c845-47a6-a463-b1121695fc93" />

### Creating the directory and mounting the logical volume “mkdir /u01” and mount ext4 file system

Run the command as below
```
mkdir /u01
lsblk
mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```
```
df -h
```
<img width="593" height="398" alt="image" src="https://github.com/user-attachments/assets/1f8dd0f1-b3cf-4ae5-bcbd-8780b1fbb8e8" />

Now we can see the logical volume is mounted.

### Mount the volume permanently 

Mount this volume permanently in "/etc/fstab" or else after server reboot this volume will be removed.

Run the command as below
```
vi /etc/fstab
/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2
:wq
mount -a
df -h
```
Rebooted the server again and check with "df -h"

<img width="593" height="234" alt="image" src="https://github.com/user-attachments/assets/1f7e2700-2201-4b14-bdb4-020af9b9988a" />


