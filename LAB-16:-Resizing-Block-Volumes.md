# Resizing Block Volumes

In OCI we can't directly expand or reduce the Block Volume Size. Resizing Block Volume means only expanding volume capacity. 
To resize a Block Volume, resize it in the OCI console, and then we need to update it via PuTTY terminal.

<img width="1227" height="494" alt="image" src="https://github.com/user-attachments/assets/9abbc52d-66e1-486b-b8f8-1c5c90d8f53b" />

**EDIT Block Volume**

Size changed from 50 to 60 --> update

<img width="1140" height="695" alt="image" src="https://github.com/user-attachments/assets/b6fe5ad7-9b9e-4697-be5d-7aabc064dc5d" />

After clicking Update pop-up notification appears. Copy rescan commands

<img width="480" height="287" alt="image" src="https://github.com/user-attachments/assets/4c4f8cdd-2141-4f0a-8eb7-7f7e4e337cc4" />

```
sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan
```

Login to Instance in Terminal

```
- ssh -i ~/Desktop/Keys/ssh-key-2026-07-06.key opc@150.136.28.91
```

List Block Devices using "lsblk" 

<img width="593" height="305" alt="image" src="https://github.com/user-attachments/assets/9c507a90-5818-4c35-8ccf-85bc6ed93627" />

Run the command below to see the size of the particular disk we want to increase

```
lsblk -ap /dev/sdb | head -2
```
<img width="500" height="64" alt="image" src="https://github.com/user-attachments/assets/5c79b55c-7f75-48bf-9f91-909bd4584587" />

Run the copied commands by modifying it as below. Run the commands one after another.
```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```
```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```
<img width="578" height="138" alt="image" src="https://github.com/user-attachments/assets/61ab73c2-abba-4b27-b49e-cc6eff664352" />

**Check the Partition by running the command below**

```
sudo parted /dev/sdb print
```
<img width="528" height="157" alt="image" src="https://github.com/user-attachments/assets/d72dbfc3-dffc-42df-ac24-af36507e5fb9" />

**Since the size is showing the same, we now Extend Partition**

```
sudo growpart /dev/sdb 1
```
<img width="568" height="65" alt="image" src="https://github.com/user-attachments/assets/94e0ea7f-3c50-4bb0-80ac-ec72a319e00b" />

**We can check Partition size again by running the command "sudo parted /dev/sdb print"**

<img width="547" height="161" alt="image" src="https://github.com/user-attachments/assets/c317ec30-ea37-41d2-987c-512b1a9646e2" />

Run the command to recheck " lsblk" --> Partition size increased but the Logical Volume has still not increased

<img width="507" height="538" alt="image" src="https://github.com/user-attachments/assets/5ffa340e-bba4-402f-8ccb-8abca5462896" />

**Resize Physical Volume (PV)**

Run the Command as below
```
pvresize /dev/sdb1
```
```
pvdisplay /dev/sdb1
```
<img width="524" height="388" alt="image" src="https://github.com/user-attachments/assets/8adbc3b7-141f-4bd1-8b91-8ec8af33268f" />

**Check Volume Group by running the command below**
```
vgdisplay vg_u01
```

<img width="510" height="333" alt="image" src="https://github.com/user-attachments/assets/3ef7fc9d-da93-4498-905d-6ae255bec1fd" />

We can see **Free PE Size** of 10 GB

**Now we need Extend Logical Volume (LV)**

Run the command as below

```
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```
```
lsblk
```

<img width="528" height="236" alt="image" src="https://github.com/user-attachments/assets/3dcadb36-95c9-471c-8a60-567fb4a4d16b" />

Run the command
```
df -h
```
<img width="525" height="214" alt="image" src="https://github.com/user-attachments/assets/27ffe32e-6856-4fce-9a6f-32180c7b27f4" />

This still shows logical volume size has not increased. We need to run the command as below so that it increases the ext4 filesystem to use that newly available space.

```
resize2fs /dev/mapper/vg_u01-lv_u01
```

And recheck with the command "df -h"

<img width="528" height="331" alt="image" src="https://github.com/user-attachments/assets/15a7bfe9-13da-4614-bfef-ffd354383f51" />

**This Final Step reflects in the increased logical volume size when the increased the block volume size in OCI is done.**
