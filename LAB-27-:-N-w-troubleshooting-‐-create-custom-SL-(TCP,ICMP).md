# N/w troubleshooting - create custom SL (TCP,ICMP)

## Custom Security Rule and Its Significance
In Oracle Cloud Infrastructure (OCI), a Security List acts as a virtual firewall for a subnet. Creating a custom Security List allows to define exactly which inbound and outbound traffic is permitted in that subnet.

Why Create a Custom Security List?

1. Enhanced Security: Allow only required ports and protocols. Block unnecessary traffic to reduce attack surfaces.

2. Application-Specific Rules: Different applications require different ports.

3. Network Segmentation: Apply different security policies to different subnets.

4. Compliance Requirements: Meet organizational and regulatory security standards by restricting traffic according to policies.

5. Greater Control Than Defaults: Default security lists may be too permissive or not match your architecture. Custom lists provide fine-grained access control.

### Creating a Custom Security List

In OCI, a Custom Security List is created in the VCN and then added to subnet for security. Once added we remove the default Security List.

**Networking --> VCN --> Security --> Create Security List**

<img width="1244" height="468" alt="image" src="https://github.com/user-attachments/assets/dabfc27c-da91-49b3-af39-0ffb6453bded" />

**We create custom security list for the Public subnet. Adding Name and selected the network compartment. Since its Custom there wont be any Ingress or Egress rule. We need to define these rules as required.**

<img width="1436" height="715" alt="image" src="https://github.com/user-attachments/assets/febeb219-ecc9-4923-97d6-c9fea14728c7" />

<img width="938" height="452" alt="image" src="https://github.com/user-attachments/assets/1882164d-8313-48a1-8acb-c84872bf6e85" />


### Adding Custom Security List to Public Subnet

**VCN --> Subnet --> Public Subnet --> Security --> Add Security List**

<img width="1044" height="417" alt="image" src="https://github.com/user-attachments/assets/de2936d3-7e8a-4092-9cad-39c8b0b82b78" />

<img width="1445" height="724" alt="image" src="https://github.com/user-attachments/assets/c7cf5d97-5a1f-4baf-8f1f-2ea33a0a20fb" />

<img width="498" height="459" alt="image" src="https://github.com/user-attachments/assets/b9a4fad2-99b4-449b-a120-f387884267f5" />


**Now we remove the default security list from public subnet.** 
Note: Never remove or terminate security list from VCN. Once we add custom Security list to public subnet we can remove the feault security list. When we remove the default security list the connection with putty will be lost, since we have not yet defined the rules in the custom security list.

<img width="1342" height="618" alt="image" src="https://github.com/user-attachments/assets/4118291c-9a42-4f34-961e-8d1de41f551d" />


**Now adding rules in the Custom Security List**

First Adding the Ingress Rule and Checking PuTTY to login to Instance

<img width="1341" height="647" alt="image" src="https://github.com/user-attachments/assets/a87d4beb-327d-4dae-92ce-fcb4a99adf86" />

## Network Troubleshooting

### Checking with the Ping command. Adding Ingress rule and Egress rule with CIDR **0.0.0.0/0** and ICMP Protocol

 
<img width="1224" height="666" alt="image" src="https://github.com/user-attachments/assets/ac916b7d-4541-489c-a6b1-1307c048d7ce" />


<img width="1188" height="425" alt="image" src="https://github.com/user-attachments/assets/19c249e1-642b-4ac2-8c96-6a851c0d04fa" />


### Adding the public subnet CIDR to Ingress and Egress rule removing the open to all CIDR and checking Ping command 


<img width="794" height="709" alt="image" src="https://github.com/user-attachments/assets/37533ba4-a025-465a-aa15-fff89832d88c" />

<img width="1208" height="429" alt="image" src="https://github.com/user-attachments/assets/baef8b82-cafc-42e9-aaef-26a17a47a9bc" />


In case we want to check that our server is communicating or not, we can check by using the Ping google.com 

<img width="535" height="417" alt="image" src="https://github.com/user-attachments/assets/ee574b1e-d10b-4d95-889c-7a21c5cdd242" />


**Its not working. We need to add Egress rule 0.0.0.0/0 CIDR ICMP Protocol.**


<img width="1290" height="715" alt="image" src="https://github.com/user-attachments/assets/b836434d-f68b-428b-bd02-cf13c1dae3f4" />


