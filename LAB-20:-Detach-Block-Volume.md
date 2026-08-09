# Detach Block Volume

Before detaching block volume we need to understand the file size in block volume.

Run the command below
```
du -sh /u01
```
```
lsblk

df -h
```
<img width="583" height="397" alt="image" src="https://github.com/user-attachments/assets/1516fe47-14de-49a0-be4f-ce73adbc98e1" />

**Unmounting Block Volume**

```
umount /u01

lsblk

df -h (this is the main command to check back if its still showing)
```
<img width="578" height="190" alt="image" src="https://github.com/user-attachments/assets/473025f2-0786-453f-97bc-bce102ef7d24" />

Going to OCI Console --> Instance --> Storage --> Block Volume --> iSCSI Commands and Information (Attach keys and Detach keys)

<img width="1451" height="707" alt="image" src="https://github.com/user-attachments/assets/84c92c79-46ea-403a-b64f-f3bac6ed70ae" />

<img width="588" height="527" alt="image" src="https://github.com/user-attachments/assets/443153c3-b5e2-4b8c-9973-00c79cebf32c" />

