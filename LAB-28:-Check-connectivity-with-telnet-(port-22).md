# Check connectivity with telnet (port 22)

Earlier created an Instance named **bastion_server** in the **public subnet** of VCN **hub_vcn**. 

Now creating another Instance named **amazon_server** in the **private subnet** of VCN **hub_vcn**.

The Bastian Server created in the public subnet acts as a **Jump Server** to connect to the Private Instance created in the private subnet.

The Private Instance always has the name of the application which is being created. 
(here we conisder amazon as the application so naming it as amazon_server)

<img width="1013" height="403" alt="image" src="https://github.com/user-attachments/assets/22c74180-c5f6-47ce-af50-2f5ac66b1f80" />


## We Allow the necessary rules in the Security List for establishing the connection

VCN --> Private subnet --> Security --> Security List --> Security Rules

**Adding the Ingress and Egress rules in Private Subnet** 

<img width="1111" height="684" alt="image" src="https://github.com/user-attachments/assets/6dc55039-48c7-487f-b6b5-f145eb8fb2b7" />


**Adding the Egress rule Public Subnet **

<img width="1151" height="655" alt="image" src="https://github.com/user-attachments/assets/02a04bde-baa6-4022-b259-d45704c255d0" />


**The connection as per ICMP Protocol is established from Bastian Server to Amazon Server**

<img width="580" height="382" alt="image" src="https://github.com/user-attachments/assets/6e2f7785-055e-4815-8485-1c40b012baca" />


## Testing TCP connectivity on Port 22 of this instance from bastion_server-01 using Telnet.

Adding the All ports Egress rule in the public subnet for the internet access to establish.

<img width="1201" height="674" alt="image" src="https://github.com/user-attachments/assets/c799f6bd-82fd-4b20-b2c6-61b9827c8f20" />

### Then Install telnet in the bastian server

Open Terminal --> Login to Bastian Server --> go to root

```
sudo -i
yum install telnet
```

<img width="735" height="799" alt="image" src="https://github.com/user-attachments/assets/d0637755-435f-4ab1-9322-38c7fe721cb5" />


### **Using the telnet command on port 22**

```
telnet 10.0.1.43 22
```

<img width="667" height="127" alt="image" src="https://github.com/user-attachments/assets/3e9d31a2-f63e-4d8f-8463-b4f486771e5d" />

Successfully connected using the telnet command via port 22.
