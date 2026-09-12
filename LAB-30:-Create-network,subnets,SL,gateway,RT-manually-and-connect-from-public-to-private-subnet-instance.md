# Create network,subnets,SL,gateway,RT manually and connect from public to private subnet instance


### Internet Gateway

An Internet Gateway is a component attached to your VCN that provides a path between your VCN and the public Internet. Internet gateway is always added to the public subnet, and never to a private subnet.

The **route table** determines whether traffic is sent to the **Internet Gateway**.

**Route Table says WHERE traffic should go --> Security List/NSG says WHETHER the traffic is allowed --> Internet Gateway provides the actual path to/from the Internet.**

## Creating Internet Gateway

Before creating new Internet gateway we delete the existing one. Internet gateway is linked to the Route Table. So before deleting Internet gateway we need to delete the route table first and then delete the Internet Gateway.

**Networking --> VCN --> Routing**

1. Route table for Public subnet (default route table)

2. Route table for private subnet

<img width="913" height="429" alt="image" src="https://github.com/user-attachments/assets/c1380846-5865-45ff-b490-31824aa157b9" />


**Networking --> VCN --> Routing --> default route table --> Route Rules**

**Removing Route Rules**

<img width="1280" height="398" alt="image" src="https://github.com/user-attachments/assets/f694343f-ee7d-403c-90c8-2385e0a45993" />


**Networking --> VCN --> Gateways --> Internet Gateways**

<img width="1290" height="690" alt="image" src="https://github.com/user-attachments/assets/4607230c-a224-41e4-a87e-8df18de290ce" />


<img width="1031" height="264" alt="image" src="https://github.com/user-attachments/assets/667a1604-b4b0-46a1-85ac-02f0de4b0068" />


**After deleting the existing Internet gateway, creating new Internet gateway**

--> custom name and selecting the network compartment

<img width="1455" height="723" alt="image" src="https://github.com/user-attachments/assets/3e517d0c-5ef9-4bf5-879b-37ff708afaba" />


<img width="1086" height="270" alt="image" src="https://github.com/user-attachments/assets/5585157a-9dde-49fb-9078-d3e0c3867fd7" />


### Creating Route Table

**VCN --> Subnet --> public subnet --> default route table --> Route Rules --> Add route rules**

Internet Gateway --> CIDR (0.0.0.0/0) --> Custom ig

<img width="448" height="617" alt="image" src="https://github.com/user-attachments/assets/4ed896a4-70f7-4bdf-ad05-20baf2876a69" />


<img width="876" height="388" alt="image" src="https://github.com/user-attachments/assets/ddf10af6-2d3f-436b-ad80-9db6331e8104" />


<img width="1460" height="725" alt="image" src="https://github.com/user-attachments/assets/fb143685-f947-48f1-a9a0-0faeae700b98" />


<img width="1122" height="361" alt="image" src="https://github.com/user-attachments/assets/7b4fbdb2-16d1-4efc-a6fe-2bfbd117cec0" />

## Creating Manual VCN

**Networking --> VCN --> Create VCN**

CIDR: we cannot give same CIDR for 2 VCNs. we will not be able to connect between the two VCN if same CIDR. 

**Before deleting the VCN, delete all services connected to the VCN. (SL, Subnet, Gateway, Route Table)**

<img width="738" height="400" alt="image" src="https://github.com/user-attachments/assets/65622194-a136-4e58-8d64-08032d8d5602" />


<img width="472" height="538" alt="image" src="https://github.com/user-attachments/assets/d9f9dcdb-9909-48de-b520-e7f1be7d4c22" />

Manually created VCN will not have any subnet, internet gateway. SL will be created by default but nothing is attached.

### Creating Subnets

VCN --> Subnets --> Create Subnet 

**Public Subnet**

Custom Name --> CIDR (172.16.0.0/24) --> Default Route table --> Create --> Create Custom SL later

<img width="1461" height="725" alt="image" src="https://github.com/user-attachments/assets/648b017f-1a8b-48d4-b22c-68e55e78f998" />


**Private Subnet**

Custom Name --> CIDR (172.16.0.0/24) --> Default Route table --> Create

<img width="1443" height="718" alt="image" src="https://github.com/user-attachments/assets/f90bb2c5-71d8-49b3-9216-f54732400e05" />


<img width="604" height="417" alt="image" src="https://github.com/user-attachments/assets/4e969cca-e59c-4447-a56b-ed2a58cbfdfa" />

Creating Internet  Gateway

<img width="773" height="287" alt="image" src="https://github.com/user-attachments/assets/8123d121-7d80-4966-bf31-ff8a246222b3" />

Creating Route Rules

VCN --> Routing --> Create Route Table 

Custom Name --? Route Rule --> Internet gateway --> CIDR 

<img width="1453" height="719" alt="image" src="https://github.com/user-attachments/assets/0dbc0e0a-c216-4c37-97c2-82811a44b22f" />


**VCN --> Subnet --> Public Subnet --> Edit **

<img width="927" height="537" alt="image" src="https://github.com/user-attachments/assets/80e8020f-6b96-40fd-aa8a-34ba2e8826ee" />


**Adding Ingress and Egress rule in Public Subnet**

<img width="1273" height="683" alt="image" src="https://github.com/user-attachments/assets/3b5c553a-8b32-44ec-b0c2-50882a88215e" />


**Adding Ingress and Egress rule in Private Subnet**

<img width="1272" height="662" alt="image" src="https://github.com/user-attachments/assets/03d02dac-27cb-4ad1-a6ef-d3f636535ace" />


### **Creating Public Instance and Public Instance**

<img width="956" height="280" alt="image" src="https://github.com/user-attachments/assets/f67ffce6-7b9b-4df1-a0c7-39e894243c0f" />


**Verify Network Connectivity using the ping command**

```
ping 172.16.1.190
```
<img width="566" height="377" alt="image" src="https://github.com/user-attachments/assets/b8b943b2-d782-4fad-9d14-a02ff94488a0" />

**Installing telnet into the server**
```
yum install telnet
```

**Checking the telnet command Again**

<img width="583" height="733" alt="image" src="https://github.com/user-attachments/assets/7f3190d3-451c-4ab2-ba42-18c8c5b1e9fb" />


### Logging into Private Instance using the Public Instance (Jump server) 

```
mkdir keys
ls -lrth
cd keys
```

```
vi privkey.pem
```

Copy and Paste the key in the command and save and exit

```
:wq!
```

Modify the permission of the key file

```
ls -lrth
chmod 600 privkey.pem
```

Login to private instance using the command below

```
ssh -i /root/keys/privkey.pem opc@172.16.1.190
````


<img width="583" height="421" alt="image" src="https://github.com/user-attachments/assets/d7f1680e-cdad-4eb9-adf8-741f28575bd0" />


Successfully logged into Private instance through Public Instance