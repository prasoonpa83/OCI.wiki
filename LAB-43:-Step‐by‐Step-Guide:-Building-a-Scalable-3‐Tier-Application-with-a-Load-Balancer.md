# Step-by-Step Guide: Building a Scalable 3-Tier Application with a Load Balancer

This is the most crucial part of OCI. 

We have our **Hub Compartment**, where we create the **public subnet** and the **Bastion Server** (or jump server).

All applications are created in the **Spoke VCN** or the **APP VCN**, which is the 3-Tier Application.

In the **Spoke VCN** we have 3 subnets: **web subnet, app subnet and database (db) subnet**

**The web subnet acts as the user front, in app subnet we install out application server; and in the db subnet, we have our database servers.**

**Both VCN's are connected with DRG.**

<img width="871" height="542" alt="image" src="https://github.com/user-attachments/assets/47e1816c-4fb8-416d-afe2-64009540d6ae" />

### **Security List of Public Subnet of Hub VCN**

<img width="1265" height="670" alt="image" src="https://github.com/user-attachments/assets/5fd31dd9-594e-474b-80fb-ebcb3f055fe0" />


### Security List of web Subnet of Spoke VCN (spoke_3tiervcn)

<img width="1274" height="636" alt="image" src="https://github.com/user-attachments/assets/db6b8a3f-f8df-4f4f-b624-4d2cffe7d31c" />

### Security List of App Subnet of Spoke VCN (spoke_3tiervcn)

<img width="1249" height="713" alt="image" src="https://github.com/user-attachments/assets/b7cb7440-3874-40fd-a991-d0546ab40cee" />

### Security List of DB Subnet of Spoke VCN (spoke_3tiervcn)

<img width="1290" height="633" alt="image" src="https://github.com/user-attachments/assets/601d4d0e-7ebb-47d5-b990-bab55199722e" />


## Creating Bastian Server and App Server

**Bastian Server in the Public Subnet of Hub VCN**

<img width="860" height="470" alt="image" src="https://github.com/user-attachments/assets/ceedf8a6-0fde-4c6e-aed9-42ae6f44f258" />

**ITSM App Server in the App Subnet of Spoke VCN**

<img width="671" height="458" alt="image" src="https://github.com/user-attachments/assets/71014ac4-2bb0-4699-aa13-8f27e49b169d" />

### Log in to the Bastian Server and routing it to App server in the Terminal

<img width="577" height="376" alt="image" src="https://github.com/user-attachments/assets/5e8f4e02-b370-416b-b01b-b6f36eb99bf8" />

**Installing HTTP in the app server, starting, enabling and adding it to the firewall**

```
sudo dnf install httpd
systemctl start httpd
systemctl enable httpd
```
```
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```
<img width="740" height="449" alt="image" src="https://github.com/user-attachments/assets/74610a6f-a24e-454a-a3bd-41d33d3c4e8c" />

**Trying telnet and ICMP commands to check whether the connection is established between the Bastian and App server**

<img width="581" height="240" alt="image" src="https://github.com/user-attachments/assets/6515fa5f-0c70-41f6-96e7-4b227f1b1ae1" />

## Creating Load Balancer

An OCI Load Balancer distributes incoming network traffic across multiple backend servers to improve an application's availability, scalability, and performance.

In a typical 3-tier application architecture, a load balancer sits between users and the web or application servers. Instead of sending every request to one server, it distributes requests across multiple healthy servers.

**Components in Load Balancer**

Listener: Accepts incoming traffic on a port, such as TCP 80 or TCP 443.

Backend set: Groups backend servers together with a load-balancing policy and health-check policy.

Backend server: The actual compute instance receiving application traffic.

Health check: Determines whether a backend server is available to receive traffic.

Load-balancing policy: Determines how traffic is distributed among healthy servers.

SSL/TLS configuration: Enables HTTPS and can terminate encrypted connections at the load balancer.

**Load-balancing policies**

Weighted Round Robin: Distributes requests sequentially among backend servers in a behind set list.

Least Connections: Directs traffic based on the fewest of active connections.

IP Hash: Uses client IP information to help maintain consistent routing. The requests from a particular client are directed to the same backend server.

**Visibility Type in Load Balancer**

**Public and Private**

```
Feature          | Public                           | Private

IP address       | Public IP                        | Private IP
Internet access  | Can accept internet traffic      | Not directly accessible from the public internet
Typical use      | Public websites and APIs         | Internal applications and services
Example          | Customer-facing web application  | Internal application or database-facing service

```



**Networking --> Load balancer --> Create load balancer**

Create the load balancer in the VCN where the app server is, on the web subnet (the public subnet). We choose the Spoke Network Compartment, spoke_3tiervcn and web_subnet.

<img width="1233" height="679" alt="image" src="https://github.com/user-attachments/assets/ca3e4e4c-4ea7-4965-9fbe-7dced1a51ae9" />

**Choosing backend server (app server)**

<img width="1206" height="659" alt="image" src="https://github.com/user-attachments/assets/057bc7fd-aa1f-4a54-a9d4-752798ce4aa5" />

**Choosing HTTP port 80**

<img width="896" height="550" alt="image" src="https://github.com/user-attachments/assets/972c55c3-8fbd-4bde-a42f-29f77515c26c" />

**Status of Load Balancer**

<img width="726" height="410" alt="image" src="https://github.com/user-attachments/assets/97955cd1-3e0c-42c5-a454-202344274316" />

**Note the IP address of the load balancer**

<img width="687" height="507" alt="image" src="https://github.com/user-attachments/assets/0078492e-b3e0-40eb-8af8-df20f6d75ba6" />


## Adding the application and login into it

In the app server console in the Terminal

```
cd /var/www/html
```

The script link [HTML Script](https://github.com/prasoonpa83/OCI/wiki/Html-file-Script-for-ITSM-Tool)

```
vi index.html (paste the script)
:wq!
```

## Now loading the app using the public Ip of Load balancer

Since we are using http protocol and https protocol we need to input **http://129.80.241.159**

<img width="722" height="87" alt="image" src="https://github.com/user-attachments/assets/5e60f621-a98f-4c98-8562-12dbbe25805e" />

<img width="1428" height="709" alt="image" src="https://github.com/user-attachments/assets/6127a13a-a9d1-4260-a1bd-8bd7c9505196" />

**Create New Incident**

<img width="792" height="703" alt="image" src="https://github.com/user-attachments/assets/6e981ef6-a400-4981-908b-dcf30add4547" />

