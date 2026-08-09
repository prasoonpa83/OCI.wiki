# Object storage configuration

Two types of Data: Structured and Unstructured

**Structured Data**: Files and folders pertaining to specific category

**Unstructured Data**: Images, pdfs,zip, files and folders

**BOOT Volume** - Instance has Boot Volume. Primary storage like RAM

**Block Volume** - Files and Folders stored here; all Structured data stored here.

**Object Storage** - Unstructured data is stored here. Lower Cost compared to Block Volume. Backup files can be stored.

<img width="1446" height="404" alt="image" src="https://github.com/user-attachments/assets/aa1984f6-c347-45ca-a9a7-a9b357c2f20c" />

<img width="1458" height="432" alt="image" src="https://github.com/user-attachments/assets/4eb785b8-ff2d-4b59-b4b5-7f579aef1f33" />

**Object Storage: These are stored in Buckets**

Storage --> Object Storage & Archieve Storage --> Buckets --> Create Bucket

<img width="990" height="433" alt="image" src="https://github.com/user-attachments/assets/82aecef6-6edd-455f-9c58-a73fa3329adc" />

<img width="1443" height="693" alt="image" src="https://github.com/user-attachments/assets/c04e2c7c-2ea0-4166-8bee-e3c6ece9edbc" />

<img width="797" height="165" alt="image" src="https://github.com/user-attachments/assets/67bc83b1-2372-4311-be8f-07a950adbcd6" />

**Bucket Created**
<img width="1433" height="448" alt="image" src="https://github.com/user-attachments/assets/8d1f4568-a44b-45b4-a98f-1422c25e70bf" />

**Bucket (hub_bucket1) --> Objects --> Upload Objects**

<img width="1429" height="679" alt="image" src="https://github.com/user-attachments/assets/5d758626-81e1-4446-89d4-7afd3634e0f8" />

<img width="1421" height="697" alt="image" src="https://github.com/user-attachments/assets/3890942b-cfec-4bc0-ad19-0a6d629d0372" />

**Objects Uploaded (Image file)**
<img width="1049" height="294" alt="image" src="https://github.com/user-attachments/assets/f2133dbb-93c3-43c7-a9a7-f1f335fc275c" />

### PAR - Pre-authenticated requests

Buckets--> Management --> Pre-authenticated requests

<img width="698" height="429" alt="image" src="https://github.com/user-attachments/assets/42d3827d-b8d3-440a-beff-fa6c80d7b6b3" />

--> Create Pre-authenticated requests --> Paste the Object name with extension 

Bucket -shares complete bucket
Object - shares only the specific object
Object with Prefix - shares all objects with the particular prefix

<img width="1429" height="683" alt="image" src="https://github.com/user-attachments/assets/16d2d737-fad8-40a3-9d4f-ded231c67d2d" />

<img width="1159" height="702" alt="image" src="https://github.com/user-attachments/assets/aa7d4d2c-57cc-4dad-ac93-89ddeec3d0fb" />

Copied Link can be shared with anyone, and they will be able to view the file till the expiration date defined in the PAR

**Buckets --> Lifecycle Policy Rules**

<img width="1178" height="552" alt="image" src="https://github.com/user-attachments/assets/b5629ea8-8d95-4216-8124-3ffc6de0b7f7" />

The rule is created to move the object to archive or delete after 30 days or the set time period
<img width="1431" height="692" alt="image" src="https://github.com/user-attachments/assets/2e05c2ab-b358-4f40-af20-27d1b2868cac" />

The IAM Policy needs to be defined while creating lifecycle policy rule
The below error is displayed while creating the policy.

<img width="950" height="634" alt="image" src="https://github.com/user-attachments/assets/13d5de53-39cc-4655-979a-28977ef664c6" />

**Create Policy **

**Identity & Security--> Policies** 

<img width="1424" height="684" alt="image" src="https://github.com/user-attachments/assets/1bd1ea92-b890-4cb6-a9b8-69d45acbe4b9" />

Creating Lifecycle Policy Rules --> Create

<img width="1427" height="682" alt="image" src="https://github.com/user-attachments/assets/bc09f44d-707d-4e00-8fd6-1108f117beee" />

<img width="1042" height="317" alt="image" src="https://github.com/user-attachments/assets/405a0d56-a275-4c8d-b6b4-b3c60c917dbf" />


**Buckets --> Retention rules**
If you have active retention rules, you can’t update, overwrite, or delete objects and their metadata, or delete buckets, until the retention duration expires, or the retention rule is deleted.

<img width="1142" height="381" alt="image" src="https://github.com/user-attachments/assets/f3463f2a-52ec-42ef-88d3-15a8d6c1776d" />

Time-bound: Object modification is prevented for the retention duration you specify.

Indefinite: Object modification is prevented until you delete the retention rule.

<img width="1420" height="680" alt="image" src="https://github.com/user-attachments/assets/b514221e-d31c-408f-8cc5-9dc49177962f" />



