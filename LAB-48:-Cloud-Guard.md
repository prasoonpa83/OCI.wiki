# Cloud Guard

OCI **Cloud Guard** is a cloud security monitoring service that helps you identify security weaknesses, detect risky configurations, and discover suspicious activities across your OCI environment.

Think of Cloud Guard as a security guard for your cloud infrastructure. It is a cloud security posture management service in OCI. It monitors supported cloud resources and user activities for misconfigurations and suspicious behavior. It uses targets to define monitoring scope, detector recipes to identify security problems, and responder recipes to notify administrators or perform configured remediation actions. Its purpose is to improve the security posture of an OCI tenancy and reduce the time required to identify and resolve security risks.

### Important Cloud Guard components

1. **Target**: Defines the scope Cloud Guard monitors, usually a compartment and its child compartments. A target can cover the root compartment to monitor a broader part of your tenancy.

2. **Detector**: Identifies potential security problems. For example, a configuration detector can identify a risky network rule, while an activity detector can identify suspicious user or operator activity.

3. **Detector recipe**: A collection of rules that tells a detector what to look for. You can use Oracle-managed recipes or create user-managed versions to customize supported settings.

4. **Responder**: Defines what happens after a problem is detected. Depending on the rule and configuration, it can send a notification or perform a remediation action, such as removing unsafe public access.


**Identity & Security --> Cloud Guard --> Enable Cloud Guard**

<img width="1384" height="625" alt="image" src="https://github.com/user-attachments/assets/6d12f52a-fa15-4c1a-b746-f24be45dd1e8" />

<img width="1460" height="325" alt="image" src="https://github.com/user-attachments/assets/7f140f3b-4bae-41ce-bf96-f0936e34a654" />

**Create Policy**

<img width="1461" height="310" alt="image" src="https://github.com/user-attachments/assets/1d5d2b99-e01f-4205-8206-3a331e872524" />

**Select the Region, configuration and activity detector recipe**

<img width="1015" height="375" alt="image" src="https://github.com/user-attachments/assets/0c86e7b7-c0e4-4cff-8d4a-044f4e01184d" />

<img width="1276" height="237" alt="image" src="https://github.com/user-attachments/assets/c80b4563-ba3e-4254-aff6-10862ed41ca7" />

<img width="1462" height="681" alt="image" src="https://github.com/user-attachments/assets/f19511b1-2fe1-47dd-b16a-329b6f7521c8" />

### Configuring Cloud Guard

**Cloud Guard --> Configuration --> Target**

<img width="953" height="451" alt="image" src="https://github.com/user-attachments/assets/8a8bd010-c729-4488-9fda-f59460bbade4" />

<img width="835" height="304" alt="image" src="https://github.com/user-attachments/assets/6e3f437c-e364-48b6-b39a-2412a24d0e79" />


**Cloud Guard --> Alerts**

<img width="874" height="301" alt="image" src="https://github.com/user-attachments/assets/9f410c71-990c-4228-9d89-0069fe06424e" />


**Cloud Guard --> Threat monitoring**

<img width="975" height="545" alt="image" src="https://github.com/user-attachments/assets/4afa385c-7ab4-43dc-9ea6-21d9c7ce5bba" />

