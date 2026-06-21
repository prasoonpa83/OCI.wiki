# Instance Creation

In Oracle Cloud Infrastructure (OCI), an instance is a compute host or a virtual machine (VM) running in the cloud. Think of it as a server that you lease from Oracle to run your applications, databases, or workloads.

Depending on your performance, isolation, and budget needs, OCI offers two primary types of instances:
1. Virtual Machine Instances (VM) 
2. Bare Metal Instances (BM)

## Compute --> Instances --> Create
# STAGE 1
<img width="1068" height="578" alt="image" src="https://github.com/user-attachments/assets/b14c3bea-54d1-4809-a941-fdd094e8e000" />

### Select the correct parameters as below

<img width="1454" height="736" alt="image" src="https://github.com/user-attachments/assets/ff7cdc02-76e9-44cc-a7c7-f81f45352696" />

## Fault Domain --> Select the default selected by OCI

## Image select 

### Change Image --> Oracle Linux 9 
(Do not select the latest version. Choose version one below the latest version (Oracle Linux 10)

<img width="1449" height="719" alt="image" src="https://github.com/user-attachments/assets/09e3b576-694c-471d-86d1-b7f0a9885793" />

## Shape 
### Change Shape --> AMD --> VM.Standard.E5.Flex (Number of OCPUs = 2, Amount of Memory(GB) = 24)

<img width="1167" height="733" alt="image" src="https://github.com/user-attachments/assets/5f1a80c9-854c-47b7-b44b-8922438675a6" />

# STAGE 2
## Security -- default settings

<img width="1001" height="352" alt="image" src="https://github.com/user-attachments/assets/2af8c728-1898-479e-bc44-e3e3a7b589e7" />

# STAGE 3
## Networking 

### Primary Network

Select VCN Compartment **hub_network_compartment** select VCN **hub_vcn**

### Subnet

Select Subnet Compartment **hub_network_compartment** select Subnet **public subnet-hub_vcn (regional)**

### Private IPv4 address assignment

Select **Automatically assign private IPv4 address**

<img width="1460" height="738" alt="image" src="https://github.com/user-attachments/assets/48aa9758-093e-4eb6-a127-51f998b45330" />

### Download both the keys and keep it safe

<img width="1099" height="578" alt="image" src="https://github.com/user-attachments/assets/7c1d225e-ceea-445a-a92e-00d8e2c0b308" />

# STAGE 4
## Storage

Do not change anything- keep it in the default settings

<img width="1143" height="390" alt="image" src="https://github.com/user-attachments/assets/5d4c4525-f9db-4143-b8cc-7fc33b614985" />

# STAGE 5
## Review 

Look at the review page to see if all details are selected properly

<img width="1307" height="521" alt="image" src="https://github.com/user-attachments/assets/ce412d53-457d-4790-b07b-7e41d3f4b136" />

## Create 

Click on **Create** to create the instance.

# Instance Created

<img width="1456" height="594" alt="image" src="https://github.com/user-attachments/assets/fcbcf1b2-21a0-4581-83b4-2d4147ccde5b" />


## Stop the Instance since it will incur the cost

<img width="1917" height="577" alt="image" src="https://github.com/user-attachments/assets/0ed3d2d1-4f8c-41d3-a4ab-3afd4b657883" />

<img width="1907" height="862" alt="image" src="https://github.com/user-attachments/assets/e409186e-7c54-47b7-b3bc-1797941a857b" />

# Instance - bastian_server **Stopped**

<img width="1456" height="594" alt="image" src="https://github.com/user-attachments/assets/d3c0b9c8-bcc7-45f4-9c49-f9ffff6b5df6" />





