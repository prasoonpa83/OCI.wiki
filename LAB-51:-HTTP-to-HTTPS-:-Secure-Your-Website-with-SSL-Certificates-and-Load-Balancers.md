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

itsm.prasoonpa.com
<img width="888" height="359" alt="image" src="https://github.com/user-attachments/assets/fed092ba-1748-449a-b317-9d7e703ad24e" />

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

Download Certificate

<img width="945" height="706" alt="image" src="https://github.com/user-attachments/assets/7e7bc4dc-c2a8-414e-af2f-a61a57026028" />

In The Putty

```
keytool -importkeystore -srckeystore keystore.jks -destkeystore keystore.p12 -srcstoretype jks -deststoretype pkcs12
```
```
openssl pkcs12 -nodes -in keystore.p12 -out keystore.pem
ls -lrth
```
<img width="592" height="278" alt="image" src="https://github.com/user-attachments/assets/99e1a6ab-2d99-4075-8812-15d1571b57d4" />

### LOGIN TO CONSOLE AND OPEN LOAD BALANCER

<img width="1261" height="606" alt="image" src="https://github.com/user-attachments/assets/d93fb82b-1514-4c26-8d5e-d512ba0f3ee5" />

**ADD CERTIFICATE**

<img width="1454" height="730" alt="image" src="https://github.com/user-attachments/assets/bdcde995-8876-403d-8051-bba33fdf8d07" />


<img width="1265" height="248" alt="image" src="https://github.com/user-attachments/assets/026970e0-fc62-4c00-8144-f895c91c8422" />

**In the Listener : Edit Listener**

<img width="1165" height="734" alt="image" src="https://github.com/user-attachments/assets/456a8708-fbfc-482d-a7df-7b531b1f3b57" />

<img width="1166" height="398" alt="image" src="https://github.com/user-attachments/assets/ae46fb09-85b5-48c4-946b-2e9368d8879c" />

In the web subnet of spoke vcn change the security list protocol from 80 to 443

<img width="1119" height="661" alt="image" src="https://github.com/user-attachments/assets/91e2be65-1f42-4d85-a7b1-bcea6abfd863" />

<img width="1287" height="661" alt="image" src="https://github.com/user-attachments/assets/0b38779b-52a2-4cbb-a45f-fcc3e9981bbc" />

**Hub subnet security list change to 443**
<img width="1282" height="671" alt="image" src="https://github.com/user-attachments/assets/abfacf0f-347d-46e1-bcf7-a0a101779d1b" />

**Load Balancer backend**
<img width="1467" height="682" alt="image" src="https://github.com/user-attachments/assets/801459b3-f994-4ddb-bf95-09cabc72e01e" />

**Removing service gateway from Route table of app subnet**

<img width="1290" height="486" alt="image" src="https://github.com/user-attachments/assets/628814ee-e9d0-4805-a129-c37326cb8173" />

**SSL Validation check in ZeroSSL**

<img width="709" height="617" alt="image" src="https://github.com/user-attachments/assets/2e09f883-e762-4883-9ce3-57edf7d47131" />

**In the console validating the parameters using the commands**

```
nslookup itsm.prasoonpa.com 8.8.8.8
nc -vz itsm.prasoonpa.com 443
openssl s_client -connect itsm.prasoonpa.com:443 -servername itsm.prasoonpa.com -showcerts
openssl s_client -connect itsm.prasoonpa.com:443 -servername itsm.prasoonpa.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
openssl s_client -connect itsm.prasoonpa.com:443 -servername itsm.prasoonpa.com </dev/null 2>/dev/null | openssl x509 -noout -text
openssl s_client -connect itsm.prasoonpa.com:443 -servername itsm.prasoonpa.com </dev/null 2>/dev/null | openssl x509 -noout -dates
openssl s_client -connect itsm.prasoonpa.com:443 -servername itsm.prasoonpa.com </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject -text
openssl s_client -connect itsm.prasoonpa.com:443 -servername itsm.prasoonpa.com
curl -Iv https://itsm.prasoonpa.com
```

**Loading the load balancer website**

<img width="1140" height="457" alt="image" src="https://github.com/user-attachments/assets/9022b217-dcd6-406c-9d10-ebd207d60c26" />

**Successfully secured the website with SSL certificates  and load balancer (HTTP to HTTPS)**