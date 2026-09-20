# N/W- Create a DRG and attach it to hub and spoke vcn

**We have already created hub_vcn and need to create spoke_vcn**

**Networking --> VCN --> Create (manual VCN)**

Not using the VCN Wizard

<img width="1449" height="718" alt="image" src="https://github.com/user-attachments/assets/b11f8b60-6371-4246-92ea-b227fc126ed9" />


**Creating Private Subnet in Spoke VCN**

VCN --> Spoke_VCN --> Subnets --> Create Subnet 

<img width="1451" height="732" alt="image" src="https://github.com/user-attachments/assets/4b4c9e49-38ce-4898-9817-97f21a96a2d6" />

<img width="565" height="377" alt="image" src="https://github.com/user-attachments/assets/4dfbcd9a-0abd-4da3-9077-2e774c9b0e3a" />


## Create Dynamic Routing Gateway (DRG)

DRG is a virtual router in OCI that connects a VCN to external networks such as on-premises network, another VCN, or another region.
A DRG needs attachments to connect to other networking components. An attachment is a connection/interface between the DRG and another network.

**Networking --> Dynamic routing gateway --> Create dynamic routing gateway**

We are connect the hub vcn and spoke vcn using drg

Enter name of the drg --> hub_to_spoke_drg

<img width="1451" height="729" alt="image" src="https://github.com/user-attachments/assets/cf228041-3fdb-4bc4-afdb-58c46b8299a7" />

<img width="722" height="339" alt="image" src="https://github.com/user-attachments/assets/38ae396a-6bda-4e3c-ac67-e92c886755cd" />


### Creating Attachment in the DRG between hub_vcn and spoke_vcn

**DRG --> Attachments --> Create virtual cloud network attachment**

<img width="703" height="414" alt="image" src="https://github.com/user-attachments/assets/9c0cef27-d698-401b-8fbb-d6055aee90b8" />


**Attachment between hub_vcn and drg**

<img width="1458" height="733" alt="image" src="https://github.com/user-attachments/assets/1639dfca-322d-435c-85a5-b1996502c19d" />


**Attachment between spoke_vcn and drg**

<img width="778" height="627" alt="image" src="https://github.com/user-attachments/assets/80a60cd2-89f8-4860-aec1-8e1b3819a206" />


<img width="802" height="397" alt="image" src="https://github.com/user-attachments/assets/5c808ff5-0329-451d-a615-41c85e9ff007" />


**Creating Custom Security List for Spoke Private subnet and adding Ingress and Egress Rules**

<img width="1271" height="663" alt="image" src="https://github.com/user-attachments/assets/e5af3cce-ef72-4183-abd3-93350c076a1f" />


**Updating the custom security list of Public subnet**

<img width="1257" height="671" alt="image" src="https://github.com/user-attachments/assets/8921393e-643b-4ad6-824b-62d3d3e732c3" />


**Adding Route rules to the hub vcn public subnet**

<img width="1457" height="734" alt="image" src="https://github.com/user-attachments/assets/77b38e13-41c3-42cd-a50b-429888f610b4" />


**Creating Route Table for spoke vcn**

<img width="897" height="446" alt="image" src="https://github.com/user-attachments/assets/a68fa496-3101-4b81-9a9c-bfc65a6d503d" />

**Adding Route Rules**

<img width="960" height="528" alt="image" src="https://github.com/user-attachments/assets/16099d25-21d3-4beb-886e-f84d1697977b" />

<img width="800" height="401" alt="image" src="https://github.com/user-attachments/assets/71878aba-f590-41d3-b8e0-a5c79fa99ab0" />


**Adding new route table to private subnet of spoke vcn**

<img width="850" height="366" alt="image" src="https://github.com/user-attachments/assets/7b332db4-3c92-4d27-af0b-c28d26196998" />



