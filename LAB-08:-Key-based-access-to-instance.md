# Key based access to instance

Open Terminal on Mac

To check the permission of the downloaded private key file

Desktop/Keys refers to the location/directory/folder where the Keys are downloaded
```
ls -l ~/Desktop/Keys
```

Change admin permission of the private key file from "-rw-r--r--@ 1 prasoonpa" to "-rw-------@ 1 prasoonpa" by running the command

```
 chmod 600 ~/Desktop/Keys/ssh-key-2026-07-06.key
```


Enter the command as below
```
- ssh -i ~/Desktop/Keys/ssh-key-2026-07-06.key opc@150.136.28.91
```

where "150.136.28.91" denotes Public IP and "opc" refers to Oracle Linux (Operating System)

<img width="1470" height="853" alt="image" src="https://github.com/user-attachments/assets/77c717ce-a3ce-463c-b72e-c346935b41ac" />

Making a directory and running commands on the bastian_server

<img width="738" height="598" alt="image" src="https://github.com/user-attachments/assets/ebc8b5cf-fa6b-4792-9c2a-4c9f01df7149" />


