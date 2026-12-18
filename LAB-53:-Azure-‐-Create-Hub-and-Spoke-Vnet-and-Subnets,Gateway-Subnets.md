# Azure - Create Hub and Spoke Vnet and Subnets,Gateway Subnets

Vnet in Azure is similar to VCN in OCI.

## **Network Foundation --> Virtual Networks (Vnet) --> Create**

<img width="1096" height="754" alt="image" src="https://github.com/user-attachments/assets/20b1e37a-7160-4862-842e-da9b459b0078" />

### **Next - Security**

<img width="842" height="609" alt="image" src="https://github.com/user-attachments/assets/3dd398d5-e8aa-40d5-8dcf-47426057e076" />

### **Next - Address Space**

<img width="845" height="585" alt="image" src="https://github.com/user-attachments/assets/ae246cf8-f3d2-46d0-ac30-1c2dcbe2bfae" />

### Edit the default value to create a public subnet

<img width="845" height="585" alt="image" src="https://github.com/user-attachments/assets/910aaaae-4e5e-457c-b544-9b016299e9b6" />

### Review and create

<img width="831" height="657" alt="image" src="https://github.com/user-attachments/assets/97fb935c-44b1-4b92-946e-4a884a0b0366" />

### We will delete the default subnet and create a public subnet

<img width="1455" height="558" alt="image" src="https://github.com/user-attachments/assets/5f8f2a09-b187-4d48-97e1-97d09c56b7b2" />

### Creating new Subnet

### Define the purpose of creating the subnet

When creating a subnet in Microsoft Azure, the Subnet Purpose option helps you identify the intended use of that subnet and, where applicable, configure it for a particular Azure service.

### **--> Subnet Purpose**

<img width="844" height="407" alt="image" src="https://github.com/user-attachments/assets/e0d97601-5042-4f0f-873a-b4f0a4da9333" />

**Default**: This is the normal subnet used to deploy your Azure workloads.

**Azure Bastion**: Azure Bastion provides secure remote access to Azure Virtual Machines through the Azure Portal. Azure Bastion provides a secure alternative for security risks.

**Azure Firewall**: Azure Firewall is a managed network security service that protects your Azure resources by monitoring and controlling network traffic.

**Firewall Management (forced tunneling)**: Forced tunneling means routing internet-bound traffic through a designated network path, usually an organization's on-premises firewall or another network security appliance, rather than allowing it to go directly to the internet.

**Virtual Network Gateway**: A Virtual Network Gateway connects your Azure VNet to external networks.

The two common connectivity options are:
- VPN Gateway: Establishes encrypted connectivity using VPN.
- ExpressRoute Gateway: Connects Azure to your on-premises infrastructure through ExpressRoute.

**Route Server**: Azure Route Server helps exchange routing information dynamically between Azure Virtual Networks and Network Virtual Appliances (NVAs). Without dynamic routing, administrators may need to configure and maintain routes manually. Azure Route Server simplifies this by using BGP (Border Gateway Protocol) to exchange routes.





