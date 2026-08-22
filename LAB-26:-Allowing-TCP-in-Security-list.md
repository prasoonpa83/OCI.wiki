# Allowing TCP in Security list 

**TCP** is a core communication protocol used on the Internet. It provides reliable, connection-oriented communication between devices. OCI provides/creates a default Security List when creating VCN. In the default SL in the **Ingress rule** remote login TCP protocol statement is already written, enabling us to log in remotely using **PuTTY** for all CIDR(0.0.0.0/0).
To restrict unauthorised login to the **Instance** we need to provide access based on the **Internet Service Provider (ISP)** IP which will be unique and Dynamic in nature. Whenever we restart the device/modem, the IP will change.

Common TCP Ports
```
Port   | Service
20/21  | FTP
22     | SSH
23     | Telnet
25     | SMTP
80     | HTTP
110    | POP3
143    | IMAP
443    | HTTPS
```

**Networking --> VCN --> Security --> Security List --> Default Security List --> Security Rules**

<img width="1257" height="714" alt="image" src="https://github.com/user-attachments/assets/df15b0e3-4c53-46d3-977c-8569d0b33d4b" />

### The Ingress rule allowing login to PuTTY

<img width="1321" height="680" alt="image" src="https://github.com/user-attachments/assets/89a72baf-da15-4317-8bb2-5216ccd55e26" />


### ## If we remove the Ingress rule we will not be able to login to PuTTY 

<img width="1348" height="678" alt="image" src="https://github.com/user-attachments/assets/5fc1b61f-fd4b-4ffa-9d91-bd2f05465727" />


**Log in to https://whatismyipaddress.com/ to find out our ISP IP **

<img width="882" height="545" alt="image" src="https://github.com/user-attachments/assets/2de9065b-ac7b-4c0d-9e8d-5bcdae382787" />


### **Copy the IPv4 address** and creating new Ingress rule with this IP and CIDR allowing access via Port 22 in TCP

**Do not forget to add /32 after the IP for single IP login**

<img width="967" height="460" alt="image" src="https://github.com/user-attachments/assets/ccafd98f-3bc4-4a50-bd42-bf9c592d1590" />


### Now trying again to login to PuTTY 

<img width="735" height="253" alt="image" src="https://github.com/user-attachments/assets/c4b6b3a3-088b-4ec2-be30-3f26b62c4046" />








