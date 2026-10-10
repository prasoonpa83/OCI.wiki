# 3 TIER APPLICATION SETUP

A **3-tier application setup** in Oracle Cloud Infrastructure (OCI) is a cloud architecture in which an application is divided into three separate layers: **Web Tier, Application Tier**, and **Database Tie**r. Each tier has a specific responsibility and can be secured, managed, and scaled independently.
This is one of the most important architectures to understand when learning OCI Cloud Architecture, subnet design, routing, security lists, network security groups (NSGs), and cloud administration.

## Tier 1 — Web Tier

This is the First Tier in which all users access the Application.
 
**Purpose**: Receives incoming HTTP/HTTPS requests from users.

* Hosts a web server such as Apache HTTP Server or NGINX.
* Accepts traffic on TCP ports 80 and 443.
* Forwards application requests to the Application Tier.
* Typically resides in a public subnet when directly internet-facing.

## Tier 2 — Application Tier

This is the Second Tier in which the Application Server(Virtual Machine) is installed.

**Purpose**: Processes business logic and application requests.

* Runs application code, APIs, and backend services.
* Communicates with the Web Tier and Database Tier.
* Does not need direct inbound internet access.
* Typically resides in a private subnet.

## Tier 3 — Database Tier

This is the Third Tier which is the Backend Server in which all data is stored and processed.

**Purpose**: Stores and manages application data.

* Runs Oracle Database, MySQL, PostgreSQL, or another supported database.
* Accepts database connections only from authorized application servers.
* Has no direct public internet exposure.
* Typically resides in a private database subnet.

### Eg: Imagine a customer purchasing a product from an online store

**The customer opens https://amazon.com --> The Web Tier receives the HTTPS request --> The Application Tier checks product availability, calculates the price, and processes the order --> The Database Tier retrieves product details and saves the order --> The response travels back through the Application Tier and Web Tier to the customer**

The **key principle** is that the user does not connect directly to the **database**.

### User --> Load Balancer --> Web Tier --> Application Tier --> Database Tier --> Response back to User

## Main Components in the OCI 3 Tier Architecture

* Compartment : Organizes resources and controls administrative access through IAM policies
* VCN : Provides an isolated virtual network for the application
* Public subnet : Hosts internet-facing resources, such as a public load balancer
* Private subnet : Hosts application servers and the database without direct public IP exposure
* Internet Gateway (IGW) : Enables permitted internet communication for public resources
* Route Table : Determines the next hop for traffic leaving a subnet
* Security List / NSG : Controls allowed inbound and outbound network traffic
* Load Balancer : Distributes incoming requests across web servers
* NAT Gateway : Allows private instances to initiate internet connections, such as software downloads
* Service Gateway : Provides private access to supported Oracle services without routing that traffic through the public internet
* Bastion Server : Enables secure administrative access to private instances
* Monitoring and Logging : Helps detect failures, inspect logs, and monitor performance

## Creating Spoke Compartment, 3 Subnets with Dedicated Route Tables and Security Lists

### Creating Spoke Compartment and child compartments

<img width="813" height="596" alt="image" src="https://github.com/user-attachments/assets/5a073650-f908-4ed8-bd33-762f5c6c0fcd" />


