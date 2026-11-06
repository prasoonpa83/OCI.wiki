# HTTP to HTTPS : Secure Your Website with SSL Certificates and Load Balancers

In OCI, we can secure a website by converting HTTP traffic into HTTPS using an SSL/TLS certificate configured on an OCI Load Balancer.

This is an important real-world cloud architecture concept because it combines networking, security, SSL certificates, load balancing, and traffic management.
```
Feature         |          HTTP               | HTTPS

Full form       | Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure
Default port    |          80                 | 443
Encryption      |          No                 | Yes
Data protection | Vulnerable to interception  | Encrypted using TLS
Certificate     |      Not required           | SSL/TLS certificate required
Security        |       Less secure           | Secure
```

## SSL/TLS Certificate 

An SSL/TLS certificate:
1. Establishes the website's identity.
2. Helps the browser verify that it is communicating with the intended website.
3. Enables encrypted communication using TLS.
4. Helps protect data such as login credentials, payment details and personal information while in transit.

**Installing Java in the App Server**

```
yum install java
```
<img width="871" height="590" alt="image" src="https://github.com/user-attachments/assets/2269a204-fa79-49b1-bf86-1f4d8019b065" />

**Create a private key with the command below**

```
mkdir keytool
cd keytool
```

run the below command in the keytool directory
```
keytool -genkey -alias test -keyalg RSA -keysize 2048 -keystore keystore.jks
```

**Enter the details as accordingly**

<img width="874" height="560" alt="image" src="https://github.com/user-attachments/assets/5de717fe-8af3-446b-9671-7fbdc5da7a6d" />

**Checking the generated key with the command below**

```
keytool -list -keystore keystore.jks
```
<img width="874" height="194" alt="image" src="https://github.com/user-attachments/assets/8169d66b-7165-4438-a951-b46586e36fc6" />

**Executing the command with the verbose option**

```
keytool -list -keystore keystore.jks -v
```
This creates a certificate with a validity of 90 days from 06 Nov 2026 till 04 Feb 2027

<img width="873" height="560" alt="image" src="https://github.com/user-attachments/assets/d5adf2f7-0e21-4a1c-9afc-2095a2ed8191" />

**Generate a CSR File**

With the private key now generated, we'll use it to create a CSR (Certificate Signing Request) file. This file must be provided to the certificate authority to obtain the certificate.

**We created a keystore file and a certificate request file**
```
keytool -certreq -keyalg RSA -alias test -file certreq.csr -keystore keystore.jks
ls -lrth
```
<img width="880" height="119" alt="image" src="https://github.com/user-attachments/assets/0ab16330-c21e-4089-b332-8d9d3f437267" />

**Reading the certificate request file**

```
cat certreq.csr
```

Logging into ZEROSSL and creating a free plan

[ZERO SSL](https://zerossl.com/)

<img width="1348" height="670" alt="image" src="https://github.com/user-attachments/assets/9922387e-b5ca-4571-b60a-0798221a535c" />

Creating SSL Certificate

<img width="886" height="449" alt="image" src="https://github.com/user-attachments/assets/a6a66c60-6f5a-4f4f-a6b7-aea51dc7e962" />

<img width="892" height="383" alt="image" src="https://github.com/user-attachments/assets/9efd5816-9a10-4cc2-b5fc-cf7900762a66" />

**Pasting the existing CSR**

<img width="1001" height="718" alt="image" src="https://github.com/user-attachments/assets/3ac12d66-6245-4363-bdc7-0d223bdd7ac9" />

<img width="895" height="611" alt="image" src="https://github.com/user-attachments/assets/3a34da43-44f9-4f1a-a81e-02d1a6fb6d72" />

In the next step, domain verification is necessary.

<img width="967" height="544" alt="image" src="https://github.com/user-attachments/assets/1850a8e4-f7c3-46bd-9447-b4f4ab72784a" />

