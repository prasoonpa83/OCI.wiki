# N/W- SGW - connect object storage from instance in private subnet spoke vcn

## Service Gateway

An OCI Service Gateway allows resources in a private subnet to access supported Oracle Cloud Infrastructure (OCI) services without using the public internet. 

From an application server in the private subnet, if we need to upload files to Object Storage but we generally don't want its traffic going through the public internet. In that case we use a service gateway. We attach the gateway to the route table, similar to attaching a NAT Gateway. 

In case of NAT Gateway the connection flows from:

**Private Instance --> NAT Gateway --> Internet**

In case of Service Gateway the connection flows from:

**Private Instance --> Service Gateway --> Object Storage**

An OCI Service Gateway provides private connectivity from resources in a VCN to supported Oracle services (eg: Object Storage) without requiring traffic to traverse the public internet. The private subnet's route table directs traffic destined for Oracle services to the Service Gateway, while security rules control whether that traffic is permitted.

**VCN --> App Server VCN (spoke_vcn) --> Gateways --> Service Gateway**

**--> Create Service Gateway**

<img width="835" height="279" alt="image" src="https://github.com/user-attachments/assets/185786a6-1fb5-4763-a124-fe5c7da63503" />

<img width="1444" height="723" alt="image" src="https://github.com/user-attachments/assets/c5eeb37f-6f85-4de0-9f63-87cc719bb61d" />

<img width="840" height="295" alt="image" src="https://github.com/user-attachments/assets/281bddd2-6816-41f4-856a-bd90bcf2ac7b" />


**Adding to Route Table**

<img width="1456" height="727" alt="image" src="https://github.com/user-attachments/assets/b7f2b92c-f460-481a-b064-21e65e18a8c5" />

<img width="782" height="442" alt="image" src="https://github.com/user-attachments/assets/fc9d6005-1ca0-48d1-ac52-bfeba9b0e948" />


## Adding the files from App Server in PuTTY to Object Storage


We have already created a Bucket in OCI named **hub_bucket1**

We need to log in to the server and complete the following pre-steps, if not already done.

1. Install python3 in server
2. Install python-pip install packages
3. Install OCI CLI 
4. OCI Config

```
sudo dnf install python3
sudo dnf install python3-pip
python3 -m pip install --upgrade oci-cli
```
```
oci os object put -bn hub_bucket1 --file scripts02102026.tar
```

**Configure OCI**

Location of Config File: **[/home/opc/.oci/config]**

```
cd /home/opc/.oci
ls-lrth
cat config
cat oci_api_key_public.pem
```
<img width="456" height="108" alt="image" src="https://github.com/user-attachments/assets/913a36bc-6922-4b66-9122-aa59ef9fc92b" />

**Adding the public key to the user profile **

**Identity & Security --> Domains --> Default --> User Management --> user --> API Keys (Add API Key) --> Paste Public Key**

### Adding the file agin to the object storage


```
oci os object put -bn hub_bucket1 --file scripts02102026.tar
```

<img width="687" height="121" alt="image" src="https://github.com/user-attachments/assets/a05fac1c-2de5-4fb1-8b95-ead7b5adc027" />


<img width="1275" height="439" alt="image" src="https://github.com/user-attachments/assets/e727e990-48dd-4f48-aeb7-8c6240cb2b5a" />


Successfully uploaded file from server using PuTTY to Object Storage