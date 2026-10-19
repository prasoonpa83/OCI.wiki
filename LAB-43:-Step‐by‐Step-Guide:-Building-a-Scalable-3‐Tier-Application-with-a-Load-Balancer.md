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


