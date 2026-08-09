# Object Storage: API Connectivity & Compute

## Sending File via PuTTy Terminal

## Login into Terminal

```
sudo su -root
```
```
ls -lrth
```
**Create new folder scripts** 
```
mkdir scripts
cd scripts
```
<img width="577" height="232" alt="image" src="https://github.com/user-attachments/assets/02472159-190a-4d7d-96aa-f19b15c56475" />

Create a text file in the folder scripts
```
touch random.txt
cd
```
### **Zip file in Linux System is called as "tar" file**

Converting the scripts folder to a tar file using the command below
```
tar -cvf scripts09082026.tar scripts
ls -lrth
```
**Creating multiple tar files**
```
tar -cvf scripts08082026.tar scripts
tar -cvf scripts07082026.tar scripts
ls -lrth
```
<img width="556" height="430" alt="image" src="https://github.com/user-attachments/assets/6903871a-2a29-4834-acd5-5416a8679710" />

## Sending files to bucket

```
oci os object put -bn hub_bucket1 --file scripts08082026.tar
```

Error Message 

<img width="578" height="150" alt="image" src="https://github.com/user-attachments/assets/31626846-c10c-40f2-9d7a-3073c5a47773" />


### **OCI CLI Package Needs to be Installed**
The OCI CLI package (Oracle Cloud Infrastructure Command Line Interface) enables you to manage OCI resources from a command-line terminal instead of using the OCI Console (web interface).

**First Step is to Install python3 on the server**
```
sudo dnf install python3

y
```
<img width="595" height="761" alt="image" src="https://github.com/user-attachments/assets/4bbf8a25-32cf-4350-b5bf-fa092de80a10" />

**Next Step Install the Python Pip Installs Packages (python pip)**
```
sudo dnf install python3-pip

y
```
<img width="585" height="501" alt="image" src="https://github.com/user-attachments/assets/a16d50b8-b0a6-43b6-886b-72c670b5ca28" />

### Installing OCI CLI now using the command below

```
python3 -m pip install --upgrade oci-cli
```
On Orcale Linux, this command explicitly tells Python 3 to use its associated pip, avoiding situations where pip points to a different Python installation.

<img width="583" height="840" alt="image" src="https://github.com/user-attachments/assets/ceb36c19-5b20-42f6-899b-02a02f6ccc11" />

Checking Version of OCI

```
oci --version
```
<img width="590" height="127" alt="image" src="https://github.com/user-attachments/assets/07acf9fa-192a-4598-a686-caa4786eb52f" />

## Sending files to bucket Again

```
oci os object put -bn hub_bucket1 --file scripts08082026.tar

y

n
```
**Copy the OCI OCID from the profile and paste in terminal then enter**

<img width="1451" height="578" alt="image" src="https://github.com/user-attachments/assets/77b3ecef-f83a-4afe-9919-8886c00a4378" />

**Next Copy the Tenancy OCID from the profile and paste in terminal then enter**

<img width="1446" height="446" alt="image" src="https://github.com/user-attachments/assets/de4a4bb8-f010-4be6-aa9a-e0a98fba0e2f" />

**Putty Terminal**

<img width="591" height="558" alt="image" src="https://github.com/user-attachments/assets/4f97e7b3-1e70-4a47-9d72-cf0d1299862c" />

Now select the region among the list (us-ashburn-1)

Regions ---> Manage regions

<img width="1443" height="384" alt="image" src="https://github.com/user-attachments/assets/0d4e9ea1-6386-4535-84d2-995a263c6002" />

Do you want to generate a new API Signing RSA Key

<img width="568" height="403" alt="image" src="https://github.com/user-attachments/assets/f2a39728-7bb6-4692-b45f-e27eb4b0dcf1" />

