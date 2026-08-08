# Performance Monitoring and Alerting for CPU, Memory of Instance

## High Utilization of Server Issue

When received notification of high utilization of Server( Instance), we edit the configuration. This is possible only when we select the FLEX option while creating the Insatnce,

<img width="1235" height="616" alt="image" src="https://github.com/user-attachments/assets/73150564-3107-4580-b8c9-02cecd934eb2" />

<img width="1153" height="715" alt="image" src="https://github.com/user-attachments/assets/2aabcc34-392a-4661-8e4c-6fc29955f2a4" />

Save Changes and Reboot

Downgraded the Instance Changed OCPU reduced to 1 and Memory reduced from 24 to 12

<img width="1243" height="396" alt="image" src="https://github.com/user-attachments/assets/9c7a3a05-a670-4328-850f-89e58915bab3" />


## Compute --> Instance (eg: bastian_server)--> Monitoring

<img width="1439" height="690" alt="image" src="https://github.com/user-attachments/assets/2782c951-4d64-44af-aa7a-d98b2b22b303" />

## Creating Alarm for CPU Utilization

Define Alarm Name and Alarm Summary (normally created when usage hits 90%)

Creation Mode: Basic Selected. Advanced Mode for inputting in Query language

<img width="1358" height="502" alt="image" src="https://github.com/user-attachments/assets/38f1fee4-cf97-4201-9310-13f420541b31" />

### Define Metric Description

**Select Compartment (where Instance is Created) and Interval Time**

<img width="1217" height="626" alt="image" src="https://github.com/user-attachments/assets/a6e5a3de-16b5-4e39-8d0f-5b3437105f4d" />

**Trigger Rule 1**

<img width="1423" height="690" alt="image" src="https://github.com/user-attachments/assets/29707090-6b34-4939-b4a2-208d3debf557" />

Next-->

**Select the Compartment (here root is selected where topic is created) and then Select the created Topic, Add Notification Subject**

<img width="1022" height="567" alt="image" src="https://github.com/user-attachments/assets/1afad876-68a8-4deb-b4a2-0d9c95bc4f39" />

<img width="1388" height="654" alt="image" src="https://github.com/user-attachments/assets/956ae543-9f3b-41d1-8142-b7227f12ca1a" />

Next--> Review --> Create

<img width="1440" height="710" alt="image" src="https://github.com/user-attachments/assets/74f6e4fb-5c91-467c-8866-ee81b2002c25" />

**Creating Alarm for Memory Utilization**

<img width="1195" height="674" alt="image" src="https://github.com/user-attachments/assets/6f9c1a88-2290-4e01-8fc1-d8fb023db53c" />

<img width="1247" height="474" alt="image" src="https://github.com/user-attachments/assets/779104ba-d7af-4a24-8bd9-681997a9af17" />

Email Notification Alert for Memory Utilization

<img width="1187" height="622" alt="image" src="https://github.com/user-attachments/assets/78abc8f1-ab78-494b-854a-7aa4b03181ac" />
