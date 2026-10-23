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