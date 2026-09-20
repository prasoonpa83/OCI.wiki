# N/W Troubleshooting - Step by Step how to troubleshoot user complaining Application is down.(hint - netstat,firewall,port)

We login from **Bastian server** to **Application Server** using the Terminal.


If we need to check whether an application is running properly, we need to check **3** things

**1. Check whether the application is listening/running or not using netstat command**

**2. Check using the telnet command (Eg: if the application is HTTP then we use port 80)**

**3. Check the Firewall Settings whether its enabled/disabled and active/inactive status.**

  a) Security List

  b) Firewall in PuTTY/Linux

### Checking telnet connectivity between the bastian server and the amazon server (application server)

<img width="573" height="360" alt="image" src="https://github.com/user-attachments/assets/25de8b2e-24fc-4de6-bdc4-35c6ae080cfc" />

**Checking...telnet on port 22**

<img width="604" height="117" alt="image" src="https://github.com/user-attachments/assets/d64d8369-f969-4bf9-9968-8d3ecfa4f0c6" />

Its successfully connected

### Install a **NAT Gateway** in the Spoke VCN where the application server is.

<img width="1242" height="270" alt="image" src="https://github.com/user-attachments/assets/92a0040d-b6f7-437a-ae44-83a968e3eea9" />

**Attaching it to the route table**

<img width="1260" height="357" alt="image" src="https://github.com/user-attachments/assets/7518585b-0aed-468b-9d8d-27b427f6c8e9" />

### The Application HTTP runs on port 80. So we need to update our security list of Spoke private subnet before proceeding with installling the HTTP application.


<img width="1070" height="442" alt="image" src="https://github.com/user-attachments/assets/23874f80-c641-4684-b887-822af2750e80" />


### Installing the application HTTP in the amazon server

```
yum install httpd
```

<img width="587" height="430" alt="image" src="https://github.com/user-attachments/assets/83226f45-5c35-489a-b1f8-76b6dc80a4a0" />

<img width="590" height="443" alt="image" src="https://github.com/user-attachments/assets/ee6dc4fa-2897-4c86-b0b5-8129ceef67c9" />


**Verify application Running and Listening on port 80 **

```
netstat -plan | grep -i 80
```
<img width="892" height="369" alt="image" src="https://github.com/user-attachments/assets/9fbb50d5-caf7-4641-9062-4c21566b2e74" />

There no app running on port 80.


**Installing telnet on amazon server and checking whether its working or not**

```
yum install telnet

telnet 192.168.x.x 22

```
telnet is not running


**Checking the status of HTTP Application**

```
systemctl status httpd
```
<img width="582" height="108" alt="image" src="https://github.com/user-attachments/assets/e1d6d638-be43-4d7b-8fd0-6850028aaf86" />

HTTP is in **disabled** and **inactive** status

**We need to start HTTP and enable HTTP**

```
systemctl start httpd
systemctl enable httpd
systemctl status httpd
```

<img width="574" height="284" alt="image" src="https://github.com/user-attachments/assets/f413f430-e650-4c2a-bbd1-2c12c0f5c1d2" />

**Verify application Running and Listening on port 80 **

```
netstat -plan | grep -i 80
```
<img width="887" height="410" alt="image" src="https://github.com/user-attachments/assets/0d711b84-9ab4-4729-8a06-cb2fc6c10c80" />

Now its listening.


**Checking the telnet command in the bastian server**
```
telnet 192.168.x.x 80
```

<img width="434" height="49" alt="image" src="https://github.com/user-attachments/assets/1a60b974-57c0-4083-8108-99555285800d" />


**No route to host**

This means that our Security List is properly configured, but the firewall on the amazon server is blocking the connection.


**Checking the firewall status **

<img width="597" height="231" alt="image" src="https://github.com/user-attachments/assets/d18e6e76-65ff-4512-ab0c-b22d7023d38a" />


### Adding the TCP port 80 into the firewall of bastian server as well and amazon server

```
sudo firewall-cmd --permanent --zone=public --add-port=80/tcp
```

**Reloading the Port**

```
sudo firewall-cmd --reload
```

<img width="597" height="307" alt="image" src="https://github.com/user-attachments/assets/77b85bf1-0898-44d1-afb6-64e8266d96aa" />


**Checking the Port list**

```
sudo firewall-cmd --list-ports
```

<img width="593" height="126" alt="image" src="https://github.com/user-attachments/assets/e6d79e5c-ff00-4ba7-89c1-8d45cc722b81" />

<img width="589" height="195" alt="image" src="https://github.com/user-attachments/assets/cd8f31d1-81f5-424e-b6d4-25005141cd6c" />


**Checking the telnet command in the bastian server**
```
telnet 192.168.x.x 80
```

<img width="679" height="116" alt="image" src="https://github.com/user-attachments/assets/b87557e2-9666-4252-a8eb-f517ef744fd2" />


**Firewall Status on both servers is active, and the TCP port has been added to both Firewall**

<img width="1282" height="628" alt="image" src="https://github.com/user-attachments/assets/8f155dd3-8807-4efb-bb12-42b745b502fa" />


### To conclude,  we can list out the Troubleshooting Process

**1. Security List: Adding TCP Port 80 to the SL**

**2. Adding Port 80 to the firewall **

**3. Checking with the telnet command to check if we can connect via port 80**

### Pre-requisite: Nat Gateway created and added to Route table of private subnet of Spoke VCN.  Internet gateway in bastian server. DRG Created and attachment done. 

