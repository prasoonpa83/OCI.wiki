# Topic & Notification

A **Topic** is a logical communication channel used to group subscribers. OCI services publish messages to the topic. A **Notification** is the actual message that is delivered to all subscribers of that topic. The topic manages message distribution, while the notification contains the event information.

Event Occurs --> Application --> Topic --> Subscriptions --> Notification delivered

### Opening Notification

Developer Services --> Application Integration --> Notifications

<img width="454" height="253" alt="image" src="https://github.com/user-attachments/assets/71e8f79d-05e7-4882-bb49-19c1ea541522" />

Click on **Create Topic**

Enter Name of Topic and give Description
Always Create Topic in the root compartment

<img width="454" height="257" alt="image" src="https://github.com/user-attachments/assets/05232bd6-507d-4c15-a576-5c120d7117a6" />

Click on **Create**

### Subscriptions
A subscription is an endpoint for a topic. Published messages are sent to each subscription for a topic.

**Create Subscription**

<img width="783" height="499" alt="image" src="https://github.com/user-attachments/assets/cbe48fbf-3558-47de-9c29-af5dd9c09486" />

**Create**

Creating Subscription for Topic --> Select Subscription Topic

Configure Subscription

Protocol -->Email --> enter the email id --> Create

<img width="907" height="687" alt="image" src="https://github.com/user-attachments/assets/80435d5c-5fea-4e56-8d0e-d46defe51996" />

Received Email notification to confirm Subscription

<img width="869" height="604" alt="image" src="https://github.com/user-attachments/assets/f2e05617-926d-487f-a508-11f2030e8238" />

Subscription Confirmed

<img width="620" height="713" alt="image" src="https://github.com/user-attachments/assets/00c6d413-1a54-44e2-adae-ba1de1edced3" />

Subscription Status "Active"

<img width="1192" height="402" alt="image" src="https://github.com/user-attachments/assets/bb662f42-f1ad-4e52-86eb-60fbb64e1aa1" />




