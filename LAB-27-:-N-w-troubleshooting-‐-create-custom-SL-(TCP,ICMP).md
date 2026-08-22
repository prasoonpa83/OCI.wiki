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

<img width="1341" height="647" alt="image" src="https://github.com/user-attachments/assets/4a734ce8-a221-4976-9d19-7bbef6a66e3c" />





 
