# How to create custom image and create instance with the image

**Custom Image** in OCI is a saved image of a Compute instance's boot disk that you can use as a template to launch new Compute instances with the same operating system, installed software, and system configuration.

Think of it as creating a **master copy** of a server so you can build other servers from that same configuration instead of configuring each one from scratch.

A custom image is especially useful in these situations:

* **Rapid deployment**: Launch multiple servers without installing the same software repeatedly.
* **Standardization**: Ensure servers have a consistent OS version, patches, packages, and configuration.
* **Disaster recovery**: Recreate a server if the original instance fails.
* **Dev, test, and production**: Create instances with a common baseline configuration for different environments.
* **Application deployment**: Prepare a server with Apache, Nginx, Python, or other required software already installed.

**Important Note**: Creating an image from a running instance causes a temporary shutdown and restart. Plan for downtime. Custom images also do not include data stored on separately attached block volumes.


## Creating an Image of the App Server

First, check the installed applications on the app server by running the command below.

```
yum list installed
```

<img width="767" height="650" alt="image" src="https://github.com/user-attachments/assets/9130888e-d58b-4c8a-bfbd-38505f52b79f" />

This includes installed applications and system files.

To check whether specific applications are installed, we use the following command.

```
yum list installed curl telnet firewalld httpd
yum list installed unzip
```

<img width="771" height="149" alt="image" src="https://github.com/user-attachments/assets/46ca7232-4376-4449-84b1-a13b423e97c7" />


### **Creating Custom Image**

**App server --> Actions --> More actions --> Create custom image**

<img width="1267" height="484" alt="image" src="https://github.com/user-attachments/assets/4c736a36-c879-47cf-9c18-c1f0b63d5133" />


**The created custom image can be found at Compute --> Custom Images**

<img width="1030" height="384" alt="image" src="https://github.com/user-attachments/assets/cdb630b8-1d95-4fa1-ba9e-ff091f91e1d2" />


### Creating a new Instance from the Custom Image

**Compute --> Instances --> Create Instance**

In the Image section choose **Custom Image** and choose the **created Custom Image**

<img width="1415" height="774" alt="image" src="https://github.com/user-attachments/assets/d7e8bcc0-a917-4a1f-a7fd-d567ab43cedb" />


<img width="729" height="484" alt="image" src="https://github.com/user-attachments/assets/218077df-04a9-4ca5-b226-dac609829ee2" />


**Logging into the created new App Server Instance and verifying the installed applications**

<img width="771" height="264" alt="image" src="https://github.com/user-attachments/assets/14a5cf5f-5402-4a75-8d7d-27d6060f89d7" />



