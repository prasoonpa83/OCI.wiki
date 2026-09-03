# Check connectivity with telnet (port 22)

Earlier created an Instance named **bastion_server** in the **public subnet** of VCN **hub_vcn**. 

Now creating another Instance named **amazon_server** in the **private subnet** of VCN **hub_vcn**.

The Bastian Server created in the public subnet acts as a **Jump Server** to connect to the Private Instance created in the private subnet.

The Private Instance always has the name of the application which is being created. 
(here we conisder amazon as the application so naming it as amazon_server)

<img width="1013" height="403" alt="image" src="https://github.com/user-attachments/assets/22c74180-c5f6-47ce-af50-2f5ac66b1f80" />


## We Allow the necessary rules in the Security List for establishing the connection

VCN --> Private subnet --> Security --> Security List --> Security Rules


Testing TCP connectivity on Port 22 of this instance from bastion_server-01 using Telnet.